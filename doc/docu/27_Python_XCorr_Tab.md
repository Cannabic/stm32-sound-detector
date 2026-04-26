<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [27 - Pestaña: Correlación Cruzada (X-Corr)](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Introducción y Referencias](#sec-1)
### <a id="indice-2"></a> [2. Análisis y Visualización](#sec-2)
<a id="indice-2-1"></a> [2.1 Comparativa de Señales (Dominio del Tiempo)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Función de Correlación](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Validación PC vs MCU](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Implementación en el Firmware](#sec-3)
### <a id="indice-4"></a> [4. Métricas de Rendimiento](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Introducción y Referencias](#indice-1)**

La pestaña **Cross-Correlation** permite analizar la relación temporal entre las señales capturadas por los distintos pares de micrófonos. Esta técnica es la base para la estimación del retardo de llegada (TDOA), que posteriormente se utiliza en los algoritmos de localización acústica (DOA).

**Archivos de Referencia**:
*   **Interfaz Python**: [`tab_signal_xcorr.py`](../../PySensor2/tabs/tab_signal_xcorr.py)
*   **Comandos Firmware (C)**: [`read_adc_xcorr_command.c`](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)

<a id="sec-2"></a>
## **[2. Análisis y Visualización](#indice-2)**

Esta pestaña presenta una comparativa detallada entre el procesado realizado en el PC (Python/NumPy) y el procesado realizado en tiempo real por el microcontrolador.

<a id="sec-2-1"></a>
### **[2.1 Comparativa de Señales (Dominio del Tiempo)](#indice-2-1)**
*   Muestra gráficas superpuestas de los pares de canales (ej: CH1 vs CH2).
*   Permite observar visualmente el desfase o retardo entre las ondas que llegan a cada micrófono.

<a id="sec-2-2"></a>
### **[2.2 Función de Correlación](#indice-2-2)**
*   Calcula la correlación cruzada para 6 combinaciones de pares de micrófonos: (1,2), (1,3), (1,4), (2,3), (2,4) y (3,4).
*   **Lags**: El eje X representa el desplazamiento (lag) en muestras. El pico de la gráfica indica el retardo donde las señales son más similares.

<a id="sec-2-3"></a>
### **[2.3 Validación PC vs MCU](#indice-2-3)**
Una característica clave de esta pestaña es que muestra simultáneamente:
*   **Py**: El lag calculado por Python usando `numpy.correlate`.
*   **MCU**: El lag calculado internamente por el STM32 usando una implementación optimizada en C.
*   Esto permite validar que los algoritmos del firmware son correctos antes de usarlos en la localización final.

<a id="sec-3"></a>
## **[3. Implementación en el Firmware](#indice-3)**

El cálculo de la correlación en el microcontrolador (`read_adc_xcorr_command.c`) sigue estos pasos:
1.  **Centrado de Señal**: Se calcula la media de las muestras y se resta para eliminar componentes de DC.
2.  **Búsqueda de Máximo**: Se realiza un barrido en un rango de ±64 muestras (`maxLag`) calculando el producto escalar.
3.  **Optimización**: Se utilizan tipos de datos de 64 bits (`int64_t`) para los acumuladores para evitar desbordamientos durante el cálculo de la correlación.

<a id="sec-4"></a>
## **[4. Métricas de Rendimiento](#indice-4)**

Al igual que en la pestaña de FFT, se incluyen métricas de tiempo de ejecución (`t_xcorrXX`) para medir cuántos microsegundos tarda el microcontrolador en calcular cada par de correlación, asegurando que el proceso es lo suficientemente rápido para aplicaciones en tiempo real.

---
*Nota: Un resultado de correlación con un pico claro y nítido indica una buena recepción de señal; picos planos o múltiples suelen indicar presencia de eco o ruido excesivo.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
