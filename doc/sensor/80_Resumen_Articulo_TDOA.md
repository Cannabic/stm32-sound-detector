<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [80 - Resumen Artículo TDOA](./00_sound_detector.md)

Este documento es un resumen ejecutivo de la traducción del artículo original *Estimación de la diferencia de tiempo de llegada de la fuente de voz en entornos ruidosos y reverberantes* (Tsvi G. Dvorkind, Sharon Gannot, 2005) que sirve de referencia teórica fundamental para los algoritmos TDOA implementados en el proyecto.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Limitaciones de los Métodos Clásicos](#sec-1)

### <a id="indice-2"></a> [2. Principios de la Nueva Metodología](#sec-2)

### <a id="indice-3"></a> [3. Algoritmos Propuestos (Dominio Frecuencial)](#sec-3)

### <a id="indice-4"></a> [4. Conclusiones Relevantes para el Proyecto](#sec-4)

### <a id="indice-5"></a> [5. Secuencia de Operaciones para su Implementación](#sec-5)

</div>

---

<a id="sec-1"></a>
## **[1. Limitaciones de los Métodos Clásicos](#indice-1)**

El artículo identifica que el método tradicional para el cálculo del TDOA, **Correlación Cruzada Generalizada (GCC)**, asume un modelo de propagación sin reverberación y un ruido de fondo no correlacionado. En escenarios reales de salas cerradas y ruido direccional continuo (ventiladores, motores), GCC a menudo falla y se desvía detectando la fuente de ruido en lugar del hablante. Además, los métodos modernos de **subespacio** resuelven la reverberación pero tienen un costo computacional muy alto y dependen de detectores de actividad de voz (VAD) que suelen ser poco fiables.

---

<a id="sec-2"></a>
## **[2. Principios de la Nueva Metodología](#indice-2)**

Para superar estos problemas, la teoría propuesta se apoya en tres características estadísticas fundamentales de las señales acústicas, evaluadas a través del cociente de la Función de Transferencia Acústica (ATF):

1.  **Cuasi-estacionariedad de la voz:** El espectro de la voz humana varía rápidamente con el tiempo a nivel de bloques o tramas.
2.  **Estacionariedad del ruido:** El ruido de fondo tiende a mantener una densidad espectral de potencia constante.
3.  **Incorrelación cruzada:** La señal de interés (voz) y la interferencia (ruido direccional) son estadísticamente independientes.

---

<a id="sec-3"></a>
## **[3. Algoritmos Propuestos (Dominio Frecuencial)](#indice-3)**

Basados en los principios anteriores, los autores formulan varios algoritmos. En el ámbito de este proyecto, destacamos dos enfoques de interés:

*   **Métodos por lotes (Batch - LD/GS1):** Explotan un criterio de decorrelación explícito. Son excepcionalmente robustos bajo relaciones señal-ruido (SNR) muy bajas en entornos estáticos, mitigando la reverberación al aislar el cociente de las ATF. Además, resuelven matemáticamente el clásico problema de la ambigüedad de permutación en el dominio frecuencial.
*   **Métodos recursivos (RLS - RS1/RLD/RGS1):** Adaptan la estimación del TDOA trama a trama mediante Mínimos Cuadrados Recursivos con un "factor de olvido". Este enfoque es vital para escenarios de seguimiento continuo ("tracking") donde el hablante está en movimiento, garantizando agilidad de respuesta sin perder la capacidad de filtrado de ruido.

---

<a id="sec-4"></a>
## **[4. Conclusiones Relevantes para el Proyecto](#indice-4)**

Las lecciones de este estudio aplicables a nuestra arquitectura actual y futura incluyen:

*   **Costo Computacional Viable:** Los métodos de decorrelación en frecuencia requieren muchas menos multiplicaciones que los métodos de subespacio y prescinden del VAD, haciéndolos aptos para implementaciones en microcontroladores orientados al DSP (como el STM32G473).
*   **Gestión del Ruido Direccional:** El trabajo justifica por qué un algoritmo TDOA robusto debe prestar especial atención a la naturaleza estacionaria del ruido de fondo (e.g., ruido eléctrico o acústico del propio montaje) para descartarlo sistemáticamente al enfocar los transitorios vocales.
*   **Ventanas Cortas:** Los experimentos empíricos del documento corroboran que el uso de ventanas de análisis temporal de soporte corto mejora la robustez a la reverberación porque logran captar mayoritariamente la porción de campo directo del sonido. Esto refuerza nuestras decisiones paramétricas sobre el tamaño y escalado de los buffers de ADC durante las ráfagas de adquisición de alta frecuencia.

---

<a id="sec-5"></a>
## **[5. Secuencia de Operaciones para su Implementación](#indice-5)**

De acuerdo con las formulaciones matemáticas del artículo, la implementación práctica de estos algoritmos (ya sea en el firmware de un microcontrolador o procesado en `PySensor`) requiere seguir un flujo estructurado de operaciones de Procesamiento de Señales Digitales (DSP), típicamente evaluado trama a trama (*frame-by-frame*):

1. **Adquisición Multicanal Sincronizada:** Capturar las señales de audio simultáneas de todos los micrófonos disponibles. Los datos crudos se agrupan temporalmente en bloques o tramas cortas de longitud $P$ muestras.
2. **Transformada al Dominio de la Frecuencia (FFT):** Aplicar una función de ventaneado (como Hann o Hamming) a cada trama temporal para mitigar discontinuidades, y calcular la Transformada Rápida de Fourier (FFT) para obtener los espectros instantáneos en cada canal.
3. **Cálculo de Densidades Espectrales de Potencia (PSD):** Para cada nueva trama procesada, y en cada componente de frecuencia ("bin") $\omega$:
   *   Computar la **Auto-PSD** del canal que sirve como micrófono de referencia.
   *   Computar la **PSD Cruzada** entre el micrófono de referencia y los canales secundarios.
   *   (Opcional, según la variante del algoritmo) Computar también las matrices de auto-PSD y cruzadas del resto de los canales.
4. **Estimación de Estadísticas del Ruido (Sin VAD):** Mediante las fórmulas algebraicas, actualizar las variables que modelan el espectro del ruido interferente. Dado que los algoritmos de este documento no requieren un Detector de Actividad de Voz (VAD), las estadísticas del ruido y del hablante se aíslan conjuntamente resolviendo el sistema.
5. **Estimación del Cociente de Transferencia Acústica (ATF):**
   *   Resolver el sistema de ecuaciones para el cociente de las funciones de transferencia $\hat{\mathcal{H}}_m(\omega)$.
   *   En los métodos iterativos/recursivos (como RGS1 o RS1), esto implica calcular la matriz de covarianza, el factor de olvido, y aplicar el algoritmo de Mínimos Cuadrados Recursivos (RLS) para adaptar los valores progresivamente en entornos dinámicos ("tracking").
6. **Extracción del Retardo (TDOA / Lag):**
   *   Llevar el cociente espectral extraído $\hat{\mathcal{H}}_m(\omega)$ de vuelta al dominio temporal mediante una Transformada Rápida de Fourier Inversa (IFFT).
   *   La señal devuelta es una respuesta al impulso "limpia" del sistema acústico.
   *   Buscar el pico de máxima amplitud de esta respuesta. El índice de ese pico (en muestras) nos dará el **"Lag"** (el retardo real de llegada del sonido principal) libre de reverberación y correlación de ruidos.
7. **Resolución Geométrica de DOA:** Por último, tomar estos *lags* extraídos de cada par de micrófonos y mapearlos espacialmente utilizando las distancias mecánicas del hardware para convertirlos en la dirección de llegada angular definitiva (Azimut y/o Elevación).

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 09/05/2026
*   **Origen:** Resumen de la transcripción traducida `doc/TDOA-Dvorkind/TDOA-es.md`.
*   **Estado:** Formateado según metodología.
