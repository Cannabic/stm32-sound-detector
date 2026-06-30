<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [29 - Algoritmo DOA (variante 2)](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Algoritmo DOA (variante 2)](#sec-1)
<a id="indice-1-1"></a> [1.1 Diferencias respecto a DOA1 (Validación vs Estimación)](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 Geometría del array y parámetros físicos](#sec-1-2)<br>
<a id="indice-1-2-1"></a> <a class="level-3" href="#sec-1-2-1">1.2.1 Configuración física del array</a><br>
<a id="indice-1-2-2"></a> <a class="level-3" href="#sec-1-2-2">1.2.2 Frecuencia de muestreo (fs)</a><br>
<a id="indice-1-2-3"></a> <a class="level-3" href="#sec-1-2-3">1.2.3 Rango de búsqueda de lag (maxLag)</a><br>
<a id="indice-1-3"></a> [1.3 Lags TDOA y significado físico](#sec-1-3)<br>
<a id="indice-1-4"></a> [1.4 De lag a slowness (s) y ángulos](#sec-1-4)<br>
<a id="indice-1-5"></a> [1.5 Métrica de consistencia (closure error)](#sec-1-5)<br>
<a id="indice-1-6"></a> [1.6 Limitaciones y consideraciones](#sec-1-6)<br>

### <a id="indice-2"></a> [2. Implementación Firmware — ADC_XCORR_STATS (STM32)](#sec-2)
<a id="indice-2-1"></a> [2.1 Visión general del comando y flujo](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Adquisición ADC (DMA) y sincronización](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Estimación de lag por correlación cruzada](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Pares de canales calculados](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Medición de rendimiento (DWT)](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Formato de trama USB: ADC_XCORR_STATS](#sec-2-6)<br>
<a id="indice-2-7"></a> [2.7 Comando alternativo: READ_ADC_XCORR (modo depuración)](#sec-2-7)<br>
<a id="indice-2-8"></a> [2.8 Puntos a revisar / checklist](#sec-2-8)<br>

### <a id="indice-3"></a> [3. Implementación Python — tab_DOA2.py](#sec-3)
<a id="indice-3-1"></a> [3.1 Visión general de la pestaña y objetivo](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 UI y controles](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Modelo de adquisición (QTimer)](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 Recepción serie y detección de fin de frame](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Parser del frame y extracción de tokens](#sec-3-5)<br>
<a id="indice-3-6"></a> [3.6 Cálculo de slowness y ángulo](#sec-3-6)<br>
<a id="indice-3-7"></a> [3.7 Métrica de calidad: closure metrics](#sec-3-7)<br>
<a id="indice-3-8"></a> [3.8 Formato de línea en consola](#sec-3-8)<br>
<a id="indice-3-9"></a> [3.9 Logging a fichero](#sec-3-9)<br>
<a id="indice-3-10"></a> [3.10 Consideraciones y puntos a revisar](#sec-3-10)<br>

### <a id="indice-4"></a> [4. Documentación Antigua (Referencia)](#sec-4)

</div>

<br>

---

<a id="sec-1"></a>
## **[1. Algoritmo DOA (variante 2)](#indice-1)**

Archivos: [read_adc_xcorr_command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)/[tab_DOA2.py](../../PySensor2/tabs/tab_DOA2.py)

El monitor DOA2 es una herramienta de diagnóstico orientada a comprobar si el microcontrolador está midiendo correctamente los retardos entre micrófonos a partir de la correlación cruzada. Su función principal es mostrar los lags brutos calculados en el STM32 y las métricas asociadas, de modo que el usuario pueda verificar si la captura, la geometría del array y la coherencia entre canales son consistentes antes de confiar en la estimación angular.

En esencia, el sistema se reparte en dos niveles:
1.  **MCU (STM32):** captura las muestras ADC, calcula la correlación cruzada entre canales, entrega los lags y tiempos de proceso, y envía una trama de respuesta con los datos cuando se le solicita.
2.  **Python:** solicita la trama, recibe los datos, interpreta los lags en términos físicos, calcula métricas de consistencia y determina si la medida es suficientemente fiable. Además, expone los retardos medidos entre pares de micrófonos para facilitar la detección de incoherencias, errores de fase o problemas de captura.

<a id="sec-1-1"></a>
### **[1.1 Diferencias respecto a DOA1 (Validación vs Estimación)](#indice-1-1)**
*(Nota: Aquí se explicará el rol de diagnóstico de esta pestaña respecto a la de DOA principal)*

<a id="sec-1-2"></a>
### **[1.2 Geometría del array y parámetros físicos](#indice-1-2)**

Los cuatro micrófonos están situados en las esquinas, formando una geometría cuadrada que puede modelarse como una estructura coplanar donde cada sensor ocupa una coordenada fija respecto al centro del dispositivo. Actualmente se contemplan dos variantes físicas del array:

- una caja con separación de 10 cm entre micrófonos y 
- una nueva caja con separación de 15 cm. 

La interpretación correcta de los datos acústicos depende íntegramente de conocer la posición física relativa de los transductores. El diseño aprovecha la simetría de las diagonales para simplificar el cálculo de la dirección de llegada. En esta configuración, los ejes de referencia para la localización no siguen los lados del cuadrado, sino sus diagonales:
- el eje X se determina mediante la relación entre CH1 y CH3, 
- mientras que el eje Y se calcula a partir del par CH2 y CH4.

Esta rotación de 45 grados en el análisis facilita el cálculo de errores de cierre al disponer de trayectorias cruzadas redundantes.

<a id="sec-1-2-1"></a>
#### **[1.2.1 Configuración física del array](#indice-1-2-1)**

<img src="./Drawing.svg" alt="Geometría del array y micrófonos" width="400">

En la configuración actual, los cuatro micrófonos se sitúan en las esquinas del array: CH1 en (+x, +y), CH2 en (-x, +y), CH3 en (-x, -y) y CH4 en (+x, -y). Esta disposición permite describir la geometría del sistema de forma simétrica respecto al centro de la caja.

Los ejes de referencia no se toman sobre los lados del cuadrado, sino sobre sus diagonales. En consecuencia, el eje X queda definido por la diagonal CH1-CH3, mientras que el eje Y se obtiene a partir del par CH2-CH4.
 
La disposición física en las esquinas de la caja impone tres condiciones que deben verificarse durante la validación del código Python:  
1. Al usar las diagonales como ejes, la distancia efectiva entre micrófonos es de $d \cdot \sqrt{2}$ ($\approx 14.14 \text{ cm}$), no los $10 \text{ cm}$ del lado.  
2. El ángulo $0^\circ$ calculado estará alineado con el eje de una diagonal, lo que supone una rotación de $45^\circ$ respecto a la cara frontal de la caja.  
3. Esta geometría permite validar medidas comparando trayectorias de lados y diagonales, facilitando el descarte de ecos mediante el análisis del error de cierre.

<a id="sec-1-2-2"></a>
#### **[1.2.2 Frecuencia de muestreo (fs)](#indice-1-2-2)**

La precisión de la localización está limitada por la mínima diferencia de tiempo que podemos medir. En este sistema, cada muestra representa un "paso" temporal discreto. Dado que el microcontrolador busca el retardo en el dominio del tiempo mediante una búsqueda de máximo entero, la frecuencia de muestreo dicta la resolución angular nativa del sistema.

Con una separación de 10 cm, un incremento de una única muestra en el lag detectado se traduce en un salto angular de aproximadamente 4.1° en la zona central (broadside). A medida que la fuente se desplaza hacia los extremos (end-fire), esta resolución disminuye debido a la no linealidad de la función arcoseno. Los 48 kHz elegidos representan el equilibrio óptimo entre precisión espacial y carga de computación en el STM32.

La resolución temporal viene dada por $\Delta t = \frac{1}{f_s}$. En la zona central del array (broadside), la resolución angular aproximada puede expresarse como $\Delta \theta \approx \arcsin\!\left(\frac{c}{d\,f_s}\right)$. Con $f_s = 48 \text{ kHz}$, la resolución temporal del sistema es de aproximadamente $20.83 \space \mu\text{s}$ por muestra. Para una separación entre micrófonos de $d = 10 \text{ cm}$, esto se traduce en una resolución angular mínima de unos $4.1^\circ$ por cada muestra de lag en la zona central del array.
 
Para reducir el "salto" de 4.1° y obtener una estimación de ángulo más continua, se podrían implementar las siguientes estrategias:  
1. Oversampling (ADC): Aumentar la frecuencia de muestreo a 96 kHz o 192 kHz reduciría el tamaño del escalón temporal a la mitad o la cuarta parte, aunque duplicaría el uso de memoria y CPU. Ejemplo: Con $f_s = 96000 \text{ Hz}$ y $d = 10 \text{ cm} \rightarrow \Delta \theta \approx \mathbf{2.05^\circ}$.  
2. Interpolación Parabólica: En lugar de buscar el máximo entero del lag en [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40), se puede ajustar una parábola a los tres puntos alrededor del máximo para obtener un lag fraccionario (sub-muestra).  
3. Aumento de la separación (d): Una base acústica más ancha que los 10 cm actuales permitiría capturar mayores diferencias de fase para el mismo ángulo, mejorando la resolución a costa de un hardware más voluminoso. Ejemplo: Con $f_s = 48000 \text{ Hz}$ y $d = 15 \text{ cm} \rightarrow \Delta \theta \approx \mathbf{2.73^\circ}$.  

<a id="sec-1-2-3"></a>
#### **[1.2.3 Rango de búsqueda de lag (maxLag)](#indice-1-2-3)**

En [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40), limitamos cuánto puede desplazarse una señal respecto a otra para encontrar la correlación máxima. Este límite, denominado maxLag, no es arbitrario; está gobernado por el tiempo máximo que el sonido tardaría físicamente en viajar entre los micrófonos más alejados del array.

El límite teórico inferior para el rango de búsqueda viene dado por la separación física $d$ y la frecuencia de muestreo $f_s$:
$N_{teorico} = \frac{d \cdot f_s}{c} \approx \frac{0.1 \text{ m} \cdot 48000 \text{ Hz}}{343 \text{ m/s}} \approx \mathbf{14 \text{ muestras}}$

Para la variante de caja con $d = 15 \text{ cm}$, el mismo cálculo da:
$N_{teorico} = \frac{d \cdot f_s}{c} \approx \frac{0.15 \text{ m} \cdot 48000 \text{ Hz}}{343 \text{ m/s}} \approx \mathbf{21 \text{ muestras}}$

Aunque 14 muestras cubrirían el tiempo de vuelo de una onda plana perfecta entre los dos primeros micrófonos, el sistema utiliza un maxLag de **70 muestras** por razones de robustez. Este margen generoso (aproximadamente 5 veces el límite teórico) garantiza que se capturen correctamente las señales en entornos reales donde frentes de onda no-planos, variaciones de temperatura (que afectan a $c$) o pequeñas holguras mecánicas podrían desplazar el pico de correlación fuera de la ventana ideal. Buscar más allá de este rango no tendría sentido físico y solo incrementaría el riesgo de detectar picos espurios debidos a reverberaciones o ruido ambiente.

Resumen:
- **maxLag = 70 muestras**: Rango de exploración de la correlación cruzada en el microcontrolador.
- **Seguridad**: Proporciona un margen del 500% sobre el límite físico para absorber errores sistemáticos y ambientales.
- **Impacto Computacional**: El esfuerzo de la CPU escala de forma lineal con los parámetros ($O(N \cdot maxLag)$).

**Aclaración de términos técnicos**  
1. **Notación O (Big O)**: Define la complejidad computacional. $O(N \cdot maxLag)$ indica que si multiplicamos por dos el número de muestras o el rango de búsqueda, el tiempo de proceso se duplicará proporcionalmente (escala lineal).  
2. **TOT (Total Time)**: Representa el tiempo total de procesamiento en el firmware (en microsegundos) desde la captura del ADC hasta el envío USB. Es el valor que monitorizamos para asegurar que el sistema no se sature.

<a id="sec-1-3"></a>
### **[1.3 Lags TDOA y significado físico](#indice-1-3)**

Un lag (retardo) es la representación discreta del tiempo de diferencia de llegada (TDOA) de la onda sonora entre dos micrófonos. En este sistema, el microcontrolador busca el desplazamiento que maximiza la similitud entre dos señales capturadas simultáneamente. Si el sonido llega primero al micrófono A y luego al B, el lag detectado nos indica cuánto se "retrasó" la onda al viajar por el aire entre ambos puntos.

Es vital entender que el lag es un valor entero en muestras. Por lo tanto, el sistema tiene una resolución angular discreta. A medida que la fuente se aleja de la perpendicular del eje del array, pequeños cambios en el lag corresponden a cambios cada vez más grandes en el ángulo físico (debido a la naturaleza asintótica de la función arcoseno).

- Signo del Lag: Define qué micrófono recibió el frente de onda primero. Referenciado en la función [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40).
- Lag Positivo (+): Micrófono y recibe la señal antes que el micrófono x.
- Lag Negativo (-): Micrófono x recibe la señal antes que el y.
- Limitación Física: Definimos la slowness normalizada $(s)$ como $s = \frac{c \cdot \text{lag}}{d \cdot f_s}$.
- Si **$|s| > 1$**, el lag detectado es físicamente imposible (ruido, ecos), lo cual es monitorizado para descartar la estimación.

**Sugerencia de Refactorización**  
De cara a futuras versiones, se propone renombrar la función [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40) a términos más descriptivos como lag\_estimation o correlation\_estimation, para reflejar mejor su propósito principal dentro del algoritmo de localización.

<a id="sec-1-4"></a>
### **[1.4 De lag a slowness (s) y ángulos](#indice-1-4)**

La transformación de muestras temporales a ángulos espaciales es el paso final de la interpretación del datos. Utilizamos el concepto de slowness normalizada para mapear el retardo temporal en una escala unitaria que representa el coseno del ángulo de incidencia. Este método es computacionalmente eficiente y permite trabajar con componentes vectoriales antes de obtener el ángulo final en grados.

Para obtener una cobertura de 360 grados, el sistema fusiona la información de dos ejes perpendiculares. Esto resuelve la ambigüedad "delante/detrás" que tendría un solo par de micrófonos 1D. La lógica de conversión en Python se encuentra implementada en los métodos [lag\_to\_s](../../PySensor2/tabs/tab_DOA2.py#L245) y [s\_to\_theta\_deg](../../PySensor2/tabs/tab_DOA2.py#L255).

El cálculo angular de esta etapa se apoya en tres operaciones principales:

- Componente 1D: $\theta_{1D} = \arcsin(s)$. Calculado como [s\_to\_asin\_theta](../../PySensor2/tabs/tab_DOA2.py#L261).
- Estimación 2D: $\theta_{est} = \operatorname{atan2}(s_y, s_x)$, fusionando ejes X (CH1-CH3) e Y (CH2-CH4).
- Normalización: El resultado se limita al rango $(-180^\circ, 180^\circ]$ mediante una función de wrap.

<a id="sec-1-5"></a>
### **[1.5 Métrica de consistencia (closure error)](#indice-1-5)**

La redundancia es nuestra mejor herramienta contra el error. En lugar de confiar en un solo par de micrófonos, el DOA2 utiliza combinaciones de tres micrófonos para verificar la coherencia espacial. Si el sonido tarda $T_{12}$ en ir del micro 1 al 2, y $T_{23}$ del 2 al 3, el tiempo total $T_{13}$ debe ser necesariamente igual a la suma de los otros dos en una onda plana perfecta.

Cualquier desviación de esta suma (el error de cierre) indica que la señal recibida no es una onda plana directa y pura. Esto ocurre frecuentemente en entornos con mucha reverberación, donde el sistema puede estar correlacionando un eco en un canal y la señal directa en otro. El método [compute\_closure\_metrics](../../PySensor2/tabs/tab_DOA2.py#L203) se encarga de cuantificar esta desviación para filtrar medidas basura.

La comprobación de consistencia se resume en dos elementos:

- Errores calculados (e): $e_{13} = \text{lag}_{13} - (\text{lag}_{12} + \text{lag}_{23})$, y combinaciones similares para $e_{14a}$, $e_{14b}$ y $e_{24}$.
- RMS global y umbral de validez: se calcula el valor cuadrático medio de los errores individuales. Si $RMS > 2.0$, la medida se marca como inválida ($\theta\_est = ?$).

<a id="sec-1-6"></a>
### **[1.6 Limitaciones y consideraciones](#indice-1-6)**

Ningún sistema de medida es perfecto, y el DOA2 tiene sus "puntos ciegos" intrínsecas al dominio del tiempo. El mayor enemigo es el fenómeno multipath (ecos). Cuando una reflexión llega con tanta energía como la señal directa, el pico de correlación puede "saltar" al eco, distorsionando completamente la realidad.

Además, dependemos de una calibración geométrica casi micrométrica. Un error de apenas un milímetro en la fabricación del array o en el posicionamiento de un micrófono introduce un sesgo sistemático en los lags que el algoritmo interpretará como un error angular real, especialmente peligroso cerca de los extremos del rango de visión.

Las principales limitaciones de esta aproximación son:

- Ecos y reverberación: Las reflexiones intensas crean picos secundarios; el error de cierre ayuda a detectar estos casos de baja coherencia.
- Sensibilidad geométrica: Errores físicos en la placa se traducen en errores angulares no lineales.
- Impacto de parametrización: El tamaño de ventana (N) y maxLag definen el equilibrio entre inmunidad al ruido y latencia de respuesta.

<br>

<a id="indice-firmware"></a>

## [2. Implementación Firmware — ADC\_XCORR\_STATS (STM32)](#indice-firmware-0) <a id="indice-firmware-0"></a>

Archivo: [read_adc_xcorr_command.c](../../Sensor13/Commands/Src/read_adc_xcorr_command.c)

<a id="sec-2-1"></a>
### **[2.1 Visión general del comando y flujo](#indice-2-1)**

El comando [READ\_ADC\_XCORR\_STATS\_Command](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L174) se ejecuta en el microcontrolador y se encarga de capturar las muestras de los cuatro micrófonos, calcular la correlación cruzada entre los distintos pares de canales y obtener los lags resultantes. Además, mide cuánto tarda cada parte del proceso y empaqueta tanto los datos ADC como los retardos y tiempos de ejecución en una única trama de respuesta para enviarla por el puerto serie.

El flujo de datos ha sido diseñado para ser determinista. Desde que se recibe la petición por USB hasta que se envía la trama END, el sistema sigue una secuencia bloqueante que garantiza que los datos de los 4 canales corresponden exactamente al mismo instante temporal. Esto es crítico para que los retardos entre canales sean significativos para el algoritmo de localización.

El camino que siguen las muestras desde el ADC hasta el puerto serie virtual atraviesa varias etapas de hardware y software. La sincronización se logra mediante el uso de canales DMA espejo que llenan los buffers de memoria mientras la CPU está en reposo o preparando el frame anterior.

De forma resumida, el flujo interno del comando es el siguiente:
1.  Adquisición (ADC): Muestreo simultáneo de los 4 micrófonos.
2.  Transferencia (DMA): Movimiento automático a buffers RAM (adc\_ch1 a adc\_ch4).
3.  Cálculo de la correlación cruzada: Ejecución de la lógica de centrado y correlación en el microcontrolador.
4.  Codificación (USB): Formateo de trama ASCII mediante tokens para envío serie.

<a id="sec-2-2"></a>
### **[2.2 Adquisición ADC (DMA) y sincronización](#indice-2-2)**

Para asegurar que el procesamiento siempre trabaje con datos frescos y coherentes entre canales, el firmware utiliza un sistema de banderas (flags) sincronizadas con los eventos del DMA. Sin este control, la CPU podría estar leyendo un buffer mientras el hardware aún lo está escribiendo, lo que introduciría saltos de fase aleatorios que harían imposible cualquier estimación de DOA.

La lógica de espera implementada en [READ\_ADC\_XCORR\_STATS\_Command](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L114) garantiza que el procesamiento solo comience tras la interrupción de medio buffer (half transfer) o buffer completo. Esto nos permite tener una ventana de tiempo fija y conocida para realizar los cálculos matemáticos sin interferir con la siguiente captura de datos.

En esta parte intervienen dos elementos básicos:

- Flags de captura: uso de `READ_ADC_BUFFER_FLAG` y `READ_ADC_CHANNELS_HALF_FLAG` para coordinar la captura y el momento en que el comando puede empezar a procesar.
- Tamaño de frame: definido mediante `SIGNAL_BUFFER_SIZE` para fijar cuántas muestras se procesan en cada ejecución.

<a id="sec-2-3"></a>
### **[2.3 Estimación de lag por correlación cruzada](#indice-2-3)**

El núcleo de la inteligencia del monitor reside en la función [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40). Esta rutina implementa una búsqueda por fuerza bruta del máximo de la función de correlación cruzada discretizada. En lugar de utilizar transformadas de Fourier (FFT), realizamos productos escalares en el dominio del tiempo, lo cual es más sencillo de depurar y ofrece una precisión de muestra única suficiente para nuestros requisitos de diagnóstico.

Antes de cada multiplicación, es imperativo eliminar cualquier nivel de continua de la señal para evitar que el valor de la correlación se vea sesgado por offsets del hardware. Esta normalización local mejora drásticamente la detección de picos cuando la relación señal/ruido es baja o cuando hay interferencias electromagnéticas constantes en el ADC.

El cálculo de la correlación se apoya en tres pasos básicos:

- Centrado de señal: sustracción de la media de cada canal para eliminar el offset DC.
- Ventana de búsqueda: barrido en el rango `[-maxLag, +maxLag]`.
- Acumulación robusta: uso de acumuladores de 64 bits para prevenir desbordamientos durante el producto escalar.

<a id="sec-2-4"></a>
### **[2.4 Pares de canales calculados](#indice-2-4)**

La geometría del array permite extraer información redundante calculando lags entre distintas combinaciones de micrófonos. Mientras que los pares 1-3 y 2-4 definen los planos principales de localización, el resto de pares proporcionan la base matemática para el cálculo del error de cierre.

Los pares calculados se pueden agrupar así:

- Pares principales: 1-3 (eje X) y 2-4 (eje Y).
- Pares perimetrales: 1-2, 2-3, 3-4 y 4-1 para validación de consistencia.

<a id="sec-2-5"></a>
### **[2.5 Medición de rendimiento (DWT)](#indice-2-5)**

La eficiencia es clave en sistemas embebidos de tiempo real. Para cuantificar la carga de trabajo que supone el cálculo de 6 correlaciones cruzadas, utilizamos el periférico DWT (Data Watchpoint and Trace). Este contador de ciclos de hardware nos permite medir con precisión de nanosegundos cuánto tiempo real consume cada subtarea del algoritmo.

Esta información es reportada de vuelta a la GUI de Python en cada trama. No es solo un dato informativo; sirve para verificar que el procesado no está colisionando con otras tareas de alta prioridad del microcontrolador y para ajustar el tamaño de la ventana de muestras (N) si el tiempo de computación excede el presupuesto temporal disponible.

En esta medición se distinguen dos tiempos:

- Tiempos por par: medida individual de cada llamada a [xcorr\_estimate\_delay](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L40) usando DWT.
- Tiempo total (`t_total`): suma total de los ciclos de CPU desde el inicio del comando hasta la preparación del frame de salida.

<a id="sec-2-6"></a>
### **[2.6 Formato de trama USB: ADC_XCORR_STATS](#indice-2-6)**

La comunicación entre el STM32 y el PC se realiza mediante un protocolo ASCII basado en tokens, lo que facilita enormemente la depuración con cualquier terminal serie estándar sin necesidad de herramientas de análisis de protocolos binarios. Cada paquete de datos está encapsulado entre corchetes y finaliza con una etiqueta de cierre inequívoca.

Este formato prioriza la legibilidad y la extensibilidad. Si en el futuro necesitáramos incluir nuevas métricas (como la potencia de la señal o la varianza del ruido), solo tendríamos que añadir un nuevo token al final de la trama sin romper la compatibilidad con el motor de parseo de Python.

La trama se organiza en cuatro partes:

- Cabecera: metadatos de configuración de la captura, por ejemplo `size`, `fs` y `maxlag`.
- Payload `ADC1..ADC4`: datos crudos de audio para visualización opcional de ondas.
- Tokens `XCORRxx` y tiempos: resultados de correlación y tiempos de procesado por par.
- Terminación `END`: marca de cierre para que el parser detecte el final de la trama de forma fiable.

<a id="sec-2-7"></a>
### **[2.7 Comando alternativo: READ_ADC_XCORR (modo depuración)](#indice-2-7)**

Además del comando principal, existe una variante simplificada denominada [READ\_ADC\_XCORR\_Command](../../Sensor13/Commands/Src/read_adc_xcorr_command.c#L109). Su objetivo es puramente el desarrollo técnico, ofreciendo una salida minimalista que separa los datos de audio de los resultados del procesado en dos líneas distintas para facilitar el copiado y pegado a herramientas de análisis como MATLAB o Excel.

La salida se divide en dos líneas:
- Línea 1: [READ_ADC] con buffers crudos.
- Línea 2: [XCORR_MCU] con los 6 lags calculados sin timings.

<a id="sec-2-8"></a>
### **[2.8 Puntos a revisar / checklist](#indice-2-8)**

Al realizar cambios en el firmware, deben validarse los siguientes puntos críticos:
- Alineación de memoria: Los buffers ADC deben estar alineados para que el DMA los llene correctamente.
- Sustracción de media: Verificar que la media se calcule sobre el buffer completo antes de realizar la multiplicación cruzada.
- Overflow de 64 bits: Asegurar que la variable `acc` de la correlación es siempre `int64_t`.
- Temporización DWT: Verificar que el contador DWT está inicializado; de lo contrario, los tiempos reportados serán nulos.
- Periodo USB: Asegurar que el envío USB de la trama completa no exceda el tiempo de la siguiente solicitud (típicamente > 100 ms).

<br>
<br>

---

<a id="sec-3"></a>
## **[3. Implementación Python — tab_DOA2.py](#indice-3)**

Archivo: [tab_DOA2.py](../../PySensor2/tabs/tab_DOA2.py)
 
<a id="sec-3-1"></a>
### **[3.1 Visión general de la pestaña y objetivo](#indice-3-1)**

La clase [DOA2Tab](../../PySensor2/tabs/tab_DOA2.py#L22) es la responsable de gestionar la interfaz de usuario y la orquestación de la toma de datos. A diferencia de otras pestañas que realizan un procesamiento pesado de señal en el PC, esta pestaña actúa principalmente como un receptor de telemetría avanzada. Su objetivo es proporcionar una consola de diagnóstico que traduzca los resultados matemáticos del STM32 a una representación física comprensible para el ingeniero.

El diseño se basa en un temporizador `QTimer` y en recepción asíncrona de datos serie para evitar bloquear la GUI mientras se esperan las tramas. Esto permite seguir interactuando con los controles de la propia pestaña y observar en tiempo real cómo varían los lags de correlación.

La pestaña DOA2 consta de tres partes principales:
- Consola Dinámica: Visualización en tiempo real de los datos recibidos del microcontrolador.
- Interpretación Física: Conversión de muestras de tiempo a grados angulares.
- Diagnóstico en Caliente: Monitorización de la estabilidad del sistema mediante el análisis de coherencia espacial.

<a id="sec-3-2"></a>
### **[3.2 UI y controles](#indice-3-2)**

La interfaz se ha diseñado para ser lo más ligera posible, evitando el uso de widgets de alto consumo de recursos. El control central es el selector de ángulo de referencia, que establece el "punto cero" para el cálculo de errores. Este valor se resta de la estimación actual para mostrar la desviación real del sistema frente a una fuente de sonido fija y conocida.

Los controles principales de esta sección son:
- Referencia de ángulo (Quelle Winkel): Selector para indicar la posición física real de la fuente y calcular el error sistemático.
- Gestión de Sesión: Botones Start/Stop para controlar el flujo de datos y Clear para vaciar la consola.
- Modos de Vista: Selector Advance Frame para alternar entre telemetría reducida y detallada.

<a id="sec-3-3"></a>
### **[3.3 Modelo de adquisición (QTimer)](#indice-3-3)**

Para evitar saturar el microcontrolador o el bus serie, la adquisición de datos no es continua sino que sigue un modelo de sondeo (polling). Un temporizador de Qt es el encargado de disparar la rutina [\_periodic\_request](../../PySensor2/tabs/tab_DOA2.py#L112) de forma rítmica. Este esquema garantiza que el sistema siempre esté disponible para otras tareas de la interfaz, como el cambio de pestañas o la actualización de campos de texto.

El modelo de adquisición se apoya en dos elementos básicos:
- QTimer: Disparador periódico cada N segundos (configurable por el usuario).
- Sincronización: Uso del flag waiting\_frame para evitar el solapamiento de peticiones si la respuesta del MCU se retrasa.

<a id="sec-3-4"></a>
### **[3.4 Recepción serie y detección de fin de frame](#indice-3-4)**

Los fragmentos de texto llegan al PC de forma desordenada debido a la naturaleza del puerto serie virtual. La función [on\_serial\_chunk](../../PySensor2/tabs/tab_DOA2.py#L55) se encarga de ir ensamblando estas piezas en un buffer de memoria hasta que detecta el carácter de terminación END. Solo en ese momento se considera que la información está lista para ser procesada por el motor de análisis.

La recepción de tramas se apoya en dos mecanismos principales:
- Buffer de Recepción: self.recv\_buf acumula los fragmentos recibidos asíncronamente.
- Trigger de Procesado: La detección del token END indica el cierre de la trama y desactiva el estado de espera.

<a id="sec-3-5"></a>
### **[3.5 Parser del frame y extracción de tokens](#indice-3-5)**

Una vez ensamblada la cadena ASCII completa, la rutina [\_parse\_and\_log](../../PySensor2/tabs/tab_DOA2.py#L131) descompone el texto buscando etiquetas clave. El parser es robusto frente a cambios en el orden de los tokens, permitiendo que el firmware añada o quite información estadística sin necesidad de reescribir la lógica de recepción en el PC.

El parser extrae tres grupos de información:
- Metadatos: Extracción de fs, size y maxlag para configurar las constantes del cálculo.
- Lags de Correlación: Captura de los valores XCORR12 a XCORR34 y almacenamiento en un diccionario.
- Timings: Extracción opcional de los tiempos de procesado del MCU para el modo avanzado.

<a id="sec-3-6"></a>
### **[3.6 Cálculo de slowness y ángulo](#indice-3-6)**

La parte final del pipeline consiste en convertir las muestras temporales en una dirección espacial. Este cálculo se realiza utilizando una serie de funciones de ayuda que implementan la trigonometría inversa del array. Es aquí donde se aplica la velocidad del sonido y la separación física de los micrófonos (constante d) para obtener el ángulo DOA final.

En este contexto, la slowness es una magnitud normalizada derivada del lag medido entre dos micrófonos. Representa la componente direccional del retardo en cada eje del array y se calcula como la relación entre el tiempo de llegada estimado y la geometría física del sistema. En la práctica, permite pasar de un desfase temporal expresado en muestras a una variable adimensional adecuada para aplicar `asin` y `atan2` en el cálculo angular.

El cálculo en Python se organiza en cuatro pasos:
- lag\_to\_s: Conversión de muestras a slowness normalizada mediante [lag\_to\_s](../../PySensor2/tabs/tab_DOA2.py#L245).
- Ángulos 1D: Cálculo de componentes θx y θy mediante [s\_to\_asin\_theta](../../PySensor2/tabs/tab_DOA2.py#L261).
- Fusión 2D: Obtención del ángulo absoluto θ\_est usando [s\_to\_theta\_deg](../../PySensor2/tabs/tab_DOA2.py#L255) y normalización con [wrap\_deg](../../PySensor2/tabs/tab_DOA2.py#L280).
- Wrap y error respecto a referencia: Normalización angular con [wrap\_deg](../../PySensor2/tabs/tab_DOA2.py#L280) y cálculo del error respecto al ángulo de referencia.

<a id="sec-3-7"></a>
### **[3.7 Métrica de calidad: closure metrics](#indice-3-7)**

La validación por redundancia es el filtro de seguridad más potente del DOA2. Al recibir los 6 lags, el sistema puede verificar si existe coherencia espacial analizando los errores de cierre. Esta lógica, encapsulada en [compute\_closure\_metrics](../../PySensor2/tabs/tab_DOA2.py#L203), permite al sistema auto-diagnosticar si una medida es fiable o si está siendo degradada por rebotes acústicos incontrolables en el entorno de prueba.

La métrica de calidad se apoya en dos criterios:
- Cálculo de Errores: Evaluación de las mallas triangulares del array (e13, e14a, e14b, e24).
- Puntuación RMS: Cálculo del error cuadrático medio para determinar la calidad global.
- Gating: Si RMS > 2.0, se invalida la estimación angular para evitar confusión al usuario.

<a id="sec-3-8"></a>
### **[3.8 Formato de línea en consola](#indice-3-8)**
Cada trama procesada se imprime como una línea única en la consola de la pestaña. Dependiendo del estado de Advance Frame, la línea incluirá más o menos detalles técnicos.
- Formato: HH:MM:SS, ref=+X.X, <Lags>, <Angulos>, <Consistencia>, <Final>

<a id="sec-3-9"></a>
### **[3.9 Logging a fichero](#indice-3-9)**
El sistema permite la grabación persistente de los datos recibidos.
- Inicios: Al seleccionar un archivo, se vuelca todo el contenido actual de la consola.
- Runtime: Cada nueva línea procesada se añade automáticamente al archivo, permitiendo análisis estadísticos a posteriori.

<a id="sec-3-10"></a>
### **[3.10 Consideraciones y puntos a revisar](#indice-3-10)**

- Thread-safety: Las comunicaciones serie deben estar bien aisladas de la UI para evitar congelaciones.
- Polling vs Evento: Asegurarse de que el periodo del QTimer no sea inferior al tiempo de respuesta del MCU.
- Robustez del Parser: El parser debe ser capaz de ignorar tramas incompletas o erróneas causadas por ruidos en la línea serie.
- Configuración de d: Actualmente d=0.1 está codificado en el script; para futuras versiones, debería ser un parámetro configurable.


<br>
<br>

---

<a id="sec-4"></a>
## **[4. Documentación Antigua (Referencia)](#indice-4)**

#### 4.1 Monitor de Estadísticas de Correlación MCU (DOA2)
Esta pestaña (tab_DOA2.py) es una herramienta de diagnóstico avanzado diseñada para observar y validar las estadísticas de correlación cruzada calculadas directamente por el firmware del microcontrolador (MCU).

A diferencia de la pestaña de DOA principal, este monitor se centra en los datos "en bruto" y en métricas de calidad matemática para asegurar que los retardos (lags) detectados son físicamente coherentes antes de ser procesados por algoritmos complejos.

#### 4.2 Funcionalidades Principales

#### 4.2.1 Monitorización de Estadísticas MCU
Muestra en tiempo real la respuesta del comando ADC\_XCORR\_STATS. Este comando devuelve:
*   **Lags**: El retardo detectado entre los 6 pares de micrófonos posibles (CH1-2, CH1-3, CH1-4, CH2-3, CH2-4, CH3-4).
*   **Timings**: Tiempos de ejecución exactos en el MCU para cada cálculo de correlación (t\_xcorr) y el tiempo total de procesamiento (TOT).
*   **Metadatos**: Frecuencia de muestreo (fs), tamaño de ventana (N) y retardo máximo buscado (maxlag).

#### 4.2.2 Métricas de Consistencia (Closure Error)
El sistema calcula automáticamente el Error de Cierre entre tríos de micrófonos. En una geometría perfecta, la suma de retardos en un bucle cerrado debería ser cero (ej. Lag(1,2) + Lag(2,3) - Lag(1,3) = 0).
*   **Cálculo de Errores**: Se monitorizan los errores e13, e14a y e24.
*   **Closure RMS**: Un valor global de calidad. 
    *   **RMS < 1.0**: Calidad óptima.
    *   **RMS > 2.0**: El sistema ignora la estimación de ángulo por falta de consistencia (posible ruido, ecos o señal débil).

#### 4.2.3 Estimación de Ángulo 2D y Error
Basándose en el modelo de campo lejano, el monitor calcula:
*   **Componentes θx, θy**: Ángulos 1D proyectados en los ejes principales (CH1-CH3 y CH2-CH4).
*   **Ángulo Estimado (θ\_est)**: Fusión de los ejes para obtener la dirección de llegada absoluta (0° a 360°).
*   **Ángulo de Referencia (ref)**: Permite introducir manualmente la posición real de la fuente sonora para calcular el Error de Estimación (err) en tiempo real.

#### 4.3 Modos de Visualización

Esta pestaña ofrece dos niveles de detalle mediante el selector **"Trama avanzada"**:

**Trama Sencilla (Fines de monitorización)**
Se enfoca en la legibilidad rápida de los resultados finales.<br>
10:25:01, ref=+0.0°, CH1-2:-1, CH1-3:-6, ..., θx=+25.4°, θy=+8.2°, rms=0.71, θ_est=+18.4°, err=+18.4°<br>

**Trama Avanzada (Fines de depuración)**
Incluye métricas internas del MCU y el desglose de errores de cierre.<br>
10:25:01, ref=+0.0°, fs=48000Hz, N=512, maxlag=70, CH1-2:-1(340us), ..., TOT:2500us, θx=+25.4°, θy=+8.2°, e13=0, e14a=-1, e24=0, rms=0.71, θ_est=+18.4°, err=+18.4°<br>

#### 4.4 Sistema de Registro (Logging)
Incluye un sistema de guardado de logs que:
1.  Permite seleccionar un archivo .log o .txt.
2.  Guarda inmediatamente todo el historial acumulado en la consola.
3.  Escribe en tiempo real cada nueva trama recibida, facilitando capturas de larga duración para análisis estadístico posterior.

---

#### 4.5 Registro de Pruebas Reales

A continuación se muestra un extracto de las pruebas realizadas tras la inversión de signo del sensor, mostrando una gran consistencia en el error de cierre (rms) y una estimación de ángulo coherente con la posición física de la fuente sonora (móvil desplazado ~20° del eje central).<br>

10:20:38, ref=+0.0°, CH1-2:-1, CH1-3:-5, CH1-4:-4, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+20.9°, θy=+12.4°, rms=0.71, θ_est=+31.0°, err=+31.0°<br>
10:20:39, ref=+0.0°, CH1-2:-1, CH1-3:-6, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+25.4°, θy=+12.4°, rms=1.00, θ_est=+26.6°, err=+26.6°<br>
10:20:40, ref=+0.0°, CH1-2:-2, CH1-3:-7, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+2, θx=+30.0°, θy=+12.4°, rms=0.71, θ_est=+23.2°, err=+23.2°<br>
10:20:41, ref=+0.0°, CH1-2:-2, CH1-3:-7, CH1-4:-5, CH2-3:-5, CH2-4:-3, CH3-4:+2, θx=+30.0°, θy=+12.4°, rms=0.00, θ_est=+23.2°, err=+23.2°<br>
10:20:42, ref=+0.0°, CH1-2:-1, CH1-3:-6, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+25.4°, θy=+12.4°, rms=1.00, θ_est=+26.6°, err=+26.6°<br>

---

#### 4.6 Capturas de Calibración y Correlación

Para la validación del sistema, se han capturado las siguientes gráficas de correlación cruzada entre los distintos pares de micrófonos, junto con una vista general del monitor durante las pruebas.

#### 4.6.1 Vista General de Correlación
![Vista General](./pictures/20260209/Test_correlation.png)

#### 4.6.2 Detalles por Pares (SVG)

A continuación se muestran las funciones de correlación para cada par de micrófonos. El pico central indica el retardo (lag) detectado. | Par | Gráfica de Correlación | | :--- | :--- | | **CH1-CH2** | ![Par 1-2](./pictures/20260209/Corr(CH1,CH2)_–_Cross-correlation_20260209_124738.svg) | | **CH1-CH3** | ![Par 1-3](./pictures/20260209/Corr(CH1,CH3)_–_Cross-correlation_20260209_124754.svg) | | **CH1-CH4** | ![Par 1-4](./pictures/20260209/Corr(CH1,CH4)_–_Cross-correlation_20260209_124801.svg) | | **CH2-CH3** | ![Par 2-3](./pictures/20260209/Corr(CH2,CH3)_–_Cross-correlation_20260209_124807.svg) | | **CH2-CH4** | ![Par 2-4](./pictures/20260209/Corr(CH2,CH4)_–_Cross-correlation_20260209_124814.svg) | | **CH3-CH4** | ![Par 3-4](./pictures/20260209/Corr(CH3,CH4)_–_Cross-correlation_20260209_124821.svg) | 

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 26/04/2026
*   **Estado:** Formateado según metodología
