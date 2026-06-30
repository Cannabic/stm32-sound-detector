<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [02 - Driver RS485 en Indicator11](./00_indicator.md)

Este documento describe la arquitectura, el diseño interno y la API del driver de comunicación RS485 de bajo nivel implementado en el proyecto `Indicator11`. Este driver proporciona un canal de comunicación asíncrono y semi-dúplex (Half-Duplex) utilizando el periférico `USART1` de STM32F103, y es completamente autocontenido en inicialización de hardware y software (MSP).

> [!NOTE]
> Este documento detalla exclusivamente el **driver de transporte** de bajo nivel ([rs485.c](../../indicator11/Core/Src/rs485.c) y [rs485.h](../../indicator11/Core/Inc/rs485.h)). La capa de aplicación (procesamiento de comandos en `RS485_App_ProcessLoop`) se detalla en el documento de aplicación correspondiente.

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

El bus RS485 es por naturaleza semi-dúplex (Half-Duplex), compartiendo una única línea diferencial para transmitir y recibir. Por lo tanto, el microcontrolador debe controlar activamente el pin de dirección del transceptor RS485 (DE / ~RE) para conmutar entre transmisión y escucha.

El driver utiliza los siguientes pines GPIO mapeados en el puerto `GPIOA` del STM32F103C8T6 (configurados en [HAL_UART_MspInit](../../indicator11/Core/Src/rs485.c#L103)):

*   **USART1_TX ([PA9](../../indicator11/Core/Inc/main.h#L92))**: Transmisión de datos serie (Alternate Function Push-Pull, High Speed).
*   **USART1_RX ([PA10](../../indicator11/Core/Inc/main.h#L94))**: Recepción de datos serie (Input Floating, No Pull).
*   **RS485_DIR ([PA8](../../indicator11/Core/Inc/main.h#L90))**: Control de dirección del transceptor (Digital Output Standard).
    *   `HIGH` (1): Modo transmisión (Transceiver habilitado, Receptor deshabilitado).
    *   `LOW` (0): Modo escucha (Transceiver deshabilitado, Receptor habilitado).

### Diagrama de Conexiones Físicas

```mermaid
graph LR
    subgraph STM32F103 ["STM32F103 (Indicator11)"]
        PA9["PA9 / USART1_TX"]
        PA10["PA10 / USART1_RX"]
        PA8["PA8 / RS485_DIR"]
    end
    subgraph Transceiver ["Transceptor RS485"]
        TXD["TXD"]
        RXD["RXD"]
        DE_RE["DE / ~RE"]
    end
    PA9 -->|Datos de salida| TXD
    RXD -->|Datos de entrada| PA10
    PA8 -->|Control de Dirección| DE_RE
```

---

<a id="sec-2"></a>
## **[2. Gestión de Concurrencia y Ring Buffer de Recepción](#indice-2)**

Para garantizar la recepción de tramas a velocidades altas sin bloquear el hilo principal ni perder datos debido al procesamiento de la interfaz USB o LEDs, el driver implementa una recepción no bloqueante asistida por interrupción (`IT`) y gestionada mediante un buffer circular (Ring Buffer).

<a id="sec-2-1"></a>
### **[2.1 Estructura de Memoria y Variables Internas](#indice-2-1)**

Todas las variables de control y almacenamiento son estáticas y privadas dentro de [rs485.c](../../indicator11/Core/Src/rs485.c):

*   **`RS485_RX_Buffer`** ([rs485.c:L23](../../indicator11/Core/Src/rs485.c#L23)): Array circular de `256` bytes.
*   **`rs485_rx_head`** ([rs485.c:L27](../../indicator11/Core/Src/rs485.c#L27)): Índice donde la rutina ISR escribirá el próximo byte recibido.
*   **`rs485_rx_tail`** ([rs485.c:L28](../../indicator11/Core/Src/rs485.c#L28)): Índice donde la aplicación consumirá el próximo byte.
*   **`rs485_rx_overflow_count`** ([rs485.c:L29](../../indicator11/Core/Src/rs485.c#L29)): Contador incremental de caracteres descartados por falta de espacio en el Ring Buffer.
*   **`rs485_rx_error_count`** ([rs485.c:L30](../../indicator11/Core/Src/rs485.c#L30)): Contador de errores de hardware (parity, frame, noise, overrun error).

<a id="sec-2-2"></a>
### **[2.2 Seguridad de Interrupciones (Thread Safety)](#indice-2-2)**

Las funciones críticas que interaccionan con los índices `rs485_rx_head` y `rs485_rx_tail` ejecutan secciones críticas donde se guardan los registros de máscara de prioridad de interrupción (PRIMASK), se deshabilitan las interrupciones del sistema, se realiza la lectura y luego se restauran. Esto previene condiciones de carrera si ocurriese una interrupción UART a mitad de la lectura:

```c
uint32_t primask = __get_PRIMASK();
__disable_irq();
// Lectura/Modificación segura de head/tail
if (primask == 0U) {
  __enable_irq();
}
```

---

<a id="sec-3"></a>
## **[3. Prevención de Eco en Comunicación Semi-Dúplex (Half-Duplex)](#indice-3)**

Dado que las líneas TX y RX están internamente unidas en el transceptor y conectadas al bus de datos común, si se transmite una ráfaga de datos mientras el receptor UART está activo, los datos transmitidos podrían recibirse de vuelta en el receptor como "eco". 

El driver previene esto desactivando proactivamente el receptor y bloqueando los callbacks de recepción durante el proceso de transmisión:

1.  **Activación de Dirección y Bloqueo**:
    *   Se escribe un valor `HIGH` en `RS485_DIR` (PA8).
    *   Se activa la bandera `rs485_tx_active = 1U`.
    *   Se aborta la recepción pendiente por interrupción llamando a `HAL_UART_AbortReceive()`.
    *   Se limpian los flags y registros de datos de recepción mediante [RS485_FlushRxHardware](../../indicator11/Core/Src/rs485.c#L152).
2.  **Transmisión**:
    *   Se inicia la transmisión por interrupción con `HAL_UART_Transmit_IT()`.
    *   Se realiza una espera no bloqueante controlada por tiempo con un timeout de `100` ms (`RS485_TX_COMPLETE_TIMEOUT_MS`).
3.  **Finalización de Transmisión y Restauración**:
    *   Al concluir la transmisión, se ejecuta [HAL_UART_TxCpltCallback](../../indicator11/Core/Src/rs485.c#L352) que delega en [RS485_TxCpltCallback](../../indicator11/Core/Src/rs485.c#L342).
    *   El pin `RS485_DIR` conmuta inmediatamente a `LOW` (modo recepción).
    *   Se restablece la bandera `rs485_tx_active = 0U`.
    *   Se vacía cualquier residuo de ruido o eco residual en el receptor y se reanuda la recepción asíncrona de 1 byte mediante `HAL_UART_Receive_IT()`.

---

<a id="sec-4"></a>
## **[4. API Pública del Driver](#indice-4)**

La API pública se define en [rs485.h](../../indicator11/Core/Inc/rs485.h) y proporciona los siguientes métodos:

<a id="sec-4-1"></a>
### **[4.1 Inicialización y Control](#indice-4-1)**

*   #### [RS485_Init](../../indicator11/Core/Src/rs485.c#L43)
    `RS485_StatusTypeDef RS485_Init(uint32_t baudrate)`
    Inicializa el periférico `USART1` con la velocidad en baudios especificada (`baudrate`), configura los pines en la MSP y arranca la recepción de 1 byte por interrupción.
    *   **Retorno**: [RS485_OK](../../indicator11/Core/Inc/rs485.h#L21) en caso de éxito; [RS485_ERROR](../../indicator11/Core/Inc/rs485.h#L22) si falla la inicialización UART o la recepción inicial.

*   #### [RS485_DeInit](../../indicator11/Core/Src/rs485.c#L90)
    `void RS485_DeInit(void)`
    Detiene cualquier transmisión o recepción en curso, desconfigura la UART y sus GPIOs asociados y libera los recursos en el microcontrolador.

*   #### [RS485_IsInitialized](../../indicator11/Core/Src/rs485.c#L181)
    `uint8_t RS485_IsInitialized(void)`
    *   **Retorno**: `1` si el driver está inicializado y operativo, `0` en caso contrario.

*   #### [RS485_GetBaudrate](../../indicator11/Core/Src/rs485.c#L186)
    `uint32_t RS485_GetBaudrate(void)`
    *   **Retorno**: Baudrate actual del periférico UART.

<a id="sec-4-2"></a>
### **[4.2 Lectura de Datos (Entrada No Bloqueante)](#indice-4-2)**

*   #### [RS485_Available](../../indicator11/Core/Src/rs485.c#L191)
    `uint16_t RS485_Available(void)`
    Calcula cuántos bytes se han recibido en el Ring Buffer y están listos para ser leídos por la aplicación.
    *   **Retorno**: Número de bytes disponibles para lectura. Protegido por secciones críticas.

*   #### [RS485_ReadByte](../../indicator11/Core/Src/rs485.c#L214)
    `int RS485_ReadByte(void)`
    Extrae un único byte del Ring Buffer si está disponible.
    *   **Retorno**: El byte consumido (0 a 255) o `-1` si el buffer estaba vacío. Operación thread-safe.

*   #### [RS485_GetLine](../../indicator11/Core/Src/rs485.c#L238)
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

*   #### [RS485_Write](../../indicator11/Core/Src/rs485.c#L278)
    `RS485_StatusTypeDef RS485_Write(const uint8_t *data, size_t len)`
    Escribe un bloque binario de datos sobre el bus serie.
    Conmuta el transceptor a modo TX (`DIR` = `HIGH`), aborta la recepción actual, inicia la transmisión mediante interrupción y bloquea la ejecución del hilo de llamada (hasta `100` ms) hasta confirmar que todos los bits salieron físicamente del registro de desplazamiento de la UART. Tras finalizar, conmuta el transceptor a `LOW` y reanuda la escucha asíncrona.
    *   **Parámetros**:
        *   `data`: Puntero al buffer con la información a transmitir.
        *   `len`: Cantidad de bytes a escribir.
    *   **Retorno**: [RS485_OK](../../indicator11/Core/Inc/rs485.h#L21) en transmisión exitosa; [RS485_ERROR](../../indicator11/Core/Inc/rs485.h#L22) si hay puntero inválido, longitud fuera de rango, fallo de hardware, o timeout.

*   #### [RS485_Printf](../../indicator11/Core/Src/rs485.c#L320)
    `void RS485_Printf(const char *format, ...)`
    Función de utilidad basada en `vsnprintf` que permite enviar cadenas de texto formateadas por el bus RS485 de forma simple.
    *   **Parámetros**: Cadena de formato de estilo `printf` y parámetros variables.

---

<a id="sec-5"></a>
## **[5. Flujos de Control Internos](#indice-5)**

A continuación se ilustran los flujos de control del driver a bajo nivel en la recepción y transmisión.

<a id="sec-5-1"></a>
### **[5.1 Secuencia de Recepción Asíncrona (RX)](#indice-5-1)**
El periférico de hardware genera una interrupción por cada carácter entrante. La rutina del controlador extrae el byte de la UART y lo añade al buffer circular.

```mermaid
sequenceDiagram
    autonumber
    participant HW as Periférico UART
    participant ISR as Rutina USART1_IRQHandler
    participant Callback as HAL_UART_RxCpltCallback
    participant Ring as Ring Buffer (Circular)

    HW->>ISR: Genera IRQ (Carácter recibido en DR)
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
Para transmitir datos en un bus semi-dúplex se requiere conmutar la dirección física, silenciar al receptor y esperar a que el hardware complete el vaciado de los buffers físicos de transmisión antes de restaurar el modo receptor.

```mermaid
sequenceDiagram
    autonumber
    participant App as Aplicación
    participant Driver as RS485_Write
    participant GPIO as GPIOA (PA8 / DIR)
    participant HW as Periférico UART
    participant TxCB as HAL_UART_TxCpltCallback

    App->>Driver: Llama a RS485_Write(data, len)
    activate Driver
    Driver->>GPIO: Escribe HIGH (Modo Transmisión)
    Driver->>Driver: rs485_tx_active = 1U
    Driver->>HW: HAL_UART_AbortReceive() (Detener RX)
    Driver->>Driver: rs485_tx_done = 0U
    Driver->>HW: HAL_UART_Transmit_IT(data, len)
    
    Note over Driver,HW: Comienza transmisión física asíncrona
    
    loop Espera Activa con Timeout
        Driver->>Driver: Compara ticks con timeout de 100ms
        alt Timeout alcanzado
            Driver->>HW: HAL_UART_AbortTransmit()
            Driver->>Driver: Forzar rs485_tx_done = 1U
        end
    end
    
    HW->>TxCB: Transmisión completada (Interrupción TC)
    activate TxCB
    TxCB->>Driver: Modifica rs485_tx_done = 1U
    TxCB->>GPIO: Escribe LOW (Modo Escucha)
    deactivate TxCB

    Driver->>GPIO: Asegura LOW en DIR
    Driver->>Driver: rs485_tx_active = 0U
    Driver->>HW: Reactiva RX por IT (HAL_UART_Receive_IT)
    Driver-->>App: Retorna RS485_OK
    deactivate Driver
```
