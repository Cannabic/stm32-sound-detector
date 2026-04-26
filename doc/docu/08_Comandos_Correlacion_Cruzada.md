<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [08 - Comandos de Correlación Cruzada](./00_sound_detector.md)

Este grupo de comandos implementa la **Correlación Cruzada (Cross-Correlation)** en el microcontrolador. Su objetivo es estimar el retardo temporal (Time Delay of Arrival - TDOA) entre los 4 micrófono, lo cual es el paso previo esencial para calcular la dirección de la fuente sonora (DOA).

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Comandos de Correlación](#sec-1)
<a id="indice-1-1"></a> [1.1 ReadADC_XCORR](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 ADC_XCORR_STATS](#sec-1-2)<br>

### <a id="indice-2"></a> [2. Detalles del Algoritmo](#sec-2)

### <a id="indice-3"></a> [3. Archivos Involucrados](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Comandos de Correlación](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 ReadADC_XCORR](#indice-1-1)**

Es el comando optimizado para recibir tanto los datos crudos como los retardos calculados por el hardware de forma rápida.

**Respuesta en dos bloques**:
1.  **Datos ADC**: `[READ_ADC]<datos_ch1>|<datos_ch2>|<datos_ch3>|<datos_ch4>\n`
2.  **Retardos (Lags)**: `[XCORR_MCU]<lag12>,<lag13>,<lag14>,<lag23>,<lag24>,<lag34>\n`

*   **Lags**: Representan el número de muestras de desfase entre cada par de micrófono.
*   **Pares calculados**: (1,2), (1,3), (1,4), (2,3), (2,4) y (3,4).

---

<a id="sec-1-2"></a>
### **[1.2 ADC_XCORR_STATS](#indice-1-2)**

Proporciona una visión detallada del rendimiento del algoritmo de correlación, incluyendo tiempos de ejecución en microsegundos.

**Formato de Respuesta**:
`[ADC_XCORR_STATS,size=N,fs=Hz,maxlag=64,ADC1,<...>,ADC2,<...>,XCORR12,<lag>,t_xcorr12=<us>,...END]`

*   **`maxlag`**: El rango máximo de búsqueda de desfase (típicamente 64 muestras).
*   **`t_xcorrXX`**: Tiempo exacto que ha tardado el procesador en calcular la correlación para ese par de canales.

---

<a id="sec-2"></a>
## **[2. Detalles del Algoritmo](#indice-2)**

1.  **Estimación de Retardo**: El firmware busca el pico de la función de correlación cruzada entre dos señales $x[n]$ y $y[n]$.
2.  **Optimización**:
    *   Se resta la media (DC offset) de cada buffer antes de correlar.
    *   Se utiliza aritmética de 64 bits para el acumulador para evitar desbordamientos durante la suma de productos.
3.  **Rango de Búsqueda**: Limitado por `maxLag`. Un valor de 64 muestras es suficiente para la distancia física entre los micrófono de la tarjeta a las frecuencias de muestreo habituales.

---

<a id="sec-3"></a>
## **[3. Archivos Involucrados](#indice-3)**

*   **Firmware**: [`read_adc_xcorr_command.c`](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)
*   **Dashboard**: Pestaña **"7. X-Corr"**, donde se visualizan los picos de correlación y los retardos calculados.

---
*Nota: La precisión de este comando depende directamente de la relación señal-ruido y de que el entorno no tenga excesiva reverberación.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología