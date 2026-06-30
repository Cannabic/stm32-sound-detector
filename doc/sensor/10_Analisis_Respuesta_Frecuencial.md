<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [10 - Análisis de Respuesta Frecuencial](./00_sound_detector.md)

Esta herramienta permite caracterizar filtros analógicos o sistemas integrados midiendo la ganancia (en dB) frente a la frecuencia. Utiliza un barrido automático sincronizado entre el DAC (generación) y el ADC (medición RMS).

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Componentes del Análisis](#sec-1)

### <a id="indice-2"></a> [2. Configuración de la Medición](#sec-2)
<a id="indice-2-1"></a> [2.1 Parámetros de Hardware](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Definición del Barrido (Sweep)](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Motor de Barrido (FSM)](#sec-3)

### <a id="indice-4"></a> [4. Políticas de Estabilidad](#sec-4)

### <a id="indice-5"></a> [5. Análisis Automático](#sec-5)

### <a id="indice-6"></a> [6. Comandos Utilizados](#sec-6)

### <a id="indice-7"></a> [7. Ejemplo de Medida de Respuesta Frecuencial](#sec-7)

### <a id="indice-8"></a> [8. Documentación Técnica Detallada (Referencia)](#sec-8)

</div>

---

<a id="sec-1"></a>
## **[1. Componentes del Análisis](#indice-1)**

El proceso se basa en un lazo cerrado:
1. **Generación**: El DAC inyecta un tono puro (senoidal).
2. **Medición**: El ADC captura la señal y el firmware calcula su valor RMS.
3. **Iteración**: Se repite para una lista de frecuencias en escala logarítmica.

---

<a id="sec-2"></a>
## **[2. Configuración de la Medición](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Parámetros de Hardware](#indice-2-1)**

* **Canales**: Selección de entrada (ADC 1-4) y salida (DAC 1-2).
* **Amplitud**: Definida en cuentas (1-4095).
* **Normalización**: 
  * **Relativa**: La ganancia se calcula respecto al primer punto válido de la medición.
  * **Absoluta**: Se calcula como $20 \cdot \log_{10}(V_{out\_rms} / V_{in\_rms})$.

<a id="sec-2-2"></a>
### **[2.2 Definición del Barrido (Sweep)](#indice-2-2)**

* **Frecuencia de Inicio y Fin**: Rango de exploración (ej: 10 Hz a 50 kHz).
* **Número de Puntos**: Densidad del barrido (escala logarítmica).

---

<a id="sec-3"></a>
## **[3. Motor de Barrido (FSM)](#indice-3)**

La pestaña utiliza una **Máquina de Estados Finitos (FSM)** para garantizar la estabilidad de las lecturas:

| Estado        | Acción                       | Razón                                                                  |
| :------------ | :--------------------------- | :--------------------------------------------------------------------- |
| `SET_FS`      | Envía `SetSamplingFrequency` | Ajusta el ADC para cumplir Nyquist y optimizar la ventana RMS.         |
| `SET_SIGNAL`  | Envía `SetSignal`            | Configura el DAC con la frecuencia actual.                             |
| `WAIT_SETTLE` | Pausa temporal               | Espera a que la respuesta transitoria del filtro se estabilice.        |
| `REQUEST_RMS` | Envía `READ_RMS`             | Solicita la medición de amplitud al microcontrolador.                  |
| `WAIT_RMS`    | Procesa respuesta            | Calcula la ganancia, actualiza el gráfico y avanza al siguiente punto. |

---

<a id="sec-4"></a>
## **[4. Políticas de Estabilidad](#indice-4)**

Para obtener curvas precisas, se aplican las siguientes reglas dinámicas:

1. **Selección de Fs**: 
   * Se ajusta la frecuencia de muestreo para asegurar que la ventana de captura del RMS (512 muestras) contenga al menos **10 ciclos** de la señal (para bajas frecuencias) y cumpla con un margen de Nyquist de **2.4x** (para altas frecuencias).
2. **Tiempo de Asentamiento**:
   * Se calcula un tiempo muerto dinámico basado en la duración de la ventana RMS: $t_{settle} \ge 2.0 \cdot (N_{adc} / F_s)$, con un mínimo de 100 ms.

---

<a id="sec-5"></a>
## **[5. Análisis Automático](#indice-5)**

Una vez completado el barrido, la herramienta puede extraer parámetros característicos del filtro:
* **Frecuencia de Corte (-3 dB)**: Identifica los puntos donde la ganancia cae 3 dB respecto al pico.
* **Tipo de Filtro**: Clasifica automáticamente como Paso-Bajo, Paso-Alto o Paso-Banda según la pendiente.
* **Ancho de Banda (BW)**: Calculado entre las frecuencias de corte.

---

<a id="sec-6"></a>
## **[6. Comandos Utilizados](#indice-6)**

* [`SetSamplingFrequency`](./04_Comando_Frecuencia_Muestreo.md): Ajuste de Fs por cada punto.
* [`SetSignal`](./03_Comandos_Generacion_Senal.md): Configuración de tono DAC.
* [`READ_RMS`](./05_Comandos_Adquisicion_ADC.md): Captura de amplitud en cuentas.

---

<a id="sec-7"></a>
## **[7. Ejemplo de Medida de Respuesta Frecuencial](#indice-7)**

![Ejemplo de Respuesta Frecuencial](../../PySensor2/pictures/frequency_response_01.svg)

---

<a id="sec-8"></a>
## **[8. Documentación Técnica Detallada (Referencia)](#indice-8)**

Esta pestaña de Transfer Function / Frequency Response está diseñada para caracterizar la respuesta en frecuencia de los filtros analógicos situados antes de las entradas del ADC de la placa STM32G4, utilizando únicamente los recursos ya disponibles en el sistema: el DAC interno para la generación de la señal de prueba y el propio ADC para la medida, a través del comando de cálculo RMS implementado en firmware.

El principio de funcionamiento general es el siguiente. Para cada frecuencia del barrido, el sistema genera una señal senoidal mediante el DAC con una amplitud muy pequeña superpuesta a un nivel de continua de aproximadamente Vref/2. Esta señal se inyecta directamente en la entrada del filtro bajo prueba. La salida del filtro se digitaliza con el ADC y, a partir de un bloque finito de muestras, el firmware calcula el valor RMS de la componente alterna de la señal, eliminando previamente el valor medio. El valor RMS devuelto por el comando READ_RMS está expresado en cuentas del ADC, no en voltios, y representa la energía efectiva de la señal dentro de la ventana de adquisición.

Es importante remarcar que la medida RMS no es una medida continua ni síncrona con el DAC, sino que se calcula sobre una ventana temporal finita de longitud fija, definida por el número de muestras del buffer del ADC y por la frecuencia de muestreo activa en ese momento. Esto tiene implicaciones directas sobre la estabilidad y la validez de la medida, especialmente a bajas frecuencias, donde una ventana demasiado corta puede contener solo una fracción de periodo de la señal, provocando errores importantes en la estimación del RMS.

Por este motivo, uno de los elementos clave del algoritmo es la política de selección dinámica de la frecuencia de muestreo del ADC. En lugar de utilizar una frecuencia de muestreo fija para todo el barrido, el código calcula una frecuencia de muestreo adecuada para cada punto del barrido, cumpliendo simultáneamente dos criterios básicos. El primero es el criterio de Nyquist con margen, que garantiza que la frecuencia de muestreo sea suficientemente mayor que la frecuencia de la señal generada para evitar aliasing y efectos indeseados debidos a los filtros analógicos. El segundo criterio es asegurar que dentro de la ventana RMS haya un número mínimo de ciclos completos de la señal, de modo que el cálculo estadístico del RMS sea estable y poco dependiente de la fase inicial.

El algoritmo elige, siempre que es posible, la frecuencia de muestreo más baja que cumple el criterio de Nyquist con margen, ya que una frecuencia de muestreo más baja implica una ventana temporal RMS más larga para un número fijo de muestras, y por tanto más ciclos de señal dentro de la ventana. Este enfoque mejora notablemente la estabilidad de la medida a bajas frecuencias, que fue uno de los problemas detectados en las primeras versiones del sistema.

Una vez configurada la frecuencia de muestreo mediante el comando SetSamplingFrequency, el sistema introduce un pequeño retardo de guarda para asegurar que el temporizador, el ADC y el DMA están funcionando de forma estable con la nueva configuración. A continuación se envía el comando SetSignal al DAC para generar la señal senoidal de prueba con la frecuencia actual del barrido. Tras este comando, se aplica un tiempo de asentamiento adicional antes de solicitar el valor RMS, con el objetivo de permitir que el filtro analógico, el DAC y el propio ADC alcancen un régimen estacionario. Este tiempo de asentamiento se calcula en función de la duración de la ventana RMS y se fuerza a ser siempre mayor que un mínimo fijo, de modo que se eviten lecturas demasiado tempranas que darían lugar a valores erráticos.

Una vez transcurrido el tiempo de asentamiento, el código envía el comando READ_RMS indicando explícitamente qué canal del ADC debe ser medido. El firmware devuelve entonces una trama que contiene el valor RMS calculado para cada canal solicitado. El código de Python espera de forma explícita al marcador de fin de trama antes de intentar interpretar los datos, evitando así problemas debidos a fragmentación de mensajes por USB o a lecturas parciales.

El valor RMS recibido se procesa de una de dos formas posibles. Por defecto, el sistema trabaja en modo relativo, normalizando todos los valores RMS al primer punto válido del barrido. En este modo, la ganancia en dB se calcula como el cociente entre el RMS actual y el RMS de referencia, expresado en decibelios. Este enfoque resulta mucho más robusto que el cálculo absoluto de Vout/Vin, ya que elimina de la ecuación las incertidumbres asociadas al DAC, al nivel exacto de Vref, a la respuesta en frecuencia del buffer de salida del DAC y a pequeñas variaciones de ganancia en el propio camino de generación de la señal. En la práctica, este modo relativo es el que produce resultados que mejor coinciden con las simulaciones del filtro y con la forma esperada de su respuesta en frecuencia.

Existe también un modo absoluto, opcional, en el que el valor RMS del ADC se convierte a voltios utilizando Vref e la resolución del ADC, y se compara con una estimación del valor RMS de la señal generada por el DAC. Este modo se incluye principalmente con fines de depuración y verificación, pero no se considera el modo de operación recomendado para caracterización precisa del filtro, ya que depende fuertemente de suposiciones idealizadas sobre el comportamiento del DAC y de la cadena analógica de salida.

A medida que avanza el barrido de frecuencias, los pares frecuencia–ganancia se van almacenando y se representan gráficamente en tiempo real. El eje de frecuencias se muestra en escala logarítmica, lo que permite visualizar de forma clara tanto el comportamiento a bajas frecuencias como la caída de ganancia en la zona de altas frecuencias. La gráfica se actualiza incrementalmente, de modo que el usuario puede observar la forma de la respuesta incluso antes de que el barrido haya finalizado por completo.

En determinadas frecuencias, especialmente cerca del límite superior del barrido o en zonas donde la ganancia del filtro es muy baja, puede ocurrir que el valor RMS sea extremadamente pequeño o que el sistema no devuelva un valor válido dentro del tiempo de espera configurado. En estos casos, el código marca el punto como no válido y continúa con el siguiente punto del barrido sin interrumpir el proceso completo. Este comportamiento es intencionado y permite obtener una curva global coherente incluso en presencia de puntos aislados problemáticos.

Finalmente, la pestaña incluye la posibilidad de guardar la gráfica resultante en formato SVG. Este formato vectorial conserva toda la información gráfica sin pérdida de calidad y es especialmente adecuado para su inclusión en documentación técnica, informes o comparaciones directas con resultados de simulación. El archivo SVG generado refleja exactamente el estado actual de la gráfica, incluyendo escalas, textos informativos y puntos medidos.

En conjunto, esta pestaña no pretende ser una herramienta de metrología absoluta ni sustituir a un analizador de redes dedicado. Su objetivo es proporcionar una caracterización robusta, repetible y coherente de la respuesta en frecuencia de los filtros analógicos del sistema, utilizando únicamente los recursos internos del microcontrolador y un algoritmo cuidadosamente diseñado para respetar las limitaciones reales del ADC, del DAC y del procesamiento digital asociado. En ese contexto, los resultados obtenidos, especialmente en modo relativo, son plenamente consistentes tanto con la simulación como con el comportamiento esperado del circuito analógico.

Existen una serie de limitaciones conocidas y consideraciones prácticas que conviene tener en cuenta al utilizar esta pestaña para la caracterización de filtros analógicos, ya que el sistema combina generación, adquisición y procesado digital en un entorno que no es ideal ni completamente desacoplado como lo sería un banco de medida dedicado.

Una de las limitaciones fundamentales viene dada por el propio DAC interno del microcontrolador. El DAC no está pensado como una fuente de señal de alta pureza espectral ni de alta amplitud de salida. En este diseño se utiliza deliberadamente una amplitud muy pequeña, del orden de unos pocos LSBs, superpuesta a un nivel de continua cercano a Vref/2. Esta elección se hace para evitar saturación en la cadena analógica del filtro, que tiene una ganancia elevada del orden de 60 dB, y para mantener la señal dentro del rango lineal del ADC. Como consecuencia, el valor absoluto de la tensión generada por el DAC no es crítico, y de hecho no se conoce con precisión milivoltio a milivoltio. Esto refuerza la idea de que el modo de medida relativa es el más adecuado para este sistema.

Otra limitación importante es el ancho de banda efectivo del buffer de salida del DAC y de la red analógica que lo rodea. Aunque desde el punto de vista digital el DAC puede actualizarse a frecuencias muy elevadas, la forma de onda analógica que aparece en el pin está filtrada por la impedancia de salida, el buffer interno y las capacidades parásitas del circuito. Esto implica que, a frecuencias altas, la amplitud real de la señal generada puede decrecer antes incluso de llegar al filtro bajo prueba. En una medida absoluta, este efecto se confundiría con la respuesta del filtro, mientras que en una medida relativa, al normalizar respecto a un punto de referencia, su impacto queda en gran medida absorbido, siempre que la forma del espectro del DAC sea razonablemente plana en la banda de interés.

En el lado de la adquisición, el ADC tampoco es un sistema ideal. La frecuencia de muestreo máxima utilizable depende no solo de los límites teóricos del periférico, sino también del número de canales activos, del tiempo de muestreo configurado, del uso de DMA y de la carga general del sistema. Por este motivo, el código impone límites explícitos a la frecuencia de muestreo y no asume que cualquier valor solicitado vaya a ser aceptado por el firmware. El mensaje de consola que indica "out-of-range" para determinadas frecuencias de muestreo es una señal clara de que el sistema ha alcanzado un límite práctico, y el algoritmo está diseñado para continuar funcionando de forma coherente incluso cuando el muestreo se queda fijado en el valor máximo permitido.

El cálculo del valor RMS en firmware es otro punto que merece atención. El algoritmo elimina el valor medio antes de calcular el RMS, lo que permite obtener una medida de la componente alterna incluso cuando la señal está desplazada en continua. Este enfoque es correcto para señales senoidales centradas en Vref/2, pero implica que el valor RMS calculado está directamente relacionado con la varianza de la señal dentro de la ventana de adquisición. Si la ventana no contiene un número suficiente de periodos completos, el valor RMS dependerá de la fase relativa entre la señal y el inicio de la ventana, prooduciendo fluctuaciones apreciables entre medidas consecutivas. De ahí la importancia crítica de asegurar un número mínimo de ciclos dentro de la ventana RMS, especialmente a bajas frecuencias.

En la práctica, se ha observado que aumentar el tiempo mínimo de asentamiento antes de solicitar el RMS mejora notablemente la repetibilidad de las medidas. Esto no solo da tiempo a que el filtro alcance el régimen estacionario, sino que también permite que el ADC y el DMA rellenen completamente el buffer con datos representativos de la señal actual, en lugar de contener restos de configuraciones anteriores. El hecho de que en ocasiones sea necesario reiniciar la aplicación para repetir el test apunta a que todavía existen condiciones de carrera o estados residuales en la interacción entre PC y firmware, algo habitual en sistemas de adquisición por USB cuando se fuerzan cambios rápidos de configuración.

Desde el punto de vista del barrido en frecuencia, la utilización de una distribución logarítmica de puntos es clave para obtener una representación útil de la respuesta del filtro. A bajas frecuencias, donde la pendiente suele ser suave, se necesitan pocos puntos para describir el comportamiento. En cambio, cerca de la frecuencia de corte o del pico de ganancia, la respuesta cambia rápidamente y la densidad logarítmica proporciona una mayor resolución visual sin necesidad de incrementar excesivamente el número total de puntos del barrido. Este enfoque imita el funcionamiento de un analizador de respuesta en frecuencia clásico y facilita la comparación directa con simulaciones realizadas en SPICE u otras herramientas.

La representación gráfica en tiempo real no tiene impacto en el resultado de la medida, pero sí ayuda a detectar problemas de configuración de forma temprana. Por ejemplo, una curva que crece o decrece de forma claramente no física suele indicar un problema de muestreo, de saturación o de sincronización, mientras que una curva suave con la forma esperada es una buena señal de que tanto el firmware como el algoritmo de control están funcionando correctamente.

En resumen, esta pestaña debe entenderse como una herramienta de caracterización integrada, diseñada para trabajar dentro de las limitaciones reales del hardware y del entorno de adquisición. No pretende ofrecer valores absolutos de ganancia con precisión metrológica, sino proporcionar una visión clara, estable y repetible de la forma de la respuesta en frecuencia del sistema analógico. Usada de este modo, y especialmente en combinación con la normalización relativa, permite validar diseños, comparar variantes de filtros y correlacionar de forma muy cercana los resultados experimentales con las simulaciones teóricas.

Para obtener resultados consistentes y comparables con esta pestaña es importante seguir un procedimiento de uso relativamente disciplinado, incluso aunque el sistema esté pensado para ser robusto frente a configuraciones no ideales. Antes de iniciar cualquier barrido en frecuencia conviene asegurarse de que el firmware cargado en el microcontrolador corresponde exactamente a la versión esperada, especialmente en lo relativo al tamaño del buffer ADC, al cálculo del RMS y a los límites de frecuencia de muestreo admitidos. Cambios aparentemente menores en estos parámetros pueden alterar de forma significativa el comportamiento del algoritmo de medida y hacer que los resultados no sean directamente comparables entre sesiones.

El primer paso habitual consiste en seleccionar correctamente el canal de DAC y el canal de ADC. Es fundamental que estos canales correspondan físicamente a la entrada y salida reales del filtro bajo prueba y que no exista ningún acoplamiento no deseado entre ellos. En sistemas con varios canales activos, errores en esta selección pueden dar lugar a curvas aparentemente válidas pero completamente irrelevantes desde el punto de vista eléctrico. Por este motivo, la interfaz separa explícitamente el canal de DAC del canal de ADC y no asume ninguna correspondencia implícita entre ambos.

A continuación se define la amplitud de la señal generada por el DAC. En la mayoría de los casos se recomienda utilizar valores muy bajos, como los pocos LSBs que se usan por defecto, ya que el objetivo no es maximizar la relación señal-ruido sino mantener el sistema dentro de la región lineal del filtro y del ADC. Dado que la ganancia del filtro es elevada, incluso amplitudes muy pequeñas en la entrada producen señales suficientemente grandes a la salida como para obtener un RMS estable. Incrementar la amplitud del DAC rara vez mejora la calidad de la medida y, en cambio, aumenta el riesgo de saturación o de distorsión.

Una vez definidos los parámetros básicos, se configura el barrido en frecuencia especificando la frecuencia inicial, la frecuencia final y el número de puntos. En este punto es importante tener presente que la frecuencia final real puede verse limitada automáticamente por la política de muestreo, ya que el sistema impone márgenes de Nyquist y límites máximos de frecuencia de muestreo. Este comportamiento es deliberado y evita que se realicen medidas físicamente inconsistentes. Si la frecuencia final solicitada supera lo que el sistema puede representar con garantías, se ajusta de forma automática sin interrumpir el flujo de trabajo.

Durante la ejecución del barrido, el algoritmo ajusta dinámicamente la frecuencia de muestreo para cada punto, priorizando siempre la estabilidad del cálculo RMS frente a la velocidad de adquisición. Esto significa que a bajas frecuencias el sistema trabaja con frecuencias de muestreo relativamente bajas para asegurar que la ventana RMS contenga suficientes ciclos completos, mientras que a altas frecuencias incrementa el muestreo para cumplir con el criterio de Nyquist. Este comportamiento adaptativo es una de las claves para poder cubrir un rango tan amplio, desde unos pocos hercios hasta decenas de kilohercios, con un único algoritmo.

Tras cada cambio de configuración, el sistema introduce un tiempo de asentamiento antes de solicitar el valor RMS. Este tiempo no debe interpretarse únicamente como un retardo arbitrario, sino como una parte esencial del proceso de medida. Permite que el filtro alcance el régimen estacionario, que el DAC estabilice su salida y que el ADC llene completamente su buffer con muestras coherentes. Reducir excesivamente este tiempo puede acelerar el barrido, pero casi siempre a costa de introducir dispersión o errores sistemáticos en los resultados.

Una vez recibido el valor RMS, este se procesa inmediatamente y se incorpora a la curva de respuesta. En el modo de normalización relativa, el primer punto válido se utiliza como referencia y se asigna a 0 dB. Todos los puntos siguientes se expresan en relación a este valor. Este enfoque es especialmente recomendable cuando se trabaja con señales de muy baja amplitud o cuando no se conoce con precisión la ganancia absoluta de la cadena DAC–filtro–ADC. En el modo absoluto, el cálculo se basa en una estimación de la tensión RMS de entrada a partir del valor de amplitud programado en el DAC, lo que puede ser útil para comprobaciones puntuales, pero debe interpretarse con cautela.

Durante la medida, la gráfica se actualiza progresivamente. Esto no solo proporciona feedback visual inmediato, sino que también permite detectar anomalías en tiempo real, como puntos aislados con valores aberrantes o interrupciones en el barrido debidas a timeouts. En caso de observar un comportamiento claramente anómalo, suele ser preferible detener el barrido, revisar la configuración y reiniciar la medida en lugar de confiar en una curva incompleta o incoherente.

Finalmente, una vez completado el barrido, la gráfica puede guardarse en formato SVG mediante el botón correspondiente. El archivo SVG conserva toda la información visual de la gráfica y permite ajustes posteriores de estilo o anotaciones sin pérdida de calidad.

En conjunto, este procedimiento convierte la pestaña de función de transferencia en una herramienta muy eficaz para la validación rápida de filtros analógicos integrados en sistemas embebidos. Aunque no sustituye a instrumentación de laboratorio dedicada en términos de precisión absoluta, ofrece una relación excepcional entre flexibilidad, rapidez y coherencia, especialmente en fases de desarrollo, depuración y comparación de diseños, donde la forma de la respuesta en frecuencia es más relevante que su valor exacto en voltios o decibelios absolutos.

---
*Nota: Esta funcionalidad es crítica para validar el diseño de los filtros de entrada de los micrófonos antes de realizar procesamientos de FFT o DoA.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
