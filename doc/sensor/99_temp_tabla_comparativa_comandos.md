<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [99 - Tabla Comparativa Temporal de Comandos](./00_sound_detector.md)

Este documento es una recopilación temporal que reúne las tablas resumen de comandos de tres canales de comunicación diferentes dentro de las tarjetas del ecosistema (USB de Sensor, RS485 de Sensor Master y RS485 de Indicator Responder) para facilitar su comparación directa y análisis.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Comandos del Canal USB-CDC (Sensor - Documento 35)](#sec-1)

### <a id="indice-2"></a> [2. Comandos del Canal RS485 - Master (Sensor - Documento 34)](#sec-2)

### <a id="indice-3"></a> [3. Comandos del Canal RS485 - Responder (Indicator - Documento 03)](#sec-3)

### <a id="indice-4"></a> [4. Propuesta de Cambios para Unificación (RS485 Híbrido)](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Comandos del Canal USB-CDC (Sensor - Documento 35)](#indice-1)**

Esta tabla resume los comandos de control que la tarjeta **Sensor** recibe por USB desde la aplicación Python u otra consola serie externa.

| Grupo | Comando | Formato de Envío (TX) | Formato de Respuesta (RX) | Fuente en Firmware |
| :--- | :--- | :--- | :--- | :--- |
| **Sistema** | `term` | `term\n` o `\r` | `[MODE] switched`<br>`to terminal\r\n` | [command_manager.c](../../Sensor13/Commands/Src/command_manager.c) |
| **Interfaz** | `led` | `led:<ID>,<ACT>\n` o `\r` | `[LED] LED<ID>`<br>`[on\|off\|toggle]\r\n` | [led_command.c](../../Sensor13/Commands/Src/led_command.c) |
| **Generación DAC** | `SetSignal` | `SetSignal:<CH>,<TYP>,`<br>`<AMP>,<FRQ>,<PHS>,<SMP>\n` o `\r` | `[SET_SIGNAL] CH<CH> OK`<br>`type:<TYP> ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `Set2Signals` | `Set2Signals:<T1>,<A1>,`<br>`<P1>,<T2>,<A2>,`<br>`<P2>,<F>,<S>\n` o `\r` | `[SET_SIGNAL] CH1 OK ...`<br>`\n[SET_SIGNAL] CH2 OK ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `AddSignal` | `AddSignal:<CH>,<TYP>,`<br>`<AMP>,<F_FACT>,`<br>`<PHS>,<SMP>\n` o `\r` | `[ADD_SIGNAL] CH<CH> OK`<br>`type:<TYP> ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `SetOffset` | `SetOffset:<CH>,<SMP>\n` o `\r` | `[SetOffset] CH<CH> OK`<br>`offset samples:<SMP>\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| **Configuración** | `SetSampling`<br>`Frequency` | `SetSampling`<br>`Frequency:<FS_HZ>\n` o `\r` | `[SET_SAMPLING]`<br>`requested:<F> Hz`<br>`effective:<F_EFF> Hz\r\n` | [set_sampling_frequency_](../../Sensor13/Commands/Src/set_sampling_frequency_command.c)<br>[command.c](../../Sensor13/Commands/Src/set_sampling_frequency_command.c) |
| **Adquisición** | `ReadADC` | `ReadADC\n` o `\r` | `[READ_ADC]s1,s2,...`<br>`\|s1,s2,...\|...\r\n` | [read_adc_command.c](../../Sensor13/Commands/Src/read_adc_command.c) |
| | `READ_RMS` | `READ_RMS:<C1>,<C2>,`<br>`<C3>,<C4>\n` o `\r` | `[READ_RMS,<r1>,`<br>`<r2>,<r3>,<r4>,END]\r\n` | [read_adc_command.c](../../Sensor13/Commands/Src/read_adc_command.c) |
| **Procesamiento FFT** | `ADC_FFT` | `ADC_FFT\n` o `\r` | `[ADC_FFT,size=<N>,`<br>`fs=<F>,ADC1..4,`<br>`FFT1..4,END]\r\n` | [read_adc_fft_command.c](../../Sensor13/Commands/Src/read_adc_fft_command.c) |
| | `ADC_FFT`<br>`_STATS` | `ADC_FFT_STATS\n` o `\r` | `[ADC_FFT_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,FFT1..4,`<br>`t_st1..4,END]\r\n` | [read_adc_fft_stats_](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c) |
| | `FFT_STATS` | `FFT_STATS\n` o `\r` | `[FFT_STATS,`<br>`size=<N>,fs=<F>,`<br>`FFT1..4,`<br>`t_stats_ch1..4,END]\r\n` | [fft_stats_command.c](../../Sensor13/Commands/Src/fft_stats_command.c) |
| | `ADC_FFTX`<br>`_STATS` | `ADC_FFTX_STATS\n` o `\r` | `[ADC_FFTX_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,FFTX1..4,`<br>`PHS1..4,END]\r\n` | [read_adc_fft_stats_](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c) |
| **Inerciales** | `accel` | `accel:<ACT>\n` o `\r` | `[accel] status=<VAL>\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `ReadAcc` | `ReadAcc\n` o `\r` | `[ACC,<x_raw>,`<br>`<y_raw>,<z_raw>]\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `ReadAcc_g` | `ReadAcc_g\n` o `\r` | `[ACC_G,<x_g>,`<br>`<y_g>,<z_g>]\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `SetAcc` | `SetAcc:<REG>,<VAL>\n` o `\r` | `[SetAcc] Register:<REG>`<br>`set to <VAL>\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `magraw` | `magraw\n` o `\r` | `[MAG_RAW,<x_raw>,`<br>`<y_raw>,<z_raw>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `ReadMag` | `ReadMag\n` o `\r` | `[MAG,<x_mgauss>,`<br>`<y_mgauss>,<z_mgauss>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `ReadHead` | `ReadHead\n` o `\r` | `[HEAD,<heading_deg>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `SetMag` | `SetMag:<REG>,<VAL>\n` o `\r` | `[SetMag] Register:<REG>`<br>`set to <VAL>\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| **Localización** | `SOUND`<br>`_START` | `SOUND_START\n` o `\r` | `[OK,SOUND_START]\r\n` | [sound_detection.c](../../Sensor13/Commands/Src/sound_detection.c) |
| | `SOUND`<br>`_STOP` | `SOUND_STOP\n` o `\r` | `[OK SOUND_STOP]\r\n` | [sound_detection.c](../../Sensor13/Commands/Src/sound_detection.c) |
| | `DOA_2D` | `DOA_2D\n` o `\r` | `[DOA_2D,status=OK,`<br>`angle=<ang>,`<br>`confidence=<c>]\r\n` | [read_doa_2d_command.c](../../Sensor13/Commands/Src/read_doa_2d_command.c) |
| | `DOA_EST` | `DOA_EST\n` o `\r` | `[DOA_EST,ch1..4,`<br>`angle,confidence]\r\n` | [read_doa_est_command.c](../../Sensor13/Commands/Src/read_doa_est_command.c) |
| **Correlación** | `ReadADC`<br>`_XCORR` | `ReadADC_XCORR\n` o `\r` | `[READ_ADC]ch1..4\n`<br>`[XCORR_MCU]lag12..34\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `ADC_XCORR`<br>`_STATS` | `ADC_XCORR_STATS\n` o `\r` | `[ADC_XCORR_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,XCORR12..34,`<br>`END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `ADC_XCORR`<br>`_RMS_STATS` | `ADC_XCORR_RMS_STATS\n` o `\r` | `[ADC_XCORR_RMS_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,RMS1..4,`<br>`XCORR,END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `XCORR_RMS`<br>`_STATS` | `XCORR_RMS_STATS\n` o `\r` | `[XCORR_RMS_STATS,`<br>`size=<N>,fs=<F>,`<br>`RMS1..4,XCORR12..34,`<br>`END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |

---

<a id="sec-2"></a>
## **[2. Comandos del Canal RS485 - Master (Sensor - Documento 34)](#indice-2)**

Esta tabla resume los comandos del protocolo diferencial RS485 emitidos por la tarjeta **Sensor60** actuando como **Master** de la red hacia el Responder.

| Función | Sintaxis Enviada (TX Master) | Respuesta Esperada (RX Master) | Bucle / Comando en Firmware |
| :--- | :--- | :--- | :--- |
| **Consulta de Batería** | `[GET_VOLTAGE]\r\n` | `[VOLTAGE=X.YYV]\r\n` | Bucle de sondeo (`App_RS485_PollAll`) y comando manual (`RS485_Ping_Command`) |
| **Control de LEDs** | `[SET_LED=id]\r\n`<br>(id: `1` a `12`) | `[LED_OK=id]\r\n` o<br>`[LED_ERR=...]\r\n` | Comando manual por consola USB (`rs485_command.c`) |
| **Envío de Ángulo TDOA** | `[SET_TDOA=value]\r\n`<br>(value: ej. `12.34`) | `[TDOA_OK=value]\r\n` | Comando manual por consola USB y tareas automáticas de localización |
| **Envío de Rumbo (Heading)** | `[SET_HEADING=value]\r\n`<br>(value: ej. `270.85`) | `[HEADING_OK=value]\r\n` | Comando manual por consola USB y sondeo del magnetómetro inercial |

---

<a id="sec-3"></a>
## **[3. Comandos del Canal RS485 - Responder (Indicator - Documento 03)](#indice-3)**

Esta tabla resume los comandos del bus diferencial RS485 recibidos e interpretados por la tarjeta **Indicator11** actuando como **Responder** (esclavo).

| Función | Comando Recibido (RX Responder) | Respuesta Transmitida (TX Responder) | Controlador en Firmware (UART RX) |
| :--- | :--- | :--- | :--- |
| **Lectura de Batería** | `[GET_VOLTAGE]\r\n` | `[VOLTAGE=X.YYV]\r\n` | Tarea principal en loop síncrono [rs485.c](../../indicator11/Core/Src/rs485.c#L404) |
| **Control de LEDs** | `[SET_LED=id]\r\n`<br>(id: `1` a `12`) | `[LED_OK=id]\r\n` o<br>`[LED_ERR=out_of_range]\r\n` o<br>`[LED_ERR=parse_failed]\r\n` | Tarea principal en loop síncrono [rs485.c](../../indicator11/Core/Src/rs485.c#L404) |
| **Ángulo TDOA** | `[SET_TDOA=value]\r\n`<br>(value: ej. `12.34`) | `[TDOA_OK=value]\r\n` | Tarea principal en loop síncrono [rs485.c](../../indicator11/Core/Src/rs485.c#L404) |
| **Ángulo Heading** | `[SET_HEADING=value]\r\n`<br>(value: ej. `270.85`) | `[HEADING_OK=value]\r\n` | Tarea principal en loop síncrono [rs485.c](../../indicator11/Core/Src/rs485.c#L404) |

---

<a id="sec-4"></a>
## **[4. Propuesta de Cambios para Unificación (RS485 Híbrido)](#indice-4)**

Para lograr la unificación de sintaxis entre ambos buses, se propone migrar el protocolo RS485 actual a un **sistema híbrido** que mantenga la seguridad contra el ruido físico mediante corchetes `[...]` pero adopte la semántica y separadores de la API USB (`COMANDO:ARG1,ARG2`).

A continuación se muestra el borrador de propuesta para cada comando RS485:

### 4.1 Comando de Control de LEDs (`led`)
*   **Sintaxis Antigua (RS485):** `[SET_LED=id]\r\n` (id: 1 a 12, asume acción de encendido)
*   **Sintaxis Propuesta (Unificada con USB):**
    *   **TX (Envío):** `led:<ID>,<ACT>\r\n` (donde `<ID>` es del 1 al 12 en Indicator, y `<ACT>` es `0`=apagar, `1`=encender, `2`=toggle)
    *   **RX (Respuesta):** `[LED] LED<ID> [on|off|toggle]\r\n`
*   **Nota de Implementación:** *Esta trama de respuesta no se implementará en el código todavía. Su definición de formato se mantiene de manera provisional ya que la sintaxis de respuesta podría modificarse más adelante.*

### 4.2 Comando de Lectura de Batería (`voltage`)
*   **Sintaxis Antigua (RS485):** `[GET_VOLTAGE]\r\n`
*   **Sintaxis Propuesta:**
    *   **TX (Envío):** `Read_Batt\r\n`
    *   **RX (Respuesta):** `Read_Batt:X.YYV\r\n` (donde `X.YY` es el voltaje medido por el Responder)

### 4.3 Comando de Envío de Ángulo TDOA (`tdoa`)
*   **Sintaxis Antigua (RS485):** `[SET_TDOA=value]\r\n`
*   **Sintaxis Propuesta:**
    *   **TX (Envío):** `DOA_2D:<ang>\n` o `\r` (donde `<ang>` es el ángulo entero `0..359`, ej: `0`, `45`, `210`, `359`)
    *   **RX (Respuesta):** `DOA_2D:<ang>\n` o `\r` (idéntico al comando TX de envío)

### 4.4 Comando de Envío de Rumbo (`heading`)
*   **Sintaxis Antigua (RS485):** `[SET_HEADING=value]\r\n`
*   **Sintaxis Propuesta:**
    *   **TX (Envío):** `Head:<ang>\n` o `\r` (donde `<ang>` es el rumbo entero `0..359`, ej: `0`, `45`, `210`, `359`)
    *   **RX (Respuesta):** `Head:<ang>\n` o `\r` (idéntico al comando TX de envío)

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 27/06/2026
*   **Estado:** Formateado según metodología
