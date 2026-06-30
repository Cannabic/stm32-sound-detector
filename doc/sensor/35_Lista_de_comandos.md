<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [35 - Lista Completa de Comandos](./00_sound_detector.md)

Este documento actúa como la referencia unificada y definitiva de todos los comandos ASCII implementados en el firmware del STM32G473 (tarjeta **Sensor**). Aquí se detalla la sintaxis exacta de envío (TX), el formato de respuesta del microcontrolador (RX), los archivos fuente involucrados y su estado de documentación.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Resumen General de Comandos](#sec-1)

### <a id="indice-2"></a> [2. Detalles por Grupo Funcional](#sec-2)
<a id="indice-2-1"></a> [2.1 Sistema y Modos](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Interfaz LED](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Generación DAC](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Configuración de Muestreo](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Captura Raw ADC](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Procesamiento FFT](#sec-2-6)<br>
<a id="indice-2-7"></a> [2.7 Sensores Inerciales (I2C)](#sec-2-7)<br>
<a id="indice-2-8"></a> [2.8 Detección y Localización (DOA)](#sec-2-8)<br>
<a id="indice-2-9"></a> [2.9 Correlación Cruzada (XCORR)](#sec-2-9)<br>

### <a id="indice-3"></a> [3. Abreviaciones y Convenciones](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Resumen General de Comandos](#indice-1)**

A continuación se muestra el mapa completo de comandos del despachador síncrono del archivo [command_manager.c](../../Sensor13/Commands/Src/command_manager.c).

| Grupo | Comando | Formato de Envío (TX) | Formato de Respuesta (RX) | Fuente en Firmware |
| :--- | :--- | :--- | :--- | :--- |
| **Sistema** | `term` | `term` | `[MODE] switched`<br>`to terminal\r\n` | [command_manager.c](../../Sensor13/Commands/Src/command_manager.c) |
| **Interfaz** | `led` | `led:<ID>,<ACT>` | `[LED] LED<ID>`<br>`[on\|off\|toggle]\r\n` | [led_command.c](../../Sensor13/Commands/Src/led_command.c) |
| **Generación DAC** | `SetSignal` | `SetSignal:<CH>,<TYP>,`<br>`<AMP>,<FRQ>,<PHS>,<SMP>` | `[SET_SIGNAL] CH<CH> OK`<br>`type:<TYP> ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `Set2Signals` | `Set2Signals:<T1>,<A1>,`<br>`<P1>,<T2>,<A2>,`<br>`<P2>,<F>,<S>` | `[SET_SIGNAL] CH1 OK ...`<br>`\n[SET_SIGNAL] CH2 OK ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `AddSignal` | `AddSignal:<CH>,<TYP>,`<br>`<AMP>,<F_FACT>,`<br>`<PHS>,<SMP>` | `[ADD_SIGNAL] CH<CH> OK`<br>`type:<TYP> ...\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| | `SetOffset` | `SetOffset:<CH>,<SMP>` | `[SetOffset] CH<CH> OK`<br>`offset samples:<SMP>\r\n` | [signal_commands.c](../../Sensor13/Commands/Src/signal_commands.c) |
| **Configuración** | `SetSampling`<br>`Frequency` | `SetSampling`<br>`Frequency:<FS_HZ>` | `[SET_SAMPLING]`<br>`requested:<F> Hz`<br>`effective:<F_EFF> Hz\r\n` | [set_sampling_frequency_](../../Sensor13/Commands/Src/set_sampling_frequency_command.c)<br>[command.c](../../Sensor13/Commands/Src/set_sampling_frequency_command.c) |
| **Adquisición** | `ReadADC` | `ReadADC` | `[READ_ADC]s1,s2,...`<br>`\|s1,s2,...\|...\r\n` | [read_adc_command.c](../../Sensor13/Commands/Src/read_adc_command.c) |
| | `READ_RMS` | `READ_RMS:<C1>,<C2>,`<br>`<C3>,<C4>` | `[READ_RMS,<r1>,`<br>`<r2>,<r3>,<r4>,END]\r\n` | [read_adc_command.c](../../Sensor13/Commands/Src/read_adc_command.c) |
| **Procesamiento FFT** | `ADC_FFT` | `ADC_FFT` | `[ADC_FFT,size=<N>,`<br>`fs=<F>,ADC1..4,`<br>`FFT1..4,END]\r\n` | [read_adc_fft_command.c](../../Sensor13/Commands/Src/read_adc_fft_command.c) |
| | `ADC_FFT`<br>`_STATS` | `ADC_FFT_STATS` | `[ADC_FFT_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,FFT1..4,`<br>`t_st1..4,END]\r\n` | [read_adc_fft_stats_](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c) |
| | `FFT_STATS` | `FFT_STATS` | `[FFT_STATS,`<br>`size=<N>,fs=<F>,`<br>`FFT1..4,`<br>`t_stats_ch1..4,END]\r\n` | [fft_stats_command.c](../../Sensor13/Commands/Src/fft_stats_command.c) |
| | `ADC_FFTX`<br>`_STATS` | `ADC_FFTX_STATS` | `[ADC_FFTX_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,FFTX1..4,`<br>`PHS1..4,END]\r\n` | [read_adc_fft_stats_](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c) |
| **Inerciales** | `accel` | `accel:<ACT>` | `[accel] status=<VAL>\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `ReadAcc` | `ReadAcc` | `[ACC,<x_raw>,`<br>`<y_raw>,<z_raw>]\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `ReadAcc_g` | `ReadAcc_g` | `[ACC_G,<x_g>,`<br>`<y_g>,<z_g>]\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `SetAcc` | `SetAcc:<REG>,<VAL>` | `[SetAcc] Register:<REG>`<br>`set to <VAL>\r\n` | [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c) |
| | `magraw` | `magraw` | `[MAG_RAW,<x_raw>,`<br>`<y_raw>,<z_raw>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `ReadMag` | `ReadMag` | `[MAG,<x_mgauss>,`<br>`<y_mgauss>,<z_mgauss>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `ReadHead` | `ReadHead` | `[HEAD,<heading_deg>]\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| | `SetMag` | `SetMag:<REG>,<VAL>` | `[SetMag] Register:<REG>`<br>`set to <VAL>\r\n` | [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c) |
| **Localización** | `SOUND`<br>`_START` | `SOUND_START` | `[OK,SOUND_START]\r\n` | [sound_detection.c](../../Sensor13/Commands/Src/sound_detection.c) |
| | `SOUND`<br>`_STOP` | `SOUND_STOP` | `[OK SOUND_STOP]\r\n` | [sound_detection.c](../../Sensor13/Commands/Src/sound_detection.c) |
| | `DOA_2D` | `DOA_2D` | `[DOA_2D,status=OK,`<br>`angle=<ang>,`<br>`confidence=<c>]\r\n` | [read_doa_2d_command.c](../../Sensor13/Commands/Src/read_doa_2d_command.c) |
| | `DOA_EST` | `DOA_EST` | `[DOA_EST,ch1..4,`<br>`angle,confidence]\r\n` | [read_doa_est_command.c](../../Sensor13/Commands/Src/read_doa_est_command.c) |
| **Correlación** | `ReadADC`<br>`_XCORR` | `ReadADC_XCORR` | `[READ_ADC]ch1..4\n`<br>`[XCORR_MCU]lag12..34\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `ADC_XCORR`<br>`_STATS` | `ADC_XCORR_STATS` | `[ADC_XCORR_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,XCORR12..34,`<br>`END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `ADC_XCORR`<br>`_RMS_STATS` | `ADC_XCORR_RMS_STATS` | `[ADC_XCORR_RMS_STATS,`<br>`size=<N>,fs=<F>,`<br>`ADC1..4,RMS1..4,`<br>`XCORR,END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |
| | `XCORR_RMS`<br>`_STATS` | `XCORR_RMS_STATS` | `[XCORR_RMS_STATS,`<br>`size=<N>,fs=<F>,`<br>`RMS1..4,XCORR12..34,`<br>`END]\r\n` | [read_adc_xcorr_](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)<br>[command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c) |

---

<a id="sec-2"></a>
## **[2. Detalles por Grupo Funcional](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Sistema y Modos](#indice-2-1)**

*   **`term`**
    *   **TX**: `term\n`
    *   **RX**: `[MODE] switched to terminal\r\n`
    *   **Descripción**: Cambia el comportamiento del microcontrolador al **Modo Terminal interactivo** (consola con menú de usuario legible en ASCII).
    *   **Documentación**: [09_Modo_Terminal_Consola.md](./09_Modo_Terminal_Consola.md).

---

<a id="sec-2-2"></a>
### **[2.2 Interfaz LED](#indice-2-2)**

*   **`led`**
    *   **TX**: `led:<LED_ID>,<ACTION>\n`
        *   `<LED_ID>`: `0` (LED de usuario principal).
        *   `<ACTION>`: `0` (apagar), `1` (encender), `2` (alternar/toggle).
    *   **RX (Éxito)**: `[LED] LED0 on\r\n` (o `off` o `toggle`).
    *   **RX (Error)**: `[LED] missing args\r\n`, `[LED] invalid args\r\n` o `[LED] out of range\r\n`.
    *   **Documentación**: [02_Comando_LED.md](./02_Comando_LED.md).

---

<a id="sec-2-3"></a>
### **[2.3 Generación DAC](#indice-2-3)**

Documentación completa en [03_Comandos_Generacion_Señal.md](./03_Comandos_Generacion_Señal.md).

*   **`SetSignal`**
    *   **TX**: `SetSignal:<CH>,<TYPE>,<AMP>,<FREQ>,<PHASE>,<SAMPLES>\n`
        *   `<CH>`: `1` o `2` (canal DAC).
        *   `<TYPE>`: `1` (Seno), `2` (Triangular), `3` (Cuadrada).
        *   `<AMP>`: `0` - `2047` (amplitud pico).
        *   `<FREQ>`: Frecuencia en Hz.
        *   `<PHASE>`: Fase en décimas de grado (ej. `900` = 90.0°).
        *   `<SAMPLES>`: Muestras del buffer por ciclo (típicamente `100`).
    *   **RX**: `[SET_SIGNAL] CH1 OK type:1 amp:1000 freq:1000 phase:0.0 samples:100\r\n`

*   **`Set2Signals`**
    *   **TX**: `Set2Signals:<TYPE1>,<AMP1>,<PHASE1>,<TYPE2>,<AMP2>,<PHASE2>,<FREQ>,<SAMPLES>\n`
    *   **RX**: Retorna dos líneas confirmando la inicialización en cascada del CH1 y CH2:
        ```text
        [SET_SIGNAL] CH1 OK type:<T1> amp:<A1> freq:<F> phase:<P1> samples:<S>
        [SET_SIGNAL] CH2 OK type:<T2> amp:<A2> freq:<F> phase:<P2> samples:<S>\r\n
        ```

*   **`AddSignal`**
    *   **TX**: `AddSignal:<CH>,<TYPE>,<AMP>,<FREQ_FACTOR>,<PHASE>,<SAMPLES>\n`
        *   `<FREQ_FACTOR>`: Factor de escala × 1000 expresado en formato entero (ej. `2000` para 2.0x).
    *   **RX**: `[ADD_SIGNAL] CH1 OK type:1 amp:500 factor:2.000 phase:0.0 samples:100\r\n`

*   **`SetOffset`**
    *   **TX**: `SetOffset:<CH>,<SAMPLES>\n`
    *   **RX**: `[SetOffset] CH1 OK offset samples:100\r\n`

---

<a id="sec-2-4"></a>
### **[2.4 Configuración de Muestreo](#indice-2-4)**

*   **`SetSamplingFrequency`**
    *   **TX**: `SetSamplingFrequency:<FS_HZ>\n`
        *   `<FS_HZ>`: Frecuencia en Hz entre `100` y `150000` (valor por defecto 48000 Hz, típico 96000 Hz).
    *   **RX**: `[SET_SAMPLING] requested:96000 Hz effective:96001.25 Hz\r\n`
    *   **Documentación**: [04_Comando_Frecuencia_Muestreo.md](./04_Comando_Frecuencia_Muestreo.md).

---

<a id="sec-2-5"></a>
### **[2.5 Captura Raw ADC](#sec-2-5)**

Documentación completa en [05_Comandos_Adquisicion_ADC.md](./05_Comandos_Adquisicion_ADC.md).

*   **`ReadADC`**
    *   **TX**: `ReadADC\n`
    *   **RX**: `[READ_ADC]s1_ch1,s2_ch1,...,sN_ch1|s1_ch2,...,sN_ch2|s1_ch3,...,sN_ch3|s1_ch4,...,sN_ch4\r\n`
        *   Envía de forma compacta e intercalada el buffer de 12 bits de los 4 micrófonos para $N$ muestras (`SIGNAL_BUFFER_SIZE` = 512).

*   **`READ_RMS`**
    *   **TX**: `READ_RMS:<CH1_EN>,<CH2_EN>,<CH3_EN>,<CH4_EN>\n`
        *   `<CHx_EN>`: `1` para habilitar la medición del canal, `0` para ignorarlo.
    *   **RX**: `[READ_RMS,rms_val1,rms_val2,rms_val3,rms_val4,END]\r\n`
        *   Los valores son números reales calculados tras restar el nivel DC medio.

---

<a id="sec-2-6"></a>
### **[2.6 Procesamiento FFT](#sec-2-6)**

Documentación completa en [06_Comandos_Procesamiento_FFT.md](./06_Comandos_Procesamiento_FFT.md).

*   **`ADC_FFT`**
    *   **TX**: `ADC_FFT\n`
    *   **RX**: `[ADC_FFT,size=512,fs=96000,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,FFT1:b1,...,b256,FFT2:...,FFT3:...,FFT4:...,END]\r\n`

*   **`ADC_FFT_STATS`**
    *   **TX**: `ADC_FFT_STATS\n`
    *   **RX**: `[ADC_FFT_STATS,size=512,fs=96000,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,FFT1:b1,...,b256,FFT2:...,FFT3:...,FFT4:...,t_stats_ch1=150,t_stats_ch2=148,t_stats_ch3=151,t_stats_ch4=149,END]\r\n`

*   **`FFT_STATS`**
    *   **TX**: `FFT_STATS\n`
    *   **RX**: `[FFT_STATS,size=512,fs=96000,FFT1:b1,...,b256,FFT2:...,FFT3:...,FFT4:...,t_stats_ch1=150,t_stats_ch2=148,t_stats_ch3=151,t_stats_ch4=149,END]\r\n`

*   **`ADC_FFTX_STATS`** (Análisis complejo)
    *   **TX**: `ADC_FFTX_STATS\n`
    *   **RX**: `[ADC_FFTX_STATS,size=512,fs=96000,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,FFTX1:b1_mag,b1_phs,...,b256_mag,b256_phs,FFTX2:...,FFTX3:...,FFTX4:...,t_stats=650,END]\r\n`

---

<a id="sec-2-7"></a>
### **[2.7 Sensores Inerciales (I2C)](#sec-2-7)**

Documentación completa en [07_Comandos_Navegacion_Inerciales.md](./07_Comandos_Navegacion_Inerciales.md).

*   **`accel`**
    *   **TX**: `accel:<ACTION>\n`
        *   `<ACTION>`: `start`, `stop` o `status`.
    *   **RX**: `[accel] status=1\r\n` (o `0`).

*   **`ReadAcc`** (Cuentas Raw)
    *   **TX**: `ReadAcc\n`
    *   **RX**: `[ACC,acc_x_raw,acc_y_raw,acc_z_raw]\r\n`

*   **`ReadAcc_g`** (Valores en gravedad)
    *   **TX**: `ReadAcc_g\n`
    *   **RX**: `[ACC_G,x_float_g,y_float_g,z_float_g]\r\n`

*   **`SetAcc`** (Acceso a registro)
    *   **TX**: `SetAcc:<REG_HEX>,<VAL_HEX>\n`
    *   **RX**: `[SetAcc] Register:<REG_HEX> set to <VAL_HEX>\r\n`

*   **`magraw`**
    *   **TX**: `magraw\n`
    *   **RX**: `[MAG_RAW,mag_x_raw,mag_y_raw,mag_z_raw]\r\n`

*   **`ReadMag`**
    *   **TX**: `ReadMag\n`
    *   **RX**: `[MAG,mag_x_mgauss,mag_y_mgauss,mag_z_mgauss]\r\n`

*   **`ReadHead`**
    *   **TX**: `ReadHead\n`
    *   **RX**: `[HEAD,heading_deg]\r\n`

*   **`SetMag`**
    *   **TX**: `SetMag:<REG_HEX>,<VAL_HEX>\n`
    *   **RX**: `[SetMag] Register:<REG_HEX> set to <VAL_HEX>\r\n`

---

<a id="sec-2-8"></a>
### **[2.8 Detección y Localización Sonora (DOA)](#sec-2-8)**

Documentación completa en [15_Localizacion_Sonora_DOA_TDOA.md](./15_Localizacion_Sonora_DOA_TDOA.md).

*   **`SOUND_START`**
    *   **TX**: `SOUND_START\n`
    *   **RX**: `[OK,SOUND_START]\r\n`
    *   **Descripción**: Activa el flag interno para que la tarea del DSP capture datos en bucle esperando eventos acústicos significativos.

*   **`SOUND_STOP`**
    *   **TX**: `SOUND_STOP\n`
    *   **RX**: `[OK SOUND_STOP]\r\n`
    *   **Descripción**: Detiene la vigilancia de sonido activa.

*   **`DOA_2D`**
    *   **TX**: `DOA_2D\n`
    *   **RX (Evento Acústico Detectado)**: `[DOA_2D,status=OK,angle=45.2,confidence=0.87]\r\n`
    *   **RX (Silencio / Espera Expirada)**: `[DOA_2D,status=TIMEOUT]\r\n` (Timeout forzado a los **2.0 segundos** de inactividad).

*   **`DOA_EST`**
    *   **TX**: `DOA_EST\n`
    *   **RX**: `[DOA_EST,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,angle=45.2,confidence=0.87]\r\n`
    *   **Descripción**: Muestra los buffers de captura correspondientes a la ventana que disparó la detección de ángulo.

---

<a id="sec-2-9"></a>
### **[2.9 Correlación Cruzada (XCORR)](#sec-2-9)**

Documentación completa en [08_Comandos_Correlacion_Cruzada.md](./08_Comandos_Correlacion_Cruzada.md).

*   **`ReadADC_XCORR`**
    *   **TX**: `ReadADC_XCORR\n`
    *   **RX** (Doble línea):
        ```text
        [READ_ADC]s1_ch1,...,s512_ch1|s1_ch2,...,s512_ch2|...
        [XCORR_MCU]lag12,lag13,lag14,lag23,lag24,lag34\r\n
        ```

*   **`ADC_XCORR_STATS`**
    *   **TX**: `ADC_XCORR_STATS\n`
    *   **RX**: `[ADC_XCORR_STATS,size=512,fs=96000,maxlag=64,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,XCORR12,lag12,t_xcorr12=25,XCORR13,lag13,t_xcorr13=24,...,t_total=180,END]\r\n`

*   **`ADC_XCORR_RMS_STATS`**
    *   **TX**: `ADC_XCORR_RMS_STATS\n`
    *   **RX**: `[ADC_XCORR_RMS_STATS,size=512,fs=96000,maxlag=64,ADC1:s1,...,s512,ADC2:...,ADC3:...,ADC4:...,RMS1=0.082,RMS2=0.079,RMS3=0.085,RMS4=0.081,XCORR12,lag12,t_xcorr12=25,...,t_total=185,END]\r\n`

*   **`XCORR_RMS_STATS`**
    *   **TX**: `XCORR_RMS_STATS\n`
    *   **RX**: `[XCORR_RMS_STATS,size=512,fs=96000,maxlag=64,RMS1=0.082,RMS2=0.079,RMS3=0.085,RMS4=0.081,XCORR12,lag12,t_xcorr12=25,XCORR13,lag13,t_xcorr13=24,...,t_total=160,END]\r\n`
        *   Esta trama optimiza la transferencia por el bus USB al evitar la descarga de los buffers de audio crudo (ADC).

---

<a id="sec-3"></a>
## **[3. Abreviaciones y Convenciones](#sec-3)**

Para mantener la tabla y los formatos compactos, se han utilizado los siguientes marcadores de datos:

*   **`s1, s2, ..., sN`** / **`s1_chX, ..., sN_chX`**: Muestras individuales digitales capturadas por el ADC de 12 bits (rango $0 - 4095$, típicamente $N = 512$ puntos).
*   **`b1, b2, ..., b(N/2)`**: Contenedores (bins) de magnitud espectral calculados por la FFT (rango de números reales positivos).
*   **`b1_mag, b1_phs, ...`**: Información espectral compleja con magnitud y fase asociada en grados.
*   **`<datos_ch1>|<datos_ch2>|...`**: buffers individuales de señal separados por el delimitador de tubería `|`.
*   **`lagXY`**: Número de muestras de desfase ($-\text{maxlag} \le \text{lag} \le \text{maxlag}$) estimadas por la correlación entre el canal $X$ y el canal $Y$.
*   **`t_xcorrXY`** / **`t_stats`** / **`t_total`**: Medidas de tiempo tomadas en tiempo real por los contadores de hardware del procesador STM32G473, expresadas en **microsegundos ($\mu\text{s}$)**.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 27/06/2026
*   **Estado:** Formateado según metodología
