<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [01 - Protocolo de Comunicación](./00_sound_detector.md)

Este documento define el "idioma" que hablan el Dashboard (Python) y el Firmware (STM32). El protocolo se basa en una arquitectura de comandos ASCII (Host -> Device) y respuestas estructuradas (Device -> Host).

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Capa Física y Configuración](#sec-1)

### <a id="indice-2"></a> [2. Sintaxis de Comandos (Host -> Device)](#sec-2)
<a id="indice-2-1"></a> [2.1 Configuración y Control](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Actuadores (LEDs)](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Generación de Señales (DAC)](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Adquisición de Datos ADC (Tiempo)](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Procesamiento DSP (Frecuencia)](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Localización Sonora (X-Corr / DOA)](#sec-2-6)<br>
<a id="indice-2-7"></a> [2.7 Sensores Inerciales (LSM303AGR)](#sec-2-7)<br>

### <a id="indice-3"></a> [3. Notas sobre Formatos de Respuesta](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Capa Física y Configuración](#indice-1)**

*   **Interfaz**: USB 2.0 Full Speed (Virtual COM Port).
*   **Velocidad**: 921600 bps (CDC nativo).
*   **Formato**: 8 bits, Sin paridad, 1 bit de parada.

---

<a id="sec-2"></a>
## **[2. Sintaxis de Comandos (Host -> Device)](#indice-2)**

Los comandos se envían en formato ASCII terminados en `\n` o `\r\n`.
**Formato general**: `COMANDO:ARG1,ARG2,ARG3...`

<a id="sec-2-1"></a>
### **[2.1 Configuración y Control](#indice-2-1)**

| Comando                | Parámetros | Descripción                                              | Respuesta Ejemplo                                         |
| :--------------------- | :--------- | :------------------------------------------------------- | :-------------------------------------------------------- |
| `term`                 | -          | Cambia al modo terminal interactivo.                     | `[MODE] switched to terminal`                             |
| `SetSamplingFrequency` | `FS_HZ`    | Ajusta la frecuencia de muestreo del ADC (100-50000 Hz). | `[SET_SAMPLING] requested:40000 Hz effective:40000.00 Hz` |

<a id="sec-2-2"></a>
### **[2.2 Actuadores (LEDs)](#indice-2-2)**

| Comando | Parámetros  | Descripción                                               | Respuesta Ejemplo |
| :------ | :---------- | :-------------------------------------------------------- | :---------------- |
| `led`   | `ID,ACTION` | Controla los LEDs (ID: 0, ACTION: 0:Off, 1:On, 2:Toggle). | `[LED] LED0 on`   |

<a id="sec-2-3"></a>
### **[2.3 Generación de Señales (DAC)](#indice-2-3)**

| Comando     | Parámetros                            | Descripción                                                         |
| :---------- | :------------------------------------ | :------------------------------------------------------------------ |
| `SetSignal` | `CH,TYPE,AMP,FREQ,PHASE,SAMPLES`      | Configura señal base (TYPE: 0:Noise, 1:Sine, 2:Square, 3:Triangle). |
| `AddSignal` | `CH,TYPE,AMP,FREQ_FACT,PHASE,SAMPLES` | Suma una señal al buffer actual. **`FREQ_FACT` en la linea de comando** (texto enviado por serie): entero = factor multiplicativo respecto a la frecuencia ya en el buffer × **1000** (ej. ×2 → `2000`). Ver [03 - Generación de señal](./03_Comandos_Generacion_Señal.md) §1.2. |
| `SetOffset` | `CH,SAMPLES`                          | Rellena el buffer con valor DC medio (2048).                        |

<a id="sec-2-4"></a>
### **[2.4 Adquisición de Datos ADC (Tiempo)](#indice-2-4)**

| Comando    | Parámetros        | Descripción                                 | Formato Respuesta                    |
| :--------- | :---------------- | :------------------------------------------ | :----------------------------------- |
| `ReadADC`  | -                 | Lectura raw 4 canales (intercalado simple). | `[READ_ADC]v1,v2...\|v1,v2...`       |
| `READ_RMS` | `CH1,CH2,CH3,CH4` | Calcula RMS AC (0 o 1 para activar canal).  | `[READ_RMS,rms1,rms2,rms3,rms4,END]` |

<a id="sec-2-5"></a>
### **[2.5 Procesamiento DSP (Frecuencia)](#indice-2-5)**

| Comando          | Parámetros | Descripción                                         | Formato Respuesta                                |
| :--------------- | :--------- | :-------------------------------------------------- | :----------------------------------------------- |
| `ADC_FFT`        | -          | Envía ADC (Tiempo) + FFT (Magnitud) para 4 canales. | `[ADC_FFT,size=N,fs=F,ADC1,...,FFT1,...,END]`    |
| `ADC_FFT_STATS`  | -          | `ADC_FFT` + tiempos de ejecución en µs.             | `[ADC_FFT_STATS,...,t_fft_ch1=Xus,...END]`       |
| `ADC_FFTX_STATS` | -          | `ADC_FFT` + fase + stats detallados.                | `[ADC_FFTX_STATS,ADC1,...,FFTX1,...,PHASE1,...]` |

<a id="sec-2-6"></a>
### **[2.6 Localización Sonora (X-Corr / DOA)](#indice-2-6)**

| Comando           | Parámetros | Descripción                                                                  |
| :---------------- | :--------- | :--------------------------------------------------------------------------- |
| `ReadADC_XCORR`   | -          | Envía ADC raw + lags calculados en MCU (pares 1-2, 1-3, 1-4, 2-3, 2-4, 3-4). |
| `ADC_XCORR_STATS` | -          | `ReadADC_XCORR` + tiempos de cálculo de correlación.                         |
| `SOUND_START`     | -          | Inicia procesamiento de detección de sonido en segundo plano.                |
| `SOUND_STOP`      | -          | Detiene el procesamiento DOA.                                                |

<a id="sec-2-7"></a>
### **[2.7 Sensores Inerciales (LSM303AGR)](#indice-2-7)**

| Comando                 | Parámetros                | Descripción                                     |
| :---------------------- | :------------------------ | :---------------------------------------------- |
| `ReadAcc` / `ReadAcc_g` | -                         | Lectura única de acelerómetro (raw o en g).     |
| `accel`                 | `N,F,D`                   | N lecturas, Formato (0:text, 1:JSON), Delay ms. |
| `SetAcc`                | `ODR,FS,MODE,HPF_E,HPF_C` | Configuración avanzada del acelerómetro.        |
| `ReadMag` / `ReadHead`  | -                         | Lectura de magnetómetro (XYZ o Rumbos/Degrees). |
| `magraw`                | `N,F,D`                   | N lecturas de magnetómetro, Formato, Delay ms.  |
| `SetMag`                | `ODR,MODE,LPF,OFF,TEMP`   | Configuración avanzada del magnetómetro.        |

---

<a id="sec-3"></a>
## **[3. Notas sobre Formatos de Respuesta](#indice-3)**

1.  **Estructura de Trama**: La mayoría de las respuestas complejas van encerradas entre corchetes `[...]` y terminan con un tag `END` o `\r\n` para facilitar el parseo en Python.
2.  **Separadores**: Se usa la coma `,` para valores del mismo tipo y el pipe `\|` para separar bloques (ej. entre canales ADC).
3.  **Depuración**: Los mensajes que no empiezan por `[` suelen considerarse logs o mensajes de confirmación (`OK`, `[INFO]`).

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología