<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [32 - Driver RS485 en Sensor60](./00_sound_detector.md)

Este documento describe la arquitectura, el diseño de bajo nivel y la API del driver de comunicación RS485 implementado sobre el periférico `USART2` en el proyecto `Sensor60` (G4 master). Este driver proporciona soporte para la comunicación semi-dúplex (Half-Duplex) con las tarjetas secundarias (como `Indicator11`), utilizando las avanzadas características de control de dirección por hardware del microcontrolador STM32G473.

> [!NOTE]
> Este documento detalla exclusivamente el **driver de transporte** de bajo nivel ([rs485.c](../../Sensor60/Core/Src/rs485.c) y [rs485.h](../../Sensor60/Core/Inc/rs485.h)). La capa de aplicación (procesamiento de comandos y telemetría) se detalla en los documentos correspondientes.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Arquitectura de Hardware y Pinout](#sec-1)

### <a id="indice-2"></a> [2. Gestión de Concurrencia y Ring Buffer](#sec-2)
<a id="indice-2-1"></a> [2.1 Estructura de Memoria y Variables](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Seguridad de Interrupciones](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Prevención de Eco en Half-Duplex](#sec-3)

### <a id="indice-4"></a> [4. API Pública del Driver](#sec-4)
<a id="indice-4-1"></a> [4.1 Inicialización y Control](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Lectura de Datos (No Bloqueante)](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Escritura de Datos](#sec-4-3)<br>

### <a id="indice-5"></a> [5. Flujos de Control Internos](#sec-5)
<a id="indice-5-1"></a> [5.1 Secuencia de Recepción (RX)](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Secuencia de Transmisión (TX)](#sec-5-2)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Arquitectura de Hardware y Pinout](#indice-1)**

A diferencia de microcontroladores más antiguos donde el control de dirección (DIR) del transceptor RS485 debe gestionarse mediante software (toggling manual de un pin GPIO), la familia STM32G4 incluye soporte nativo por hardware para el control de la línea **Driver Enable (DE)**.

El driver utiliza los siguientes pines GPIO mapeados en el puerto `GPIOA` (configurados en [RS485_MspInit](../../Sensor60/Core/Src/rs485.c#L130)):

*   **USART2_DE ([PA1](../../Sensor60/Core/Inc/main.h#L47))**: Control de dirección por hardware (Alternate Function Alternate PP, `GPIO_AF7_USART2`).
*   **USART2_TX ([PA2](../../Sensor60/Core/Inc/main.h#L49))**: Transmisión serie (Alternate Function Alternate PP, `GPIO_AF7_USART2`).
*   **USART2_RX ([PA3](../../Sensor60/Core/Inc/main.h#L51))**: Recepción serie (Alternate Function Alternate PP, `GPIO_AF7_USART2`).

### Ventajas del Control de Dirección por Hardware (DE)
*   **Precisión de Timing**: El hardware del periférico `USART2` levanta la línea `PA1` (DE) de forma automática exactamente un tiempo de guarda antes de enviar el bit de Start, y la baja inmediatamente después del bit de Stop de la transmisión física del último byte.
*   **Menor Carga de CPU**: La CPU no requiere esperar activamente a que se vacíe el registro de desplazamiento final para bajar la línea en una rutina callback de interrupción, eliminando los riesgos de recortar el bit de stop o dejar el bus ocupado de más.
*   **Configuración en HAL**: Se utiliza la función nativa `HAL_RS485Ex_Init(&huart2, UART_DE_POLARITY_HIGH, 0, 0)` en lugar de `HAL_UART_Init`.

### Diagrama de Conexiones Físicas

```mermaid
graph LR
    subgraph STM32G473 ["STM32G473 (Sensor60)"]
        PA2["PA2 / USART2_TX"]
        PA3["PA3 / USART2_RX"]
        PA1["PA1 / USART2_DE"]
    end
    subgraph Transceiver ["Transceptor RS485"]
        TXD["TXD"]
        RXD["RXD"]
        DE_RE["DE / ~RE"]
    end
    PA2 -->|Datos de salida| TXD
    RXD -->|Datos de entrada| PA3
    PA1 -->|Hardware Auto-Control| DE_RE
```

---

<a id="sec-2"></a>
## **[2. Gestión de Concurrencia y Ring Buffer de Recepción](#indice-2)**

Para garantizar la recepción de tramas a velocidades altas sin bloquear el hilo principal ni perder datos debido al procesamiento pesado de ADC/FFT, el driver implementa una recepción no bloqueante asistida por interrupción (`IT`) y gestionada mediante un buffer circular (Ring Buffer).

<a id="sec-2-1"></a>
### **[2.1 Estructura de Memoria y Variables Internas](#indice-2-1)**

Todas las variables de control y almacenamiento son estáticas y privadas dentro de [rs485.c](../../Sensor60/Core/Src/rs485.c):

*   **`RS485_RX_Buffer`** ([rs485.c:L20](../../Sensor60/Core/Src/rs485.c#L20)): Array circular de `256` bytes.
*   **`rs485_rx_head`** ([rs485.c:L24](../../Sensor60/Core/Src/rs485.c#L24)): Índice donde la rutina ISR escribirá el próximo byte recibido.
*   **`rs485_rx_tail`** ([rs485.c:L25](../../Sensor60/Core/Src/rs485.c#L25)): Índice donde la aplicación consumirá el próximo byte.
*   **`rs485_rx_overflow_count`** ([rs485.c:L26](../../Sensor60/Core/Src/rs485.c#L26)): Contador incremental de caracteres descartados por falta de espacio en el Ring Buffer.
*   **`rs485_rx_error_count`** ([rs485.c:L27](../../Sensor60/Core/Src/rs485.c#L27)): Contador de errores de hardware (parity, frame, noise, overrun error).

<a id="sec-2-2"></a>
### **[2.2 Seguridad de Interrupciones (Thread Safety)](#indice-2-2)**

Las funciones críticas que interaccionan con los índices `rs485_rx_head` y `rs485_rx_tail` ejecutan secciones críticas donde se guardan los registros de máscara de prioridad de interrupción (PRIMASK), se deshabilitan las interrupciones del sistema, se realiza la lectura y luego se restauran. Esto previene condiciones de carrera si ocurriese una interrupción UART a mitad de la lectura:

```c
uint32_t primask = __get_PRIMASK();
__disable_irq();
// Lectura/Modificación segura de head/tail (como en RS485_Available y RS485_ReadByte)
if (primask == 0U) {
  __enable_irq();
}
```

---

<a id="sec-3"></a>
## **[3. Prevención de Eco en Comunicación Semi-Dúplex (Half-Duplex)](#indice-3)**

Dado que las líneas TX y RX están internamente unidas en el transceptor y conectadas al bus de datos común, si se transmite una ráfaga de datos mientras el receptor UART está activo, los datos transmitidos podrían recibirse de vuelta en el receptor como "eco" o ruido de conmutación.

El driver previene esto desactivando proactivamente el receptor y bloqueando los callbacks de recepción durante el proceso de transmisión:

1.  **Activación de Dirección y Bloqueo**:
    *   El pin de control `PA1` (DE) es levantado automáticamente a `HIGH` por el hardware.
    *   Se activa la bandera `rs485_tx_active = 1U`.
    *   Se aborta la recepción pendiente por interrupción llamando a `HAL_UART_AbortReceive()`.
    *   Se limpian los flags y registros de datos de recepción mediante [RS485_FlushRxHardware](../../Sensor60/Core/Src/rs485.c#L196).
2.  **Transmisión**:
    *   Se inicia la transmisión por interrupción con `HAL_UART_Transmit_IT()`.
    *   Se realiza una espera no bloqueante controlada por tiempo con un timeout de `100` ms (`RS485_TX_COMPLETE_TIMEOUT_MS`).
3.  **Finalización de Transmisión y Restauración**:
    *   Al concluir la transmisión, se ejecuta [HAL_UART_TxCpltCallback](../../Sensor60/Core/Src/rs485.c#L394) que delega en [RS485_TxCpltCallback](../../Sensor60/Core/Src/rs485.c#L386).
    *   El hardware baja automáticamente el pin `PA1` (DE) a `LOW` al finalizar el bit de stop.
    *   Se restablece la bandera `rs485_tx_active = 0U`.
    *   Se vacía cualquier residuo de ruido o eco residual en el receptor y se reanuda la recepción asíncrona de 1 byte mediante `HAL_UART_Receive_IT()`.

---

<a id="sec-4"></a>
## **[4. API Pública del Driver](#indice-4)**

La API expuesta en [rs485.h](../../Sensor60/Core/Inc/rs485.h) consiste en las siguientes funciones de bajo nivel:

<a id="sec-4-1"></a>
### **[4.1 Inicialización y Control](#indice-4-1)**

*   #### [RS485_Init](../../Sensor60/Core/Src/rs485.c#L40)
    `RS485_StatusTypeDef RS485_Init(uint32_t baudrate, uint8_t mode)`
    Inicializa el periférico `USART2` configurado como interfaz RS485 semi-dúplex con la velocidad en baudios especificada (`baudrate`), activa el control DE nativo por hardware mediante `HAL_RS485Ex_Init`, configura los pines en la MSP y arranca la recepción de 1 byte por interrupción.
    *   **Parámetros**:
        *   `baudrate`: Frecuencia de baudios (típicamente `115200`).
        *   `mode`: Debe especificarse como `RS485_MODE_IT` (inicialización basada en interrupciones).
    *   **Retorno**: [RS485_OK](../../Sensor60/Core/Inc/rs485.h#L30) en caso de éxito; [RS485_ERROR](../../Sensor60/Core/Inc/rs485.h#L31) si falla la inicialización UART o la recepción inicial.

*   #### [RS485_DeInit](../../Sensor60/Core/Src/rs485.c#L117)
    `void RS485_DeInit(void)`
    Detiene cualquier transmisión o recepción en curso, desconfigura la UART y sus GPIOs asociados y libera los recursos en el microcontrolador.

*   #### [RS485_IsInitialized](../../Sensor60/Core/Src/rs485.c#L222)
    `uint8_t RS485_IsInitialized(void)`
    *   **Retorno**: `1` si el driver está inicializado y operativo, `0` en caso contrario.

*   #### [RS485_GetBaudrate](../../Sensor60/Core/Src/rs485.c#L227)
    `uint32_t RS485_GetBaudrate(void)`
    *   **Retorno**: Baudrate actual del periférico UART.

*   #### [RS485_GetOverflowCount](../../Sensor60/Core/Src/rs485.c#L232)
    `uint32_t RS485_GetOverflowCount(void)`
    *   **Retorno**: Cantidad de bytes descartados por falta de espacio en el Ring Buffer de recepción.

*   #### [RS485_GetErrorCount](../../Sensor60/Core/Src/rs485.c#L237)
    `uint32_t RS485_GetErrorCount(void)`
    *   **Retorno**: Cantidad acumulada de errores físicos de hardware (parity, frame, noise, overrun error) reportados por el periférico.

<a id="sec-4-2"></a>
### **[4.2 Lectura de Datos (No Bloqueante)](#indice-4-2)**

*   #### [RS485_Available](../../Sensor60/Core/Src/rs485.c#L242)
    `uint16_t RS485_Available(void)`
    Calcula cuántos bytes se han recibido en el Ring Buffer y están listos para ser leídos por la aplicación.
    *   **Retorno**: Número de bytes disponibles para lectura. Protegido por secciones críticas.

*   #### [RS485_ReadByte](../../Sensor60/Core/Src/rs485.c#L265)
    `int RS485_ReadByte(void)`
    Extrae un único byte del Ring Buffer si está disponible.
    *   **Retorno**: El byte consumido (0 a 255) o `-1` si el buffer estaba vacío. Operación thread-safe.

*   #### [RS485_GetLine](../../Sensor60/Core/Src/rs485.c#L289)
    `RS485_LineStatusTypeDef RS485_GetLine(char *buffer, size_t buffer_len)`
    Intenta reconstruir de forma no bloqueante una línea recibida a partir del Ring Buffer hasta encontrar caracteres de nueva línea (`\n` o `\r`).
    *   **Parámetros**:
        *   `buffer`: Puntero al buffer destino donde se copiará la línea completa (excluyendo los terminadores `\n`/`\r`, finalizada en `\0`).
        *   `buffer_len`: Tamaño del buffer destino para prevenir desbordamientos.
    *   **Retorno**:
        *   `RS485_LINE_READY`: La línea se ha completado y copiado a `buffer`.
        *   `RS485_LINE_PENDING`: Aún no se ha recibido una línea completa.
        *   `RS485_LINE_OVERFLOW`: La línea excede el tamaño del buffer intermedio (`RS485_LINE_BUFFER_SIZE = 128` bytes).
        *   `RS485_LINE_ERROR`: Punteros nulos o tamaño inválido.

<a id="sec-4-3"></a>
### **[4.3 Escritura de Datos](#indice-4-3)**

*   #### [RS485_Write](../../Sensor60/Core/Src/rs485.c#L329)
    `RS485_StatusTypeDef RS485_Write(const uint8_t *data, size_t len)`
    Escribe un bloque binario de datos sobre el bus serie.
    Inicia la transmisión mediante interrupción y bloquea la ejecución del hilo de llamada (hasta `100` ms) hasta confirmar que todos los bits salieron físicamente del registro de desplazamiento de la UART. El pin de control `PA1` (DE) es controlado de manera automática por el hardware durante este proceso. Al finalizar, reanuda la escucha asíncrona.
    *   **Parámetros**:
        *   `data`: Puntero al buffer con la información a transmitir.
        *   `len`: Cantidad de bytes a escribir.
    *   **Retorno**: [RS485_OK](../../Sensor60/Core/Inc/rs485.h#L30) en transmisión exitosa; [RS485_ERROR](../../Sensor60/Core/Inc/rs485.h#L31) si hay puntero inválido, longitud fuera de rango, fallo de hardware, o timeout.

*   #### [RS485_Printf](../../Sensor60/Core/Src/rs485.c#L364)
    `void RS485_Printf(const char *format, ...)`
    Función de utilidad basada en `vsnprintf` que permite enviar cadenas de texto formateadas por el bus RS485 de forma simple.
    *   **Parámetros**: Cadena de formato de estilo `printf` y parámetros variables.

---

<a id="sec-5"></a>
## **[5. Flujos de Control Internos](#indice-5)**

Los siguientes diagramas detallan los flujos internos del driver.

<a id="sec-5-1"></a>
### **[5.1 Secuencia de Recepción (RX)](#indice-5-1)**
Cada byte recibido en el puerto serie activa la rutina de interrupción `USART2_IRQHandler` despachada hacia el buffer circular de recepción.

```mermaid
sequenceDiagram
    autonumber
    participant HW as Periférico UART
    participant ISR as Rutina USART2_IRQHandler
    participant Callback as HAL_UART_RxCpltCallback
    participant Ring as Ring Buffer (Circular)

    HW->>ISR: Genera IRQ (Carácter recibido en RDR)
    activate ISR
    ISR->>Callback: Despacha callback de recepción de HAL
    activate Callback
    alt rs485_tx_active == 1 (Transmitiendo)
        Callback-->>ISR: Ignorar byte (Prevención de Eco)
    else Buffer Circular lleno (head + 1 == tail)
        Callback->>Callback: Incrementar rs485_rx_overflow_count
    else Buffer Circular con espacio
        Callback->>Ring: Guardar rs485_rx_byte en rs485_rx_head
        Callback->>Callback: Incrementar rs485_rx_head
    end
    Callback->>HW: Reactivar HAL_UART_Receive_IT (1 byte)
    deactivate Callback
    deactivate ISR
```

<a id="sec-5-2"></a>
### **[5.2 Secuencia de Transmisión (TX)](#indice-5-2)**
Durante la transmisión, el periférico `USART2` asume el control del pin `PA1` (DE) a nivel de hardware, sin requerir software manual.

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplicación
    participant Driver as RS485_Write
    participant USART as Periférico USART2 (Hardware)
    participant PinDE as Pin PA1 (DE)
    participant TxCB as HAL_UART_TxCpltCallback

    App->>Driver: Llama a RS485_Write(data, len)
    activate Driver
    Driver->>Driver: rs485_tx_active = 1U
    Driver->>USART: HAL_UART_AbortReceive() (Detener RX)
    Driver->>Driver: rs485_tx_done = 0U
    
    Driver->>USART: HAL_UART_Transmit_IT(data, len)
    Note over USART,PinDE: El Hardware levanta automáticamente PA1 (DE)
    Note over USART: Transmite físicamente los bytes
    Note over USART,PinDE: Al enviar el bit de Stop, el Hardware baja automáticamente PA1 (DE)
    
    loop Polling hasta que finalice
        Driver->>Driver: Compara ticks con timeout de 100ms
        alt Timeout alcanzado
            Driver->>USART: HAL_UART_AbortTransmit()
            Driver->>Driver: Forzar rs485_tx_done = 1U
        end
    end
    
    USART->>TxCB: Transmisión completada (Interrupción TC)
    activate TxCB
    TxCB->>Driver: Establece rs485_tx_done = 1U
    deactivate TxCB

    Driver->>Driver: rs485_tx_active = 0U
    Driver->>USART: Rearma RX por IT (HAL_UART_Receive_IT)
    Driver-->>App: Retorna RS485_OK
    deactivate Driver
```
