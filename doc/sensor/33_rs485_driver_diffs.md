<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [33 - Diferencias entre Drivers RS485 (Sensor60 vs Indicator11)](./00_sound_detector.md)

Este documento analiza de forma comparativa las diferencias de hardware, inicialización, control de flujo y diseño de la API entre el driver RS485 del master **Sensor60** (STM32G473) y el responder **Indicator11** (STM32F103).

---

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Tabla Comparativa de Alto Nivel](#sec-1)

### <a id="indice-2"></a> [2. Diferencias Detalladas](#sec-2)
<a id="indice-2-1"></a> [2.1 Gestión del Pin de Dirección](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Inicialización en Capa HAL](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Configuración de Relojes](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Firma de Funciones y Diagnóstico](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Estrategia de Purga RX (Flush)](#sec-2-5)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Tabla Comparativa de Alto Nivel](#indice-1)**

| Característica | Sensor60 (STM32G473) | Indicator11 (STM32F103) |
| :--- | :--- | :--- |
| **Periférico UART** | `USART2` | `USART1` |
| **Control de Dirección (DIR)** | **Hardware** (Automatizado por el periférico) | **Software** (Toggling manual por GPIO) |
| **Pin de Dirección** | `PA1` (`USART2_DE`) | `PA8` (Standard Output GPIO) |
| **Pines de Comunicación** | `PA2` (TX), `PA3` (RX) | `PA9` (TX), `PA10` (RX) |
| **Función Alternativa GPIO** | `GPIO_AF7_USART2` para TX, RX y DE | `GPIO_MODE_AF_PP` (TX), `GPIO_MODE_INPUT` (RX) |
| **API de Inicialización** | `RS485_Init(baudrate, mode)` | `RS485_Init(baudrate)` |
| **Funciones de Diagnóstico** | Expone getters para overflow y errores de línea | Contadores internos privados sin getters de API |
| **Método de Limpieza RX** | Comando por registro (`UART_RXDATA_FLUSH_REQUEST`) | Lectura dummy del registro de datos (`DR`) |

---

<a id="sec-2"></a>
## **[2. Diferencias Detalladas](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Gestión del Pin de Dirección (DIR / DE)](#indice-2-1)**

La diferencia más significativa radica en el control del pin del transceptor que conmuta entre transmisión y escucha:

*   **En [Sensor60](../../Sensor60/Core/Src/rs485.c)**:
    Se aprovecha el hardware nativo del STM32G4. El pin `PA1` está configurado con función alternativa `GPIO_AF7_USART2` como `USART2_DE` (Driver Enable). El periférico de hardware levanta y baja de forma totalmente automatizada el pin de dirección con precisión de microsegundos antes y después de cada byte transmitido. No hay llamadas a `HAL_GPIO_WritePin` en el driver.
*   **En [Indicator11](../../indicator11/Core/Src/rs485.c)**:
    Dado que el STM32F103 no dispone de esta característica nativa en la USART (o no está configurada de ese modo), el pin `PA8` se controla mediante software. En la función `RS485_Write` se pone el pin en `HIGH` manualmente, y se vuelve a poner en `LOW` dentro del callback de transmisión finalizada (`HAL_UART_TxCpltCallback`) o tras vencer el timeout.

<a id="sec-2-2"></a>
### **[2.2 Inicialización del Periférico en la Capa HAL](#indice-2-2)**

*   **En [Sensor60](../../Sensor60/Core/Src/rs485.c#L67)**:
    Se requiere inicializar el periférico mediante la extensión de RS485 de HAL:
    ```c
    HAL_RS485Ex_Init(&huart2, UART_DE_POLARITY_HIGH, 0, 0);
    ```
    Además, la familia G4 posee registros de control de FIFO y prescalado que se inicializan de forma explícita en `Sensor60` (como la función `HAL_UARTEx_DisableFifoMode`).
*   **En [Indicator11](../../indicator11/Core/Src/rs485.c#L61)**:
    Se inicializa usando la API estándar de UART:
    ```c
    HAL_UART_Init(&huart1);
    ```

<a id="sec-2-3"></a>
### **[2.3 Configuración de Relojes de Hardware (MSP)](#indice-2-3)**

*   **En [Sensor60](../../Sensor60/Core/Src/rs485.c#L130)**:
    El microcontrolador STM32G4 requiere configurar previamente la fuente de reloj para la USART2 mediante periféricos extendidos (`PeriphClkInit.Usart2ClockSelection = RCC_USART2CLKSOURCE_PCLK1`) antes de activar el clock.
*   **En [Indicator11](../../indicator11/Core/Src/rs485.c#L103)**:
    Se habilita el reloj directamente sobre el bus APB correspondiente sin configuraciones de multiplexado adicionales:
    ```c
    __HAL_RCC_USART1_CLK_ENABLE();
    ```

<a id="sec-2-4"></a>
### **[2.4 Firma de Funciones y Diagnóstico en la API](#indice-2-4)**

Las cabeceras [rs485.h (Sensor60)](../../Sensor60/Core/Inc/rs485.h) e [rs485.h (Indicator11)](../../indicator11/Core/Inc/rs485.h) tienen pequeñas divergencias:

*   **Inicialización**:
    *   `Sensor60`: `RS485_Init(uint32_t baudrate, uint8_t mode)` donde obliga a pasar un argumento de modo (actualmente restringido a `RS485_MODE_IT`).
    *   `Indicator11`: `RS485_Init(uint32_t baudrate)` simplificado que asume internamente el modo de interrupciones.
*   **Funciones de Diagnóstico (Getters)**:
    *   `Sensor60` proporciona acceso a los contadores de errores para telemetría:
        *   `RS485_GetOverflowCount(void)`
        *   `RS485_GetErrorCount(void)`
    *   `Indicator11` mantiene estas variables estáticas inaccesibles fuera del archivo `rs485.c`.

<a id="sec-2-5"></a>
### **[2.5 Estrategia de Purga del Periférico (Flush RX)](#indice-2-5)**

Para evitar la entrada de ruidos al rearmar el receptor, ambos drivers purgan la UART de forma distinta según las capacidades de su silicio:

*   **En [Sensor60](../../Sensor60/Core/Src/rs485.c#L196)**:
    Utiliza el comando específico del periférico USART de nueva generación para limpiar el búfer hardware:
    ```c
    __HAL_UART_SEND_REQ(&huart2, UART_RXDATA_FLUSH_REQUEST);
    ```
*   **En [Indicator11](../../indicator11/Core/Src/rs485.c#L152)**:
    Realiza una lectura simulada ("dummy read") del registro de datos hardware `DR` para vaciar cualquier carácter residual:
    ```c
    volatile uint32_t tmpreg = huart1.Instance->DR;
    (void)tmpreg;
    ```
