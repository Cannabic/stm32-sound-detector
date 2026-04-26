<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [15 - Localización Sonora (DOA/TDOA)](./00_sound_detector.md)

Este documento detalla la implementación de los algoritmos de localización de fuentes sonoras basados en la diferencia de tiempo de llegada (**TDOA**) y la dirección de llegada (**DOA**).

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Introducción al TDOA](#sec-1)

### <a id="indice-2"></a> [2. Proceso de Estimación](#sec-2)
<a id="indice-2-1"></a> [2.1 Correlación Cruzada (Cálculo de Lags)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Geometría del Array](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Análisis del Comando READ_DOA_2D](#sec-3)
<a id="indice-3-1"></a> [3.1 Funcionamiento y Lógica de Disparo](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Formato de la Trama de Datos](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Importancia en el Sistema](#sec-3-3)<br>

### <a id="indice-4"></a> [4. Archivos Fuente](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Introducción al TDOA](#indice-1)**

La localización sonora en este sistema se basa en un array de 4 micrófonos. Al medir el pequeño retardo temporal (Lag) con el que una misma señal llega a diferentes micrófonos, es posible triangular la posición o dirección de la fuente de sonido.

---

<a id="sec-2"></a>
## **[2. Proceso de Estimación](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Correlación Cruzada (Cálculo de Lags)](#indice-2-1)**
Para encontrar el retardo entre dos canales, se realiza una correlación cruzada en el dominio del tiempo o mediante la FFT (GCC-PHAT). El pico de la función de correlación indica el "Lag" o desfase en muestras.

<a id="sec-2-2"></a>
### **[2.2 Geometría del Array](#indice-2-2)**
El sistema utiliza la disposición física de los 4 micrófonos para convertir los Lags (en muestras) en distancias (basándose en la velocidad del sonido) y, finalmente, en ángulos de elevación y azimut.

---

<a id="sec-3"></a>
## **[3. Análisis del Comando `READ_DOA_2D`](#indice-3)**

El comando `READ_DOA_2D` es una de las piezas más críticas para la localización sonora, ya que implementa un sistema de **captura disparada por eventos (Triggered Capture)**.

<a id="sec-3-1"></a>
### **[3.1 Funcionamiento y Lógica de Disparo](#indice-3-1)**

A diferencia de los comandos de lectura directa (como `ReadADC`), `READ_DOA_2D` no envía datos inmediatamente, sino que entra en un bucle de vigilancia:

1.  **Vigilancia de Energía**: El microcontrolador monitoriza continuamente el nivel de señal en los 4 canales. Calcula la energía como la suma de los valores absolutos de las muestras (restando el offset de 2048).
2.  **Umbral de Disparo**: Existe un umbral predefinido (`DOA_ENERGY_TH = 150000UL`). Si la suma de energía de una ráfaga supera este valor, se considera que ha ocurrido un "evento sonoro".
3.  **Timeout**: Para evitar bloqueos permanentes si hay silencio total, el comando tiene un tiempo de espera de **2 segundos**. Si no detecta sonido en ese tiempo, envía un mensaje de `[DOA_2D,status=TIMEOUT]`.

<a id="sec-3-2"></a>
### **[3.2 Formato de la Trama de Datos](#indice-3-2)**

Una vez detectado el evento, el sistema envía una trama unificada compatible con el ecosistema de comandos del proyecto:
`[DOA_2D,status=EVENT,size=N,fs=Fs,energy=E,ADC1,...,ADC2,...,ADC3,...,ADC4,...,END]`

*   **Identificador y Estado**: El campo `status=EVENT` permite distinguir una captura exitosa de un `TIMEOUT`.
*   **Metadatos**: Incluye el tamaño del buffer (`size`), la frecuencia de muestreo (`fs`) y la energía total detectada (`energy`).
*   **Datos Raw (ADCx)**: Los datos de los 4 canales se envían en bloques etiquetados (`ADC1,`, `ADC2,`, etc.) separados por comas, facilitando el parseo síncrono en Python.

<a id="sec-3-3"></a>
### **[3.3 Importancia en el Sistema](#indice-3-3)**
Esta implementación permite al sistema ignorar el ruido de fondo y centrarse únicamente en transitorios (como un aplauso o un golpe), garantizando que los datos analizados contienen la señal de interés para una localización precisa.

---

<a id="sec-4"></a>
## **[4. Archivos Fuente](#indice-4)**
- [`read_adc_xcorr_command.c`](../../Sensor13/Commands/Src/read_adc_xcorr_command.c): Implementación de la correlación cruzada para estimación de Lags.
- [`read_doa_2d_command.c`](../../Sensor13/Commands/Src/read_doa_2d_command.c): Lógica de disparo y captura `DOA_2D`.
- [`sound_detection_command.c`](../../Sensor13/Commands/Src/sound_detection_command.c): Algoritmos de detección y alarmas por bandas de frecuencia.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Módulo:** Algoritmos de Localización (DOA/TDOA)
*   **Estado:** Formateado según metodología
