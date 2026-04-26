<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [11 - Revisión y corrección del filtro analógico en la aplicación DOA](./00_sound_detector.md)

Durante el desarrollo del sistema de detección de dirección de llegada (DOA) basado en cuatro micrófonos analógicos, se identificaron comportamientos no satisfactorios en los resultados del algoritmo de estimación de dirección. Esta hoja detalla el proceso de auditoría y rediseño del front-end analógico.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Contexto General](#sec-1)

### <a id="indice-2"></a> [2. Problemas detectados en el filtro original](#sec-2)
<a id="indice-2-1"></a> [2.1 Ancho de banda insuficiente para la aplicación DOA](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Incumplimiento del producto ganancia–ancho de banda (GBW)](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Análisis del sistema y neudefinición de objetivos](#sec-3)

### <a id="indice-4"></a> [4. Solución aplicada](#sec-4)
<a id="indice-4-1"></a> [4.1 Redefinición de la respuesta en frecuencia](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Margen en el polo superior](#sec-4-2)<br>

### <a id="indice-5"></a> [5. Justificación de la solución para la aplicación DOA](#sec-5)

### <a id="indice-6"></a> [6. Adaptación a las restricciones del circuito existente](#sec-6)

### <a id="indice-7"></a> [7. Resultados de los tests (Validación Experimental)](#sec-7)

</div>

---

<a id="sec-1"></a>
## **[1. Contexto General](#indice-1)**

Durante el desarrollo del sistema de detección de dirección de llegada (DOA) basado en cuatro micrófonos analógicos, se identificaron comportamientos no satisfactorios en los resultados del algoritmo de estimación de dirección.
Dado que el procesamiento digital y la metodología DOA ya estaban en una fase avanzada, se decidió revisar el front-end analógico, en particular el filtro/preamplificador asociado a cada micrófono.

El objetivo de esta revisión fue verificar si la respuesta en frecuencia y la ganancia del circuito analógico eran coherentes con los requisitos reales de una aplicación DOA basada en TDOA (Time Difference of Arrival).

---

<a id="sec-2"></a>
## **[2. Problemas detectados en el filtro original](#indice-2)**

El análisis del filtro originalmente implementado reveló dos problemas principales:

<a id="sec-2-1"></a>
### **[2.1 Ancho de banda insuficiente para la aplicación DOA](#indice-2-1)**

El filtro original presentaba una respuesta en frecuencia tipo pasa-banda estrecha, con una banda útil centrada en torno a unos pocos cientos de hercios y un corte superior del orden de 1–2 kHz.

Si bien este tipo de banda puede ser válida para aplicaciones de audio muy específicas (por ejemplo, voz filtrada), no es adecuada para un sistema DOA por correlación, donde:

* La resolución temporal depende directamente del ancho de banda efectivo.
* Una banda estrecha produce picos de correlación anchos y ambiguos.
* Se degrada la precisión angular, especialmente con separaciones entre micrófonos del orden de 10 cm.

<a id="sec-2-2"></a>
### **[2.2 Incumplimiento del producto ganancia–ancho de banda (GBW)](#indice-2-2)**

Además del problema de banda, se detectó que el filtro original pretendía obtener ganancias analógicas elevadas (≈50–60 dB) utilizando un amplificador operacional MAX4466, cuyo GBW es de aproximadamente 600 kHz.

Esto implica una limitación fundamental:

$$BW \approx \frac{GBW}{G}$$

Por tanto:

* A 60 dB (G≈1000) → BW ≈ 600 Hz
* A 50 dB (G≈316) → BW ≈ 2 kHz

En la práctica, el circuito no podía alcanzar físicamente el ancho de banda deseado aunque los valores RC así lo indicaran; el polo real superior estaba dominado por el propio operacional.

---

<a id="sec-3"></a>
## **[3. Análisis del sistema y neudefinición de objetivos](#indice-3)**

Tras analizar el sistema completo (geometría del array, micrófonos, Fs del ADC y algoritmo DOA), se extrajeron las siguientes conclusiones:

* El sistema utiliza 4 micrófonos en cruz separados ~10 cm.
* El muestreo se realiza a Fs = 48 kHz.
* El algoritmo DOA se basa en la estimación de retardos temporales (TDOA) por correlación.

En este contexto:
* La banda útil es el factor crítico para la precisión DOA.
* No es prioritaria una ganancia analógica extrema, siempre que el ADC tenga SNR suficiente.
* Es preferible priorizar ancho de banda frente a ganancia dentro de las limitaciones del circuito existente.

---

<a id="sec-4"></a>
## **[4. Solución aplicada](#indice-4)**

Dado que el hardware ya estaba fabricado y no era viable añadir nuevas etapas amplificadoras, la solución se adaptó a las posibilidades reales del circuito existente.

<a id="sec-4-1"></a>
### **[4.1 Redefinición de la respuesta en frecuencia](#indice-4-1)**

Se rediseñaron los valores de los componentes RC que definen el filtro pasa-banda para lograr:
* Una banda útil para audio lo más ancha posible.
* Una ganancia compatible con el GBW del MAX4466.
* Evitar saturaciones y distorsión en condiciones de SPL moderado.

Los valores finales elegidos son (por canal):
* **R1** = 8.2 kΩ
* **C1** = 1 µF → Polo inferior ≈ 20–25 Hz
* **R2** = 274 kΩ
* **C2** = 22 pF → Polo RC superior ideal ≈ 25–30 kHz

La ganancia en banda media es de aproximadamente:
$$G \approx 1 + \frac{R_2}{R_1} \approx 34 (\approx 30–31 \text{ dB})$$

<a id="sec-4-2"></a>
### **[4.2 Margen en el polo superior](#indice-4-2)**

Tal como se recomendó durante el análisis, el polo RC superior del filtro se situó por encima de la banda objetivo, de modo que:
* El límite real de ancho de banda lo dicte el producto ganancia-ancho de banda del amplificador.
* Se eviten atenuaciones adicionales por el propio filtro RC.
* Se garantice una respuesta lo más plana posible dentro de la banda útil.

Las medidas experimentales muestran un ancho de banda efectivo de unos 20 Hz – 17/18 kHz, coherente con el GBW del MAX4466 y la ganancia seleccionada.

---

<a id="sec-5"></a>
## **[5. Justificación de la solución para la aplicación DOA](#indice-5)**

La solución elegida es adecuada para DOA porque:
* Aumenta significativamente el ancho de banda útil, mejorando la resolución temporal del algoritmo TDOA.
* Reduce la ambigüedad y el ensanchamiento de los picos de correlación.
* Mantiene la ganancia en un rango seguro, evitando el clipping en escenarios realistas.
* Aprovecha correctamente el muestreo a 48 kHz.
* Prioriza la coherencia entre canales y la estabilidad frente a la ganancia excesiva.

---

<a id="sec-6"></a>
## **[6. Adaptación a las restricciones del circuito existente](#indice-6)**

Es importante destacar que:
* La solución no introduce nuevas etapas ni cambios de topología.
* Se ha trabajado exclusivamente dentro de los límites impuestos por el diseño previo.
* El compromiso elegido maximiza el rendimiento DOA sin necesidad de rediseño de hardware.

El front-end analógico resultante se considera validado para continuar con el ajuste y evaluación del algoritmo DOA.

---

<a id="sec-7"></a>
## **[7. Resultados de los tests (Validación Experimental)](#indice-7)**

A continuación se presentan los resultados de las pruebas realizadas tras implementar los cambios en los filtros de cada uno de los 4 canales del sistema. Estas gráficas confirman la respuesta en frecuencia obtenida y la coherencia entre canales para la aplicación DOA.

### Canal 1 - Test 01
![Respuesta en frecuencia Canal 1](./pictures/frequency_response_ch1_test01.svg)

### Canal 2 - Test 01
![Respuesta en frecuencia Canal 2](./pictures/frequency_response_ch2_test01.svg)

### Canal 3 - Test 01
![Respuesta en frecuencia Canal 3](./pictures/frequency_response_ch3_test01.svg)

### Canal 4 - Test 01
![Respuesta en frecuencia Canal 4](./pictures/frequency_response_ch4_test01.svg)

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Referencia Externa:** [Pestaña de Caracterización](./31_Python_Transfer_Function_Tab.md)
*   **Estado:** Validado por Ingeniería
