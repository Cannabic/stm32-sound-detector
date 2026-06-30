<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [90 - reSpeaker como referencia para mejorar DOA en STM32G473-SENSOR](./00_sound_detector.md)

Este documento resume por qué la documentación de reSpeaker es útil para el proyecto `STM32G473-SENSOR`: no como simple documentación externa, sino como referencia práctica para mejorar la localización sonora. El objetivo es identificar diferencias técnicas entre el sistema actual y las soluciones reSpeaker, extraer hipótesis de mejora y convertirlas en tareas concretas para trabajar de inmediato.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Objetivo](#sec-1)

### <a id="indice-2"></a> [2. Punto de partida del proyecto](#sec-2)

### <a id="indice-3"></a> [3. Qué parece resolver mejor reSpeaker](#sec-3)

### <a id="indice-4"></a> [4. Diferencias técnicas relevantes](#sec-4)
<a id="indice-4-1"></a> [4.1 Hardware y geometría del array](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Captura y sincronización de canales](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Preprocesado de audio](#sec-4-3)<br>
<a id="indice-4-4"></a> [4.4 Métricas de calidad y rechazo](#sec-4-4)<br>
<a id="indice-4-5"></a> [4.5 Firmware dedicado frente a firmware generalista](#sec-4-5)<br>

### <a id="indice-5"></a> [5. Mejoras candidatas para STM32G473-SENSOR](#sec-5)
<a id="indice-5-1"></a> [5.1 Prioridad P0: medir antes de cambiar](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Prioridad P1: robustecer el pipeline DOA actual](#sec-5-2)<br>
<a id="indice-5-3"></a> [5.3 Prioridad P2: aproximarse a capas tipo reSpeaker](#sec-5-3)<br>
<a id="indice-5-4"></a> [5.4 Prioridad P3: revisar hardware si el límite es físico](#sec-5-4)<br>

### <a id="indice-6"></a> [6. Plan inmediato de trabajo](#sec-6)

### <a id="indice-7"></a> [7. Criterios de éxito](#sec-7)

### <a id="indice-8"></a> [8. Referencias internas](#sec-8)

</div>

---

<a id="sec-1"></a>
## **[1. Objetivo](#indice-1)**

El objetivo no es sustituir directamente el proyecto `STM32G473-SENSOR` por reSpeaker, sino usar reSpeaker como referencia técnica para entender por qué su estimación de dirección parece más convincente. La hipótesis principal es que la diferencia no está solo en el algoritmo DOA final, sino en el conjunto de capas previas: captura, sincronización, geometría, preprocesado, métricas de calidad y rechazo de casos dudosos.

El documento debe servir como hoja de ruta para decidir qué mejorar primero en el firmware STM32 y en las herramientas Python del proyecto.

---

<a id="sec-2"></a>
## **[2. Punto de partida del proyecto](#indice-2)**

El proyecto ya dispone de varias líneas de trabajo:

- Algoritmos DOA/TDOA propios basados en correlación cruzada, lags, geometría del array y conversión a ángulo.
- Variantes Python documentadas en la hoja [28 - Algoritmo DOA (variante 1)](./28_Python_DOA_Tab.md).
- Variante de diagnóstico y validación con métricas de coherencia documentada en [29 - Algoritmo DOA (variante 2)](./29_Python_DOA2_Tab.md).
- Uso de correlación tipo GCC-PHAT / GCC-HAT, incluyendo la variante con librerías de STMicroelectronics.
- Documentación base de TDOA/DOA en [15 - Localización Sonora (DOA/TDOA)](./15_Localizacion_Sonora_DOA_TDOA.md).

Aunque el sistema tiene una base técnica sólida, el resultado práctico todavía no es suficientemente convincente. Esto sugiere que el problema puede estar menos en una fórmula concreta y más en la calidad global de la cadena de medida.

---

<a id="sec-3"></a>
## **[3. Qué parece resolver mejor reSpeaker](#indice-3)**

En reSpeaker, la DOA se apoya en una plataforma de audio completa. Según las hojas locales generadas en `respeaker/`, los productos relevantes incorporan procesadores XMOS/XVF y un conjunto de algoritmos de front-end:

- AEC (*Acoustic Echo Cancellation*).
- AGC (*Automatic Gain Control*).
- VAD (*Voice Activity Detection*).
- Supresión de ruido.
- Desreverberación.
- Beamforming.
- Estimación DoA.
- Modos USB/I2S con firmware específico.

Esto significa que la salida DOA de reSpeaker probablemente no se calcula sobre señales crudas equivalentes a las nuestras, sino sobre señales ya acondicionadas, sincronizadas y evaluadas por un firmware dedicado. Esa diferencia es crítica.

---

<a id="sec-4"></a>
## **[4. Diferencias técnicas relevantes](#indice-4)**

<a id="sec-4-1"></a>
### **[4.1 Hardware y geometría del array](#indice-4-1)**

reSpeaker utiliza geometrías de array diseñadas específicamente para voz: matrices circulares o lineales, separación conocida entre micrófonos y configuración adaptada al firmware. En nuestro proyecto, la geometría del array y la caja son parte central de la estimación, pero cualquier tolerancia mecánica, orientación real de los micrófonos, desfase de canal o error en la distancia efectiva se traslada directamente a error angular.

Mejora derivada: documentar y calibrar la geometría real del array usado en `STM32G473-SENSOR`, no solo la geometría ideal.

<a id="sec-4-2"></a>
### **[4.2 Captura y sincronización de canales](#indice-4-2)**

La DOA depende de medir diferencias temporales muy pequeñas. Con separaciones del orden de 10 cm y frecuencias de muestreo de 48 kHz a 100 kHz, un solo sample puede representar varios grados. Si los canales no se capturan de forma verdaderamente simultánea, o si existe un retardo fijo entre canales, el algoritmo puede ser matemáticamente correcto y aun así entregar ángulos incorrectos.

Mejora derivada: medir retardo fijo entre canales con una señal común y compensarlo antes del cálculo DOA.

<a id="sec-4-3"></a>
### **[4.3 Preprocesado de audio](#indice-4-3)**

reSpeaker no se limita a correlacionar señales crudas. Antes de estimar dirección, incorpora capas de acondicionamiento de audio. En nuestro proyecto ya existen mejoras como eliminación de continua, RMS, ventanas físicas, refinamiento sub-muestra y métricas de cierre, pero todavía falta una capa sistemática de preprocesado orientada a voz.

Mejoras derivadas:

- Filtrado pasa-banda enfocado a voz o a la señal de prueba.
- Normalización por canal.
- Detección de actividad de voz o evento sonoro más selectiva.
- Rechazo de tramas con baja energía útil o exceso de ruido.
- Evaluación comparativa entre correlación clásica, GCC-PHAT/GCC-HAT y correlación sobre señal filtrada.

<a id="sec-4-4"></a>
### **[4.4 Métricas de calidad y rechazo](#indice-4-4)**

Un sistema DOA robusto no debe entregar siempre un ángulo. Debe poder decir "no hay estimación fiable". En reSpeaker esto probablemente está integrado en el firmware mediante VAD, supresión de ruido y lógica interna de estado. En nuestro proyecto ya se ha avanzado con métricas como RMS, `maxlag`, `min_std`, picos planos y closure metrics, pero conviene convertirlas en una política explícita de aceptación/rechazo.

Mejora derivada: cada estimación DOA debe ir acompañada de una confianza y de un motivo de rechazo si no se acepta.

<a id="sec-4-5"></a>
### **[4.5 Firmware dedicado frente a firmware generalista](#indice-4-5)**

reSpeaker usa procesadores de audio dedicados y firmware especializado. El STM32G473 puede ejecutar DSP útil, pero comparte recursos con adquisición, protocolo, timers, USB/serial y otras funciones. Por eso es importante decidir qué se calcula en firmware y qué se deja al host Python.

Mejora derivada: separar claramente tres modos:

- Captura cruda para análisis offline.
- Diagnóstico de correlación/lag en firmware.
- Estimación DOA final en Python o firmware, pero siempre comparable contra la misma captura.

---

<a id="sec-5"></a>
## **[5. Mejoras candidatas para STM32G473-SENSOR](#indice-5)**

<a id="sec-5-1"></a>
### **[5.1 Prioridad P0: medir antes de cambiar](#indice-5-1)**

Antes de seguir modificando algoritmos, conviene congelar un protocolo de medida:

1. Definir posiciones angulares conocidas: por ejemplo 0°, 30°, 45°, 60°, 90°, 135°, 180°.
2. Repetir cada posición varias veces.
3. Guardar las cuatro señales crudas por evento.
4. Guardar metadatos: `fs`, distancia entre micrófonos, distancia fuente-array, tipo de fuente, amplitud, entorno, firmware usado.
5. Ejecutar sobre la misma captura todos los algoritmos: correlación clásica, GCC-PHAT/GCC-HAT, variante ST, DOA1, DOA2.

Salida esperada: un pequeño dataset local que permita comparar algoritmos sin cambiar simultáneamente hardware, firmware y escena.

<a id="sec-5-2"></a>
### **[5.2 Prioridad P1: robustecer el pipeline DOA actual](#indice-5-2)**

Mejoras inmediatas sobre lo que ya existe:

- Compensar offset DC por canal.
- Normalizar amplitud por canal antes de correlacionar.
- Aplicar ventana temporal y/o pasa-banda antes de GCC.
- Limitar `maxlag` al rango físico real, no a un margen demasiado amplio salvo en modo diagnóstico.
- Añadir refinamiento sub-muestra en todos los caminos de estimación.
- Calcular PSR (*Peak-to-Sidelobe Ratio*) o métrica equivalente del pico de correlación.
- Rechazar picos en borde de ventana.
- Rechazar estimaciones físicamente imposibles: $|s| > 1$.
- Mantener closure metrics para validar consistencia entre pares.

Salida esperada: una estimación que falle menos por ruido y que indique cuándo no debe creerse.

<a id="sec-5-3"></a>
### **[5.3 Prioridad P2: aproximarse a capas tipo reSpeaker](#indice-5-3)**

No podemos copiar directamente el firmware XMOS, pero sí aproximar algunas capas:

- VAD simple basado en energía, RMS AC y estabilidad espectral.
- Supresión básica de ruido mediante estimación de ruido de fondo.
- Selección de ventana alrededor del evento sonoro, evitando colas y reverberaciones.
- Beamforming simple por retardo y suma para validar si el ángulo estimado aumenta energía coherente.
- Comparación entre señal cruda y señal preprocesada para ver si mejora la estabilidad angular.

Salida esperada: pasar de "correlacionar todo lo capturado" a "correlacionar solo la parte útil de la señal".

<a id="sec-5-4"></a>
### **[5.4 Prioridad P3: revisar hardware si el límite es físico](#indice-5-4)**

Si tras P0-P2 el resultado sigue sin ser convincente, puede que el límite esté en hardware:

- Separación insuficiente entre micrófonos para la frecuencia de muestreo usada.
- Desfase analógico entre canales.
- Diferencias de ganancia o respuesta en frecuencia.
- Ruido de alimentación o acoplo entre canales.
- Filtro analógico que altera fase de forma distinta en cada canal.
- Microfonía o montaje mecánico no suficientemente repetible.

Salida esperada: decidir si merece la pena rediseñar array, separación, front-end analógico o cambiar a micrófonos digitales sincronizados.

---

<a id="sec-6"></a>
## **[6. Plan inmediato de trabajo](#indice-6)**

Primer bloque de trabajo recomendado:

1. Crear una pestaña o script de captura de dataset DOA: guardar cuatro canales crudos y metadatos.
2. Añadir análisis offline en Python para comparar correlación clásica, GCC-PHAT/GCC-HAT y variante ST sobre la misma captura.
3. Añadir métricas por estimación: RMS, lag, pico, PSR, `maxlag`, `s`, closure error y motivo de rechazo.
4. Medir retardo fijo entre canales con señal común y generar una tabla de compensación.
5. Probar filtrado pasa-banda antes de correlación.
6. Probar selección automática de ventana útil del evento.
7. Documentar resultados en una hoja nueva con capturas buenas, malas y ambiguas.

Este plan evita seguir cambiando algoritmos a ciegas. Primero convierte el problema en medible.

---

<a id="sec-7"></a>
## **[7. Criterios de éxito](#indice-7)**

El sistema empezará a ser convincente cuando cumpla varios criterios:

- Para una fuente fija, el ángulo estimado tiene baja dispersión entre capturas repetidas.
- Para posiciones conocidas, el error medio se mantiene dentro de un margen definido.
- El sistema rechaza tramas malas en lugar de entregar ángulos aleatorios.
- Distintos algoritmos producen resultados compatibles sobre la misma captura cuando la señal es buena.
- Las métricas de calidad predicen cuándo una estimación será mala.
- La compensación de canal mejora resultados de forma medible.

Un objetivo inicial razonable no es igualar a reSpeaker, sino construir un pipeline que explique por qué acierta o falla.

---

<a id="sec-8"></a>
## **[8. Referencias internas](#indice-8)**

Documentación del proyecto:

- [15 - Localización Sonora (DOA/TDOA)](./15_Localizacion_Sonora_DOA_TDOA.md)
- [28 - Algoritmo DOA (variante 1)](./28_Python_DOA_Tab.md)
- [29 - Algoritmo DOA (variante 2)](./29_Python_DOA2_Tab.md)
- [26 - Python Acc/Mag Tab](./26_Python_Acc_Mag_Tab.md)

Documentación reSpeaker importada:

- [01 - reSpeaker overview](../../respeaker/01-respeaker-overview.md)
- [02 - reSpeaker Flex](../../respeaker/02-respeaker-flex.md)
- [03 - reSpeaker XVF3800](../../respeaker/03-respeaker-xvf3800.md)
- [04 - reSpeaker Lite](../../respeaker/04-respeaker-lite.md)
- [05 - reSpeaker 2-Mics Pi HAT](../../respeaker/05-respeaker-2-mics-pi-hat.md)
- [06 - reSpeaker XVF3000](../../respeaker/06-respeaker-xvf3000.md)
