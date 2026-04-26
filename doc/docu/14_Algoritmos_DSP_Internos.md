<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [14 - Procesamiento Digital de Señal (DSP)](./00_sound_detector.md)

Este documento describe la implementación de los algoritmos de cálculo y procesamiento matemático aplicados sobre las señales capturadas.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Cálculos en el Dominio del Tiempo](#sec-1)
<a id="indice-1-1"></a> [1.1 Valor RMS (Root Mean Square)](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Cálculos en el Dominio de la Frecuencia (FFT)](#sec-2)
<a id="indice-2-1"></a> [2.1 Configuración FFT](#sec-2-1)<br>

### <a id="indice-3"></a> [3. Localización y Correlación (DOA/X-Corr)](#sec-3)
<a id="indice-3-1"></a> [3.1 Correlación Cruzada (Cross-Correlation)](#sec-3-1)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Cálculos en el Dominio del Tiempo](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 Valor RMS (Root Mean Square)](#indice-1-1)**

Utilizamos el cálculo de RMS para estimar la potencia o nivel sonoro de cada canal.

*   **Implementación**: Funcion `Calculate_RMS_AC`.
*   **Lógica**: 
    1. Se calcula la media del buffer (componente DC).
    2. Se resta la media a cada muestra (eliminando el offset).
    3. Se calcula la raíz cuadrada de la media de los cuadrados (Root Mean Square).
*   **Archivos**: `read_adc_command.c`.

---

<a id="sec-2"></a>
## **[2. Cálculos en el Dominio de la Frecuencia (FFT)](#indice-2)**

Para la transformación al dominio de la frecuencia, el firmware utiliza la librería **CMSIS-DSP** de ARM, optimizada para núcleos Cortex-M4 con unidad de punto flotante (FPU).

<a id="sec-2-1"></a>
### **[2.1 Configuración FFT](#indice-2-1)**

*   **Puntos**: 512 (`FFT_SIZE`).
*   **Tipo**: `arm_rfft_fast_f32` (FFT para datos reales, más rápida que la compleja).
*   **Ventaneado**: Actualmente se utiliza una ventana rectangular (directa), aunque se prevé la implementación de ventanas Hanning para reducir el leakage espectral.

---

<a id="sec-3"></a>
## **[3. Localización y Correlación (DOA/X-Corr)](#indice-3)**

La localización sonora se basa en el **TDOA (Time Difference of Arrival)**.

<a id="sec-3-1"></a>
### **[3.1 Correlación Cruzada (Cross-Correlation)](#indice-3-1)**

Buscamos el máximo de la función de correlación entre pares de micrófonos para encontrar el retardo (lag) en muestras.

*   **Pares Calculados**: (1,2), (1,3), (1,4), (2,3), (2,4), (3,4).
*   **Salida**: El comando `ReadADC_XCORR` envía los datos raw seguidos de los 6 retardos calculados por la MCU.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
*   **⚠️ REVISIÓN PENDIENTE:** El contenido de esta hoja puede ser redundante con otras hojas existentes (06 - FFT, 08 - Correlación Cruzada, 15 - Localización Sonora). Revisar si debe mantenerse como hoja independiente, fusionarse o eliminarse.
