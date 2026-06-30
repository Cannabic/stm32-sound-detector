<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [06 - Comandos de Procesamiento FFT](./00_sound_detector.md)

Este grupo de comandos gestiona el análisis espectral en el STM32G473 utilizando la librería **CMSIS-DSP**. El sistema utiliza algoritmos RFFT (Real FFT) y CFFT (Complex FFT) optimizados para procesar los 4 canales de audio simultáneamente.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Índice de Comandos](#sec-1)

### <a id="indice-2"></a> [2. Comparativa de Formatos](#sec-2)

### <a id="indice-3"></a> [3. Listado Detallado de Comandos](#sec-3)
<a id="indice-3-1"></a> [3.1 FFT (Procesamiento Básico)](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 ADC_FFT (Tiempo + Frecuencia)](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 FFT_STATS (Espectro con Métricas)](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 ADC_FFT_STATS (Detección Completa + Rendimiento)](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 ADC_FFTX_STATS (Análisis Complex + Fase)](#sec-3-5)<br>

### <a id="indice-4"></a> [4. Detalles Técnicos del Motor DSP](#sec-4)
<a id="indice-4-1"></a> [4.1 Procesamiento de Señal](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Hardware Abstraction](#sec-4-2)<br>

### <a id="indice-5"></a> [5. Análisis de Funciones en fft.c](#sec-5)
<a id="indice-5-1"></a> [5.1 Funciones Principales](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Funciones Auxiliares (Asociadas a Test Complejo)](#sec-5-2)<br>

### <a id="indice-6"></a> [6. Historial de Parámetros (N)](#sec-6)

### <a id="indice-7"></a> [7. Archivos del Sistema](#sec-7)

</div>

---

<a id="sec-1"></a>
## **[1. Índice de Comandos](#indice-1)**

1. [`FFT`](#sec-3-1) (Espectro de magnitud raw)
2. [`ADC_FFT`](#sec-3-2) (Tiempo + Frecuencia síncronos)
3. [`FFT_STATS`](#sec-3-3) (Espectro + Tiempos de ejecución)
4. [`ADC_FFT_STATS`](#sec-3-4) (Diagnóstico completo temporal/espectral)
5. [`ADC_FFTX_STATS`](#sec-3-5) (Magnitud + Fase experimental)

---

<a id="sec-2"></a>
## **[2. Comparativa de Formatos](#indice-2)**

| Comando          | Detalles del Protocolo                                                                                                                                                                                                                                                             |
| :--------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `FFT`            | **Descripción**: Magnitud raw de los 4 canales simultáneos.<br>**Formato**: `[FFT]mag1,mag2...\|mag1,mag2...\|mag1,mag2...\|mag1,mag2...`<br>**Fuente**: [`fft.c`](../../Sensor13/Commands/Src/fft.c)                                                                              |
| `ADC_FFT`        | **Descripción**: Captura síncrona de tiempo (ADC) y espectro (FFT) para los 4 canales.<br>**Formato**: `[ADC_FFT,size=N,fs=Hz,ADC1..4,FFT1..4,END]`<br>**Fuente**: [`read_adc_fft_command.c`](../../Sensor13/Commands/Src/read_adc_fft_command.c)                                  |
| `FFT_STATS`      | **Descripción**: Análisis espectral con métricas de rendimiento (tiempos en µs).<br>**Formato**: `[FFT_STATS,size=N,fs=Hz,FFT1..4,t_stats_ch1..4,END]`<br>**Fuente**: [`fft_stats_command.c`](../../Sensor13/Commands/Src/fft_stats_command.c)                                     |
| `ADC_FFT_STATS`  | **Descripción**: Diagnóstico completo (ADC + FFT + Métricas de tiempo).<br>**Formato**: `[ADC_FFT_STATS,size=N,fs=Hz,ADC1..4,FFT1..4,t_stats_ch1..4,END]`<br>**Fuente**: [`read_adc_fft_stats_command.c`](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)                |
| `ADC_FFTX_STATS` | **Descripción**: Versión avanzada compleja con información de fase (-180 a 180°).<br>**Formato**: `[ADC_FFTX_STATS,size=N,fs=Hz,ADC1..4,FFTX1..4,PHASE1..4,t_stats,END]`<br>**Fuente**: [`read_adc_fft_stats_command.c`](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c) |

**`Pendiente de Refactorización`**
El comando `FFT` (en `fft.c`) utiliza un formato heredado que no incluye metadatos (`size`, `fs`) ni etiquetas de cierre (`END`), desentonando con el resto del ecosistema. Se recomienda actualizarlo para unificar el protocolo.

---

<a id="sec-3"></a>
## **[3. Listado Detallado de Comandos](#indice-3)**

<a id="sec-3-1"></a>
### **[3.1 FFT (Procesamiento Básico)](#indice-3-1)**

Es el comando estándar para obtener el espectro de magnitudes.

- **Sintaxis**: `FFT`
- **Lógica Interna**:
  1. Espera a que el DMA llene los buffers de los 4 canales.
  2. Convierte muestras `uint16_t` a `float32_t` y centra la señal (resta 1.65V).
  3. Ejecuta `arm_rfft_fast_f32` (Real FFT) para cada canal.
  4. Calcula la magnitud compleja (`arm_cmplx_mag_f32`) y normaliza dividiendo por el tamaño del buffer.
- **Formato de Respuesta**:
  `[FFT]mag1,mag2...|mag1,mag2...|mag1,mag2...|mag1,mag2...`
  *Los canales se separan por el carácter `|`.*

---

<a id="sec-3-2"></a>
### **[3.2 ADC_FFT (Tiempo + Frecuencia)](#indice-3-2)**

Envía tanto la señal en el dominio del tiempo (ADC) como en el de la frecuencia (FFT). Es el comando principal usado por la pestaña **"4. ADC/FFT"**.

- **Sintaxis**: `ADC_FFT`
- **Formato de Respuesta**:
  `[ADC_FFT,size=1024,fs=96000,ADC1,<datos...>,ADC2,<datos...>,ADC3,<datos...>,ADC4,<datos...>,FFT1,<mags...>,FFT2,<...>,FFT3,<...>,FFT4,<...>,END]`
- **Campos**:
  - `size`: Tamaño del buffer de tiempo (N).
  - `fs`: Frecuencia de muestreo actual.
  - `ADCx`: Muestras temporales (0-4095).
  - `FFTx`: Magnitudes espectrales normalizadas (bins 0 a N/2-1).

---

<a id="sec-3-3"></a>
### **[3.3 FFT_STATS (Espectro con Métricas)](#indice-3-3)**

Similar al comando `FFT` pero añade metadatos de rendimiento del procesador.

- **Sintaxis**: `FFT_STATS`
- **Datos adicionales**: Para cada canal se reportan los siguientes campos:
  - `t_fft_chX`: Tiempo de ejecución del algoritmo FFT (µs).
  - `t_norm_chX`: Tiempo de cálculo de magnitud y normalización (µs).
  - `t_tx_chX`: Tiempo de transmisión por el bus USB (µs).
  - `t_total_chX`: Tiempo de procesamiento total del canal (µs).
- **Formato de Respuesta**:
  `[FFT_STATS,size=N,fs=F,t_fft_ch1=...,FFT1,<...>,FFT2,<...>,END]`

---

<a id="sec-3-4"></a>
### **[3.4 ADC_FFT_STATS (Detección Completa + Rendimiento)](#indice-3-4)**

Combina `ADC_FFT` con las métricas de tiempo. Es el comando de diagnóstico más completo.

- **Sintaxis**: `ADC_FFT_STATS`
- **Propósito**: Validar si el procesamiento DSP cabe dentro del tiempo real de muestreo.
- **Formato de Respuesta**:
  `[ADC_FFT_STATS,size=N,fs=F,ADC1,...,ADC4,...,FFT1,...,t_fft_ch1=...,END]`

---

<a id="sec-3-5"></a>
### **[3.5 ADC_FFTX_STATS (Análisis Complex + Fase)](#indice-3-5)**

Versión experimental que utiliza la **CFFT (Complex FFT)** y proporciona información de fase, esencial para algoritmos de localización.

- **Sintaxis**: `ADC_FFTX_STATS`
- **Diferencias Clave**:
  1. Utiliza `arm_cfft_f32`.
  2. Calcula y envía el espectro de **PHASE** (en grados) para cada canal.
- **Campos Específicos**:
  - `FFTXn`: Magnitud del canal n.
  - `PHASEn`: Fase en grados (-180 a 180°) de cada bin.

---

<a id="sec-4"></a>
## **[4. Detalles Técnicos del Motor DSP](#indice-4)**

<a id="sec-4-1"></a>
### **[4.1 Procesamiento de Señal](#indice-4-1)**

- **Centrado (DC Removal)**: Antes de la FFT, se resta el valor medio teórico (2048 para 12 bits) o se calcula el promedio real para evitar el "leakage" del bin 0 (componente continua).
- **Normalización**: Las magnitudes se dividen por el tamaño de la FFT ($N$) para que la magnitud de un tono senoidal en el espectro coincida con su amplitud en el tiempo.
- **Rango de Frecuencia**: El espectro devuelto cubre desde $0$ Hz hasta la frecuencia de Nyquist ($f_s / 2$).

<a id="sec-4-2"></a>
### **[4.2 Hardware Abstraction](#indice-4-2)**

- El sistema detecta automáticamente la frecuencia de muestreo configurada vía el comando [`SetSamplingFrequency`](./04_Comando_Frecuencia_Muestreo.md) para escalar los ejes en la visualización.
- Se utiliza el contador de ciclos **DWT** del núcleo Cortex-M4 para obtener precisiones de microsegundos en las métricas `STATS`.

---

<a id="sec-5"></a>
## **[5. Análisis de Funciones en fft.c](#indice-5)**

El archivo `fft.c` actúa como el motor central de procesamiento espectral. Contiene diversas variaciones de algoritmos FFT para diferentes propósitos de prueba y optimización.

<a id="sec-5-1"></a>
### **[5.1 Funciones Principales](#indice-5-1)**

1.  **`FFT_Process(uint16_t Debug)`**:
    *   Implementa el procesamiento estándar utilizado por el comando `FFT`.
    *   Utiliza la **Real FFT** (`arm_rfft_fast_f32`) para mayor eficiencia.
    *   Envía las magnitudes de los 4 canales separadas por el carácter `|`.
2.  **`FFT_Process3(void)`**:
    *   Variante del proceso FFT que utiliza un formato de salida CSV más simple.
    *   Utiliza el separador `|` entre cada bin de frecuencia, resultando en tramas muy extensas.
3.  **`FFT_Process5(uint16_t Debug)`**:
    *   Implementación basada en **Complex FFT** (`arm_cfft_f32`).
    *   Requiere la preparación de un buffer con componentes reales e imaginarias (seteadas a 0).
    *   Es la base para el desarrollo de algoritmos que requieren información de fase.
4.  **`TEST_FFT_COMPLEX(void)`**:
    *   Función de test unitario para validar el motor de FFT compleja.
    *   Genera un tono senoidal de 500 Hz sintéticamente y verifica que el pico aparezca en el espectro.

<a id="sec-5-2"></a>
### **[5.2 Funciones Auxiliares (Asociadas a Test Complejo)](#indice-5-2)**

*   **`get_cfft_instance(void)`**: Retorna la instancia de configuración de la librería CMSIS-DSP correspondiente al tamaño de FFT seleccionado (16 a 4096 puntos).
*   **`fft_complex_run(...)`**: Wrapper para ejecutar la CFFT transformando primero la entrada real en un buffer complejo.
*   **`fft_complex_mag(...)`**: Calcula la magnitud a partir del buffer de salida complejo.

---

<a id="sec-6"></a>
## **[6. Historial de Parámetros (N)](#indice-6)**

| Fecha          | Tamaño (N) | Resolución (Bin freq @ 96kHz) | Notas                                                 |
| :------------- | :--------- | :---------------------------- | :---------------------------------------------------- |
| **07/04/2026** | **1024**   | 93.75 Hz                      | Configuración actual para mejorar la resolución TDOA. |
| Previo         | 512        | 187.5 Hz                      | Tamaño anterior, compatible con memoria más reducida. |
| Inicial        | 256        | 375.0 Hz                      | Pruebas iniciales de latencia mínima.                 |

---

<a id="sec-7"></a>
## **[7. Archivos del Sistema](#indice-7)**

- [`fft.c`](../../Sensor13/Commands/Src/fft.c): Funciones núcleo y comando `FFT`.
- [`read_adc_fft_command.c`](../../Sensor13/Commands/Src/read_adc_fft_command.c): Lógica de `ADC_FFT`.
- [`fft_stats_command.c`](../../Sensor13/Commands/Src/fft_stats_command.c): Lógica de `FFT_STATS`.
- [`read_adc_fft_stats_command.c`](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c): Lógica de `ADC_FFT_STATS` y `ADC_FFTX_STATS`.


---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología