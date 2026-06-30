<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [12 - Gestión de Comandos (Command Manager)](./00_sound_detector.md)

El **Command Manager** es el núcleo de la interfaz de control del firmware. Se encarga de recibir, parsear y despachar todas las peticiones que llegan desde el Dashboard (Python) o una terminal serie a través del puerto USB-CDC.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)

### <a id="indice-2"></a> [2. Funcionamiento Principal](#sec-2)
<a id="indice-2-1"></a> [2.1 Recepción de Datos](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Análisis del Protocolo (Parsing)](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Despacho de Comandos (Dispatching)](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Grupos de Comandos Implementados](#sec-3)

### <a id="indice-4"></a> [4. Filosofía de Desarrollo y Modularidad](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**

*   **Fuente**: [`command_manager.c`](../../Sensor13/Commands/Src/command_manager.c)
*   **Cabecera**: [`command_manager.h`](../../Sensor13/Commands/Inc/command_manager.h)

---

<a id="sec-2"></a>
## **[2. Funcionamiento Principal](#indice-2)**

El sistema utiliza un flujo de ejecución síncrono basado en una función principal `command_manager(void)` que es llamada desde el bucle principal de la aplicación.

<a id="sec-2-1"></a>
### **[2.1 Recepción de Datos](#indice-2-1)**

La función utiliza `gets_usb()` para realizar una lectura bloqueante del buffer de entrada. Los comandos deben finalizar con un carácter de nueva línea (`\n`).
```c
gets_usb(input, sizeof(input), 0); // Lectura bloqueante
```

<a id="sec-2-2"></a>
### **[2.2 Análisis del Protocolo (Parsing)](#indice-2-2)**

El protocolo utiliza un formato ASCII simple con separadores de dos puntos (`:`).
*   **Formato**: `COMANDO:ARGUMENTO1,ARGUMENTO2...`
*   **Lógica**: Se utiliza `strtok()` para separar el nombre del comando de sus argumentos.

```c
char *command = strtok(input, ":");
char *args    = strtok(NULL, ":");
```

<a id="sec-2-3"></a>
### **[2.3 Despacho de Comandos (Dispatching)](#indice-2-3)**

Una vez identificado el comando, el manager realiza una comparación de cadenas (`strcmp`) y delega la ejecución al módulo correspondiente.

---

<a id="sec-3"></a>
## **[3. Grupos de Comandos Implementados](#indice-3)**

| Grupo                  | Comandos Clave                            | Módulo Encargado                           |
| :--------------------- | :---------------------------------------- | :----------------------------------------- |
| **Sistema**            | `term`                                    | Lógica interna (cambio a modo Terminal)    |
| **Interfaz**           | `led`                                     | `led_command.c`                            |
| **Generación DAC**     | `SetSignal`, `AddSignal`, `SetOffset`     | `signal_commands.c`, `setsignal_command.c` |
| **Configuración**      | `SetSamplingFrequency`                    | `set_sampling_frequency_command.c`         |
| **Adquisición Raw**    | `ReadADC`, `READ_RMS`                     | `read_adc_command.c`                       |
| **Procesamiento FFT**  | `FFT`, `ADC_FFT`, `FFT_STATS`             | `fft.c`, `read_adc_fft_command.c`          |
| **Inerciales (I2C)**   | `accel`, `ReadAcc`, `ReadMag`, `ReadHead` | `accelerometer.c`, `magnetometer.c`        |
| **Localización (DOA)** | `SOUND_START`, `SOUND_STOP`               | `sound_detection.c`                        |
| **Correlación**        | `ReadADC_XCORR`, `ADC_XCORR_STATS`        | `read_adc_xcorr_command.c`                 |

---

<a id="sec-4"></a>
## **[4. Filosofía de Desarrollo y Modularidad](#indice-4)**

Para garantizar que el sistema sea escalable y fácil de mantener, seguimos tres principios básicos:

1.  **Dispatcher Limpio**: El `command_manager.c` debe actuar únicamente como un distribuidor. No debe contener lógica de procesamiento ni de parseo complejo de argumentos.
2.  **Delegación de Responsabilidad**: Cada archivo de comando (ej: `read_adc_command.c`) es responsable de parsear sus propios argumentos (usando `cmd_parser.h`) y de ejecutar su lógica.
3.  **Encapsulamiento**: Si un comando requiere cálculos específicos (como el RMS o la FFT), estos deben estar dentro de funciones dedicadas en su módulo, manteniendo el manager libre de dependencias matemáticas.

---
*Nota: Este diseño modular permite añadir nuevas funcionalidades simplemente añadiendo un nuevo `else if` y vinculando el archivo de comando correspondiente.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
