<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [30 - Algoritmo DOA (DOA v9)](./00_sound_detector.md)

<a id="indice"></a>
## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Algoritmo DOA (variante 1)](#sec-1)
<a id="indice-1-1"></a> [1.1 Objetivo del algoritmo DOA](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 Geometría del array y parámetros físicos](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 Pipeline matemático de estimación](#sec-1-3)<br>
<a id="indice-1-4"></a> [1.4 Correlación, PSR y refinamiento sub-sample](#sec-1-4)<br>
<a id="indice-1-5"></a> [1.5 Fusión 2D y cálculo angular](#sec-1-5)<br>
<a id="indice-1-6"></a> [1.6 Limitaciones y consideraciones](#sec-1-6)<br>

### <a id="indice-2"></a> [2. Implementación Firmware — DOA_2D (STM32)](#sec-2)
<a id="indice-2-1"></a> [2.1 Visión general del comando DOA_2D](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Detección de evento por energía](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Formato de trama USB](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Papel del firmware dentro del algoritmo DOA](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Puntos a revisar](#sec-2-5)<br>

### <a id="indice-3"></a> [3. Implementación Python — DOA/tab_DOA9.py](#sec-3)
<a id="indice-3-1"></a> [3.1 Visión general de la pestaña y objetivo](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 UI y controles](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Modelo de adquisición (QTimer)](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 Recepción serie y parsing de tramas](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Procesado de buffers y correlación](#sec-3-5)<br>
<a id="indice-3-6"></a> [3.6 Gating de calidad: PSR y rechazo de bordes](#sec-3-6)<br>
<a id="indice-3-7"></a> [3.7 Fusión 2D y filtrado angular](#sec-3-7)<br>
<a id="indice-3-8"></a> [3.8 Consola y logging](#sec-3-8)<br>
<a id="indice-3-9"></a> [3.9 Parámetros internos del algoritmo](#sec-3-9)<br>
<a id="indice-3-10"></a> [3.10 Puntos a revisar](#sec-3-10)<br>

### <a id="indice-4"></a> [4. Escenarios de funcionamiento (Operación normal)](#sec-4)
<a id="indice-4-1"></a> [4.1 Modo vigilancia (Silencio)](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Detección de evento acústico](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Diagnóstico y rechazo de medidas](#sec-4-3)<br>

### <a id="indice-5"></a> [5. Documentación Antigua (Referencia)](#sec-5)

### <a id="indice-6"></a> [6. Glosario de Parámetros del Algoritmo](#sec-6)
<a id="indice-6-1"></a> [6.1 Constantes Físicas](#sec-6-1)<br>
<a id="indice-6-2"></a> [6.2 Filtros de Confianza (Gating)](#sec-6-2)<br>
<a id="indice-6-3"></a> [6.3 Procesamiento de Señal (DSP)](#sec-6-3)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Algoritmo DOA (variante 1)](#indice-1)**

Archivos: [read_doa_2d_command.c](../../Sensor13/Commands/Src/read_doa_2d_command.c)/[DOA/tab_DOA9.py](../../PySensor2/tabs/DOA/tab_DOA9.py)

<a id="sec-1-1"></a>
### **[1.1 Objetivo del algoritmo DOA](#indice-1-1)**

El algoritmo DOA de esta variante está orientado a estimar directamente la dirección de llegada de una fuente sonora a partir de los buffers ADC capturados por el microcontrolador. A diferencia del monitor DOA2, aquí el objetivo no es inspeccionar lags o métricas internas, sino convertir una ráfaga acústica válida en un ángulo útil y estable para el usuario.

En esencia, el sistema se reparte en dos niveles:
1.  MCU (STM32): monitoriza la energía de la señal, detecta eventos acústicos y envía por USB los cuatro canales ADC cuando se supera el umbral configurado.
2.  Python: recibe la trama `DOA_2D`, procesa los buffers, calcula la correlación entre pares ortogonales, aplica filtros de calidad y obtiene el ángulo final.

<a id="sec-1-2"></a>
### **[1.2 Geometría del array y parámetros físicos](#indice-1-2)**

Los cuatro micrófonos están situados en las esquinas del dispositivo, formando una geometría cuadrada coplanar. Actualmente se contemplan dos variantes físicas del array:

- una caja con `d = 10 cm`
- una caja con `d = 15 cm`

Esta disposición permite estimar la dirección de llegada combinando dos ejes ortogonales:

- el eje X se obtiene a partir del par `ADC1-ADC3`
- el eje Y se obtiene a partir del par `ADC2-ADC4`

En la implementación actual de [DOA/tab_DOA9.py](../../PySensor2/tabs/DOA/tab_DOA9.py#L216), la distancia usada para el cálculo es `d = 0.1 m` y la velocidad del sonido se fija en `c = 343 m/s`. La frecuencia de muestreo nominal que llega desde firmware es `fs = 48 kHz`.

La interpretación correcta del ángulo depende de conocer bien estos parámetros físicos. Si `d` no coincide con la geometría real de la caja, el error angular se escala de forma directa. Del mismo modo, la frecuencia de muestreo y la velocidad del sonido condicionan la resolución temporal y el rango físico de retardos válidos.

<a id="sec-1-3"></a>
### **[1.3 Pipeline matemático de estimación](#indice-1-3)**

El cálculo DOA de esta variante sigue un pipeline claro desde la recepción de la trama hasta la obtención del ángulo filtrado. La lógica principal está implementada en [compute_doa_2d_from_buffers](../../PySensor2/tabs/DOA/tab_DOA9.py#L96) y se puede resumir así:

1.  Validación de la trama: si el estado recibido es `TIMEOUT`, no se calcula ángulo; si es `EVENT`, se extraen los cuatro buffers `ADC1..ADC4`.
2.  Centrado de señal: a cada buffer se le resta su media para eliminar la componente continua.
3.  Correlación por ejes: se calcula una correlación para el eje X (`ADC1-ADC3`) y otra para el eje Y (`ADC2-ADC4`).
4.  Gating de calidad: se aplican restricciones físicas, PSR y rechazo de picos de borde.
5.  Refino sub-sample: el lag entero se mejora mediante ajuste parabólico.
6.  Fusión angular: con los dos retardos válidos se obtiene una estimación 2D usando `atan2`.
7.  Filtrado temporal: el ángulo final puede suavizarse con un filtro IIR para evitar saltos bruscos.

<a id="sec-1-4"></a>
### **[1.4 Correlación, PSR y refinamiento sub-sample](#indice-1-4)**

La estimación del retardo no se basa en una sola operación, sino en varias etapas encadenadas que buscan robustez frente a ruido, picos espurios y cuantización temporal.

El motor de correlación principal de esta pestaña usa [gcc_phat_corr](../../PySensor2/tabs/DOA/tab_DOA9.py#L76), es decir, correlación generalizada en frecuencia con ponderación PHAT. Este enfoque reduce la influencia de la amplitud espectral y da más peso a la fase, lo que mejora el comportamiento en entornos con reverberación.

La decisión sobre si una correlación es aceptable se apoya en tres elementos:

- Restricción física de `maxlag`: el lag buscado se recorta al mínimo entre el límite físico del array y el valor recibido o permitido por firmware.
- PSR (Peak-to-Sidelobe Ratio): [compute_psr](../../PySensor2/tabs/DOA/tab_DOA9.py#L56) mide si el pico dominante destaca lo suficiente sobre el resto de la correlación.
- Rechazo de picos en borde: si el máximo aparece justo en el límite de búsqueda, la medida se considera poco fiable.

Una vez validado el pico, se aplica [refine_lag_parabolic](../../PySensor2/tabs/DOA/tab_DOA9.py#L33) para obtener un retardo fraccional. Este refinamiento permite ganar resolución angular sin necesidad de aumentar la frecuencia de muestreo.

<a id="sec-1-5"></a>
### **[1.5 Fusión 2D y cálculo angular](#indice-1-5)**

Cuando los dos ejes del sistema son válidos, el algoritmo fusiona la información para obtener un único ángulo DOA en el plano. Esta parte se realiza en [compute_doa_2d_from_buffers](../../PySensor2/tabs/DOA/tab_DOA9.py#L96).

El proceso se apoya en tres pasos:

- Conversión de lag a componente normalizada: cada retardo refinado se transforma en una magnitud direccional usando la relación $\frac{c \cdot lag}{d \cdot f_s}$.
- Construcción del vector 2D: se obtiene una componente `sx` para el eje X y una componente `sy` para el eje Y.
- Cálculo angular: el ángulo final se obtiene con `atan2(sy, sx)`, lo que permite cubrir los cuatro cuadrantes.

Además del ángulo instantáneo, la pestaña mantiene un filtro IIR interno (`alpha = 0.2` por defecto) para estabilizar la lectura entre capturas sucesivas. Esto reduce el temblor visual cuando la señal es válida pero presenta pequeñas variaciones de retardo.

<a id="sec-1-6"></a>
### **[1.6 Limitaciones y consideraciones](#indice-1-6)**

Esta variante DOA ofrece una estimación angular más directa que DOA2, pero también es más sensible a varios factores físicos y algorítmicos. Al apoyarse en una única decisión final de ángulo, cualquier error previo en la detección del evento, en la correlación o en la geometría del array impacta directamente en el resultado mostrado.

Las principales limitaciones de esta aproximación son:

- Sensibilidad a la geometría: si `d` no representa con precisión la separación real entre micrófonos, el ángulo calculado se sesga.
- Dependencia del evento acústico: el firmware solo envía buffers cuando la energía supera umbral, por lo que sonidos débiles o transitorios pueden no llegar al procesado.
- Sensibilidad a ecos y reverberación: aunque GCC-PHAT y el PSR ayudan, los rebotes fuertes siguen pudiendo desplazar el pico de correlación.
- Resolución temporal finita: el sistema sigue limitado por `fs`, aunque el refinamiento parabólico reduce parcialmente ese efecto.
- Dependencia del ajuste de parámetros: `min_std`, `psr_min`, `reject_edge_peak`, `phat_eps` y `alpha` cambian de forma importante el comportamiento práctico del algoritmo.

<a id="sec-2"></a>
## **[2. Implementación Firmware — DOA_2D (STM32)](#indice-2)**

Archivo: [read_doa_2d_command.c](../../Sensor13/Commands/Src/read_doa_2d_command.c)

<a id="sec-2-1"></a>
### **[2.1 Visión general del comando DOA_2D](#indice-2-1)**

El comando [DOA_2D_Command](../../Sensor13/Commands/Src/read_doa_2d_command.c#L32) no calcula directamente la dirección de llegada. Su papel dentro del sistema es mucho más acotado: vigilar si aparece un evento acústico suficientemente energético, capturar una ventana de muestras válida y enviarla al PC para que Python realice el procesado completo.

Desde el punto de vista funcional, el firmware hace tres cosas:

1.  Espera a que la energía de la señal supere un umbral o a que expire el timeout.
2.  Si hay evento, empaqueta una trama `DOA_2D` con `status`, `size`, `fs`, `energy` y los cuatro canales ADC.
3.  Si no hay evento dentro del tiempo previsto, responde con `TIMEOUT`.

<a id="sec-2-2"></a>
### **[2.2 Detección de evento por energía](#indice-2-2)**

La detección de evento se implementa de forma muy simple y barata desde el punto de vista computacional. En cada iteración, el comando fuerza una nueva adquisición ADC, espera a que los buffers estén listos y calcula una energía agregada sumando el valor absoluto de las desviaciones de los cuatro canales respecto al centro ADC (`2048`).

Este mecanismo usa dos parámetros clave definidos en firmware:

- Umbral de energía: `DOA_ENERGY_TH = 150000`
- Tiempo máximo de espera: `DOA_TIMEOUT_MS = 2000`

Si la energía acumulada supera el umbral, el comando considera que hay un evento acústico válido y envía la trama al PC. Si no ocurre dentro del tiempo fijado, se devuelve `TIMEOUT`. Esta filosofía reduce tráfico USB innecesario y evita procesar tramas vacías en Python.

<a id="sec-2-3"></a>
### **[2.3 Formato de trama USB](#indice-2-3)**

La respuesta del comando usa una trama ASCII sencilla y legible, lo que facilita la depuración desde terminal y simplifica el parser en Python. La estructura general es:

`[DOA_2D,status=EVENT|TIMEOUT,size=N,fs=F,energy=E,ADC1,...,ADC2,...,ADC3,...,ADC4,...,END]`

La trama se puede entender en cuatro partes:

- Cabecera: `status`, `size`, `fs` y `energy`
- Payload ADC: bloques `ADC1`, `ADC2`, `ADC3` y `ADC4`
- Separación por tokens: cada canal se identifica explícitamente
- Terminación `END`: marca de cierre para detectar el final del frame

Cuando el comando responde con `TIMEOUT`, la salida se simplifica a:

`[DOA_2D,status=TIMEOUT]`

<a id="sec-2-4"></a>
### **[2.4 Papel del firmware dentro del algoritmo DOA](#indice-2-4)**

En esta variante, el firmware actúa como etapa de adquisición inteligente, no como motor principal de estimación angular. La parte matemática pesada del DOA se ha desplazado a Python, mientras que el STM32 se centra en decidir cuándo merece la pena enviar una ráfaga.

Esto tiene varias consecuencias prácticas:

- El firmware no calcula correlaciones ni ángulos en `DOA_2D`
- El PC recibe datos crudos y tiene libertad para cambiar el algoritmo sin tocar el micro
- El criterio de activación depende del umbral de energía, no de una validación acústica más sofisticada
- La latencia final depende tanto del evento detectado como del tiempo de procesado en Python

Este reparto de responsabilidades encaja bien con una fase de desarrollo y ajuste del algoritmo, porque permite iterar en `DOA/tab_DOA9.py` sin recompilar firmware cada vez.

<a id="sec-2-5"></a>
### **[2.5 Puntos a revisar](#indice-2-5)**

Al modificar esta parte del firmware, conviene revisar al menos estos puntos:

- Umbral de energía: comprobar si `DOA_ENERGY_TH` sigue siendo adecuado para el nivel real de señal.
- Timeout: verificar si `DOA_TIMEOUT_MS` encaja con el ritmo de petición desde la GUI.
- Coherencia de `fs`: asegurar que la frecuencia enviada en la trama coincide con la configuración ADC activa.
- Tamaño de buffer: validar que `SIGNAL_BUFFER_SIZE` sigue siendo razonable para el tráfico USB y el cálculo posterior.
- Integridad de trama: revisar que la salida `DOA_2D` siempre termina correctamente en `END`.

<a id="sec-3"></a>
## **[3. Implementación Python — DOA/tab_DOA9.py](#indice-3)**

Archivo: [DOA/tab_DOA9.py](../../PySensor2/tabs/DOA/tab_DOA9.py)

Nota: esta pestaña histórica ya no está integrada en la aplicación Python principal actual (`main_window.py`), aunque se conserva en `PySensor2/tabs/DOA/`.

Nota: esta pestaña histórica ya no está integrada en la aplicación Python principal actual (`main_window.py`), aunque se conserva en `PySensor2/tabs/DOA/`.

<a id="sec-3-1"></a>
### **[3.1 Visión general de la pestaña y objetivo](#indice-3-1)**

La clase [DOATab](../../PySensor2/tabs/DOA/tab_DOA9.py#L216) es la responsable de gestionar la interfaz de usuario y de ejecutar el cálculo DOA a partir de los buffers crudos recibidos desde firmware. En esta variante, la pestaña no actúa como monitor de telemetría, sino como estimador angular completo.

Su misión principal es recibir una trama `DOA_2D`, validar si contiene un evento útil, calcular el retardo entre pares de canales ortogonales y transformar ese resultado en un ángulo estable mostrado en la interfaz.

<a id="sec-3-2"></a>
### **[3.2 UI y controles](#indice-3-2)**

La interfaz de esta pestaña combina controles de adquisición, parámetros físicos y elementos de diagnóstico. Los controles más importantes son:

- `Start/Stop`: controlan el bucle de petición periódica del comando `DOA_2D`.
- `Period (s)`: fija la cadencia con la que se solicita una nueva trama al firmware.
- `d (m)`: permite ajustar la distancia entre micrófonos usada en el cálculo trigonométrico.
- `Pair`: selector heredado de fases anteriores del desarrollo; hoy la estimación 2D usa pares fijos ortogonales.
- `Mode`: permite elegir entre `XCORR` y `GCC-PHAT` a nivel de interfaz, aunque el camino principal actual se apoya en `GCC-PHAT`.
- `Clear console` y `Save log`: utilidades para depuración y registro de pruebas.
- `Angle` y `Status`: muestran el resultado angular y el estado interno de la estimación.

<a id="sec-3-3"></a>
### **[3.3 Modelo de adquisición (QTimer)](#indice-3-3)**

La adquisición en Python se organiza mediante un temporizador `QTimer`. El método [\_periodic\_request](../../PySensor2/tabs/DOA/tab_DOA9.py#L436) se ejecuta con la periodicidad definida por el usuario y envía el comando `DOA_2D` al puerto serie.

Este modelo se apoya en dos ideas:

- Sondeo periódico: la pestaña no escucha de forma pasiva, sino que solicita explícitamente una trama en cada periodo.
- Estado de espera: la variable `waiting_frame` evita procesar datos fuera de contexto y marca cuándo se espera una respuesta válida.

Este diseño es simple y suficiente para el tipo de interacción actual, donde la frecuencia de actualización es baja y se prioriza la estabilidad de la interfaz.

<a id="sec-3-4"></a>
### **[3.4 Recepción serie y parsing de tramas](#indice-3-4)**

La recepción serie se basa en un buffer acumulativo. [on_serial_chunk](../../PySensor2/tabs/DOA/tab_DOA9.py#L443) concatena los fragmentos recibidos y dispara el procesado cuando detecta el token `END]`.

La rutina [\_parse\_and\_process](../../PySensor2/tabs/DOA/tab_DOA9.py#L454) realiza después varias tareas:

- valida que la trama comience por `[DOA_2D`
- extrae `status`, `energy` y `fs`
- si el estado es `TIMEOUT`, actualiza la UI y termina
- localiza los bloques `ADC1..ADC4`
- convierte los datos ADC a voltios con `3.3 / 4095`
- alinea la longitud efectiva de los cuatro buffers antes del cálculo

Con esto, la pestaña deja preparada una estructura `adc_data` homogénea para el algoritmo DOA.

<a id="sec-3-5"></a>
### **[3.5 Procesado de buffers y correlación](#indice-3-5)**

El núcleo del cálculo reside en [compute_doa_2d_from_buffers](../../PySensor2/tabs/DOA/tab_DOA9.py#L96). Esta función toma los cuatro canales y calcula una estimación bidimensional a partir de dos pares ortogonales:

- eje X: `ADC1-ADC3`
- eje Y: `ADC2-ADC4`

Cada par pasa por el mismo pipeline:

- eliminación de la media
- correlación mediante [gcc_phat_corr](../../PySensor2/tabs/DOA/tab_DOA9.py#L76)
- limitación física del rango de búsqueda
- localización del pico dominante
- refinamiento parabólico del lag

El resultado intermedio no es todavía un ángulo, sino un conjunto de lags refinados y métricas de confianza para cada eje.

<a id="sec-3-6"></a>
### **[3.6 Gating de calidad: PSR y rechazo de bordes](#indice-3-6)**

Antes de aceptar una medida, la pestaña aplica varios filtros de calidad. Esta parte es importante porque evita que ruido, saturaciones o correlaciones dudosas produzcan un ángulo falso.

Los filtros más relevantes son:

- `min_std`: descarta pares cuya señal es demasiado plana.
- `psr_min`: exige que el pico de correlación sea suficientemente dominante dentro de cada eje.
- `reject_edge_peak`: invalida el resultado si el máximo aparece justo en el borde del rango de búsqueda.
- `psr_min_2d`: añade una condición extra para exigir calidad suficiente en ambos ejes a la vez.
- `r_min`: descarta vectores direccionales demasiado pequeños aunque la correlación haya pasado los filtros anteriores.

Si cualquiera de estas comprobaciones falla, la pestaña resetea `theta_filt`, actualiza el estado y no muestra un ángulo nuevo.

<a id="sec-3-7"></a>
### **[3.7 Fusión 2D y filtrado angular](#indice-3-7)**

Cuando los dos ejes son válidos, el algoritmo calcula `sx` y `sy` y obtiene el ángulo con `atan2`. Este valor representa la estimación instantánea de la dirección de llegada.

Para evitar saltos bruscos entre capturas consecutivas, la pestaña mantiene un filtro IIR:

`theta_filt = (1 - alpha) * theta_filt + alpha * theta_new`

En la implementación actual, `alpha = 0.2`. Esto suaviza la visualización y hace que el ángulo mostrado en pantalla sea más estable sin perder demasiada capacidad de seguimiento.

<a id="sec-3-8"></a>
### **[3.8 Consola y logging](#indice-3-8)**

La pestaña mantiene una consola interna para depuración y puede escribir también a fichero. El registro de líneas se realiza mediante [log_line](../../PySensor2/tabs/DOA/tab_DOA9.py#L665), mientras que [select_log_file](../../PySensor2/tabs/DOA/tab_DOA9.py#L631) permite elegir el archivo de salida.

Cada línea de log incluye información temporal y varias magnitudes internas del cálculo, por ejemplo:

- `energy`
- `sx`, `sy`
- `psr_x`, `psr_y`
- `angle_2d`
- `angle_filt`

Esto permite revisar una sesión después de la captura sin depender únicamente de la UI en tiempo real.

<a id="sec-3-9"></a>
### **[3.9 Parámetros internos del algoritmo](#indice-3-9)**

La pestaña expone o utiliza internamente varios parámetros que condicionan el comportamiento práctico del algoritmo:

- `d = 0.1`
- `c = 343.0`
- `alpha = 0.2`
- `r_min = 0.2`
- `min_std = 1e-4`
- `psr_min = 4.0`
- `psr_min_2d = 5.0`
- `reject_edge_peak = True`
- `phat_eps = 1e-12`

Estos valores no son simples constantes arbitrarias. Actúan como compromisos entre sensibilidad, robustez, estabilidad visual y tasa de falsos positivos.

<a id="sec-3-10"></a>
### **[3.10 Puntos a revisar](#indice-3-10)**

Al tocar esta parte del código, conviene revisar al menos lo siguiente:

- Coherencia entre UI y pipeline real: los selectores `Pair` y `Mode` no reflejan completamente el camino principal actual de cálculo.
- Gestión de `maxlag_fw`: actualmente puede quedar `None`, por lo que el límite práctico depende del máximo físico calculado en Python.
- Consistencia del gating: conviene revisar si `psr_min`, `psr_min_2d` y `r_min` siguen bien ajustados para el entorno real.
- Mensajes de estado: verificar que todos los casos de fallo devuelven una razón clara al usuario.
- Logging: asegurar que el formato de salida sigue siendo útil si cambia el algoritmo o la trama recibida.

<a id="sec-4"></a>
## **[4. Escenarios de funcionamiento (Operación normal)](#indice-4)**

Esta sección describe el comportamiento esperado de la pestaña en un despliegue real, asumiendo que el microcontrolador responde correctamente a las solicitudes periódicas.

<a id="sec-4-1"></a>
### **[4.1 Modo vigilancia (Silencio)](#indice-4-1)**

Bajo condiciones de silencio prolongado, el sistema entra en un bucle de vigilancia pasiva:
*   **Solicitud periódica:** Python envía el comando `DOA_2D` según el periodo configurado (ej. cada 1s).
*   **Respuesta del firmware:** El microcontrolador espera el tiempo definido en `DOA_TIMEOUT_MS` (2s) y, al no detectar picos de energía, devuelve una trama de tipo `TIMEOUT`.
*   **Interfaz de Usuario:** El indicador de estado muestra **"Status: Timeout"**. La etiqueta del ángulo mantiene su último valor válido o muestra "—", indicando que el enlace de comunicaciones está activo pero no hay datos nuevos que procesar.

<a id="sec-4-2"></a>
### **[4.2 Detección de evento acústico](#indice-4-2)**

Cuando se produce un sonido (aplauso, chasquido, etc.) que supera el umbral de energía configurado en firmware (actualmente `DOA_ENERGY_TH = 30000`):
*   **Captura y envío:** El STM32 rompe el bucle de espera, captura una ráfaga de los 4 canales ADC y envía la trama completa a Python.
*   **Procesado instantáneo:** La pestaña recibe el bloque y realiza el cálculo de correlación GCC-PHAT en ambos ejes.
*   **Actualización visual:** 
    *   La consola muestra: `-> Frame EVENT received (E=XXXX)`.
    *   El indicador de estado cambia a: **"Status: Event detected! (E=XXXX r=X.XX)"**.
    *   La etiqueta del ángulo muestra el resultado: **"Angle: +XX.XX° (2D)"**.
*   **Estabilización (Filtro IIR):** Si el sonido es persistente o repetitivo desde la misma fuente, la aguja del ángulo se estabiliza de forma suave debido al coeficiente `alpha = 0.2`.

<a id="sec-4-3"></a>
### **[4.3 Diagnóstico y rechazo de medidas](#indice-4-3)**

No todos los sonidos detectados por energía resultan en una medición de ángulo válida. El sistema incluye un mecanismo de auto-descarte si no se cumple la calidad mínima (Gating):
*   **"Status: Invalid Peak/PSR":** Se detectó sonido, pero el pico de correlación no destaca sobre el ruido (ruido ambiente alto o fuente difusa).
*   **"Status: Low signal (r=X.XX)":** Los retardos medidos no son consistentes físicamente con el modelo del array (la magnitud del vector direccional es insuficiente).
*   **"Status: Weak axis":** El evento fue detectado, pero uno de los dos ejes ortogonales (X o Y) no presenta una confianza (PSR) suficiente (mínimo 3.5 en el código).

---

<a id="sec-5"></a>
## **[5. Documentación Antigua (Referencia)](#indice-5)**

## Índice de Documentación Antigua
*   [Documentación antigua: Localización Acústica (DOA)](#pestana-doa)
*   [Documentación antigua: Técnicas y algoritmos para localización de fuente sonora (DOA / AOA)](#tecnicas-algoritmos-doa)

---

<a name="pestana-doa"></a>
## Documentación antigua: Localización Acústica (DOA)

La pestaña **DOA (Direction of Arrival)** es el módulo más avanzado de la suite PySensor. Su propósito no es solo visualizar señales, sino interpretar la información de tiempo de llegada de los 4 micrófonos para calcular la posición angular de una fuente sonora en tiempo real.

### Interfaz de Usuario e Interacción

La interfaz está diseñada para ofrecer tanto control sobre los parámetros físicos como una monitorización detallada del proceso estocástico:

*   **Controles de Adquisición**:
    *   **Start/Stop**: Inicia el bucle de petición del comando `DOA_2D`.
    *   **Period (s)**: Define la cadencia de "vigilancia". Un valor de 1.0s significa que el microcontrolador monitorizará eventos y, si no ocurre nada, enviará un timeout cada segundo para mantener la interfaz viva.
*   **Parámetros Físicos**:
    *   **d (m)**: Parámetro crítico. Es la distancia entre micrófonos opuestos del array (normalmente 10 cm). Si este valor no es exacto, el cálculo del ángulo se desviará.
    *   **Pair Selector**: Permite forzar el análisis a un par específico para pruebas de 1D, aunque el modo principal ahora usa la fusión de todos los canales.
*   **Modos de Correlación**:
    *   **XCORR**: Rápido, ideal para señales simples o entornos controlados.
    *   **GCC-PHAT**: El "estándar de oro". Utiliza una transformación de fase que blanquea el espectro, eliminando la influencia de la amplitud de las frecuencias y centrándose solo en la fase. Es extraordinariamente efectivo para ignorar ecos en habitaciones pequeñas.
*   **Visualización**:
    *   **Angle Display**: Muestra el ángulo filtrado en grados ($+0^\circ$ es el centro, $+90^\circ$ derecha, $-90^\circ$ izquierda).
    *   **Consola en tiempo real**: Proporciona un flujo constante de metadatos sobre cada captura.

### El Pipeline de Procesamiento Interno

Cuando llega una trama `[DOA_2D,...]`, se dispara una secuencia de procesado de señal en milisegundos:

1.  **Validación de Trama**: Se comprueba el `status`. Si es `TIMEOUT`, la UI simplemente espera al siguiente ciclo. Si es `EVENT`, se extraen los 4 bloques `ADC1...ADC4`.
2.  **Conversión y Centrado**: Los valores 0-4095 se convierten a voltios ($V = \text{val} \cdot 3.3 / 4095$) y se les resta la media aritmética. Eliminar la componente DC es vital para que la correlación no presente un sesgo.
3.  **Motor de Correlación Cruzada**:
    *   Se calculan las funciones de correlación para dos ejes: Eje X (ADC1-3) y Eje Y (ADC2-4).
    *   Se busca el pico máximo absoluto dentro de los límites físicos permitidos (calculados según la velocidad del sonido $c$ y la distancia $d$).
4.  **Refinado Sub-Sample (Parabólico)**:
    *   Como la resolución está limitada por la frecuencia de muestreo (48kHz), el retardo puro solo podría ser en pasos discretos.
    *   Se aplica un ajuste parabólico usando los vecinos del pico máximo para encontrar el "Lag real" con una precisión de hasta 0.1 muestras.
5.  **Filtros de Confianza (Gating)**:
    *   **PSR (Peak-to-Sidelobe Ratio)**: Se mide qué tan dominante es el pico respecto al resto de la correlación. Si el PSR es bajo (señal ruidosa), la captura se descarta.
    *   **Rechazo de Bordes**: Si el pico ocurre justo en el límite del buffer, se considera poco fiable y se ignora.
6.  **Fusión Ortogonal y Ángulo**:
    *   Se calculan los cosenos directores de cada eje.
    *   Se utiliza `arctan2` para fundir ambos ejes en un ángulo de $360^\circ$.
7.  **Filtro IIR Estabilizador**:
    *   Para evitar que el ángulo "salte" demasiado entre capturas, se aplica un filtro de un polo: $\theta_{\text{filt}} = (1-\alpha) \theta_{\text{prev}} + \alpha \theta_{\text{new}}$.

### Integración con Firmware: El Comando `DOA_2D`

La gran potencia de esta pestaña reside en que **el microcontrolador es inteligente**. En lugar de enviar datos sin parar, el comando `DOA_2D`:
*   Mantiene al ADC capturando en modo DMA circular.
*   Calcula constantemente la "energía" de la ráfaga.
*   **Solo transmite vía USB** cuando la energía supera el umbral (p. ej. un aplauso).
*   Esto libera el ancho de banda del USB y permite que el Dashboard de Python procese ráfagas de alta calidad sin latencia acumulada.

### Evolución y Componentes del Algoritmo

El algoritmo actual es el resultado de una evolución incremental a través de varias versiones (`tabs/DOA/`):

1.  **Fundación (v1)**: Definición de la geometría del array, cálculo de lag entero y sub-sample (parabólico) y conversión básica de TDOA a ángulo.
2.  **Restricción Física (v2)**: Introducción de límites de búsqueda basados en la velocidad del sonido y la distancia entre micrófonos, evitando ángulos imposibles.
3.  **Gating de Calidad (v3)**: Implementación de filtros para descartar ráfagas ruidosas donde el pico de correlación no es lo suficientemente agudo.
4.  **Protocolo PSR y Borde (v4)**: Uso del *Peak-to-Sidelobe Ratio* (PSR) para medir la confianza de la detección y rechazo de picos en los bordes del buffer.
5.  **Robustez con GCC-PHAT (v5)**: Incorporación del algoritmo *Generalized Cross-Correlation with Phase Transform*, que permite una localización precisa incluso en entornos con ecos y reverberación.
6.  **Fusión Ortogonal 2D (v6/Actual)**: Integración del comando `DOA_2D` con disparo por energía en firmware y algoritmo de fusión en Python para obtener un ángulo de 360° mediante el uso de dos ejes ortogonales (ADC1-3 y ADC2-4).

---
*Nota: La precisión del ángulo depende críticamente de la correcta definición de la distancia 'd' y de que la relación señal-ruido sea suficiente para superar el umbral de PSR.*

<a name="tecnicas-algoritmos-doa"></a>
## Documentación antigua: Técnicas y algoritmos para localización de fuente sonora (DOA / AOA)

Te separo los métodos en tres grandes familias:

### 1) Métodos basados en diferencias de tiempo (TDoA / GCC)
Son los más clásicos para arrays pequeños como tu matriz de 4 micrófonos.

#### 1.1. Cross-Correlation clásica (XCorr)
*   Se calcula la correlación entre cada par de micrófonos.
*   El retardo del máximo $\to$ dirección aproximada.
*   **Ventajas**: fácil de implementar, robusto, rápido.
*   **Limitaciones**: poca resolución angular.

#### 1.2. GCC-PHAT (Generalized Cross-Correlation – Phase Transform)
Es la técnica estándar en sonido.
*   Se obtiene la FFT de cada micrófono.
*   Se calcula:
$$R_{12}(\tau) = \mathcal{F}^{-1} \left( \frac{X_1(f)X_2^*(f)}{|X_1(f)X_2^*(f)|} \right)$$
*   El máximo da el retardo.
*   **Ventajas**: muy robusto al ruido, de los mejores para arrays pequeños.
*   **Limitaciones**: sigue siendo un método global, no permite resolución ultra fina.

#### 1.3. SRP-PHAT (Steered Response Power – PHAT)
*   Evalúa muchas posibles direcciones y mira dónde hay mayor "energía de dirección".
*   **Ventajas**: muy estable, mejor que GCC-PHAT.
*   **Desventaja**: más pesado computacionalmente (hay trucos para hacerlo en STM32).

### 2) Métodos basados en diferencias de fase (espectro en frecuencias)
Aprovechan que el retardo de señal genera un cambio lineal de fase.

#### 2.1. Phase Difference of Arrival (PDoA)
*   A partir de la FFT, se compara la fase entre micrófonos en frecuencias dominantes.
*   Se resuelve el ángulo usando:
$$\Delta\phi = 2\pi f \frac{d \sin(\theta)}{c}$$
*   **Ventajas**: muy preciso a frecuencias largas, ligero en CPU.
*   **Desventaja**: ambigüedad de fase si el mic está muy separado (no es tu caso).

#### 2.2. Weighted Least Squares (WLS) para fase
*   Combina las diferencias de fase de varias bandas.
*   Muy usado en arrays de micrófonos compactos.

### 3) Métodos avanzados (subespacios y beampforming)
Estos son más complejos pero ofrecen muchísima precisión. Con un STM32 pueden ser difíciles, pero no imposibles si optimizamos.

#### 3.1. Beamforming Delay-and-Sum
*   Simula "apuntar" el array hacia una dirección aplicando retardos artificiales.
*   Se ve dónde la energía es máxima.
*   **Ventaja**: bonito y fácil de visualizar.
*   **Desventaja**: resolución baja.

#### 3.2. Superdirective Beamforming
*   Optimiza pesos para maximizar relación señal-ruido en una dirección.
*   Puede dar muy buen rendimiento.

#### 3.3. MUSIC (Multiple Signal Classification)
*   Uno de los algoritmos de DoA más precisos.
*   Usa descomposición en subespacios (autovectores).
*   **Ventajas**: resolución espectacular.
*   **Desventaja**: demasiado pesado para un STM32G4 sin DSP avanzado.

#### 3.4. ESPRIT
*   Parecido a MUSIC, con matemáticas más compactas.
*   Aún así, pesado para microcontroladores pequeños.

### 4) Técnicas híbridas modernas

#### 4.1. GCC-PHAT + PDoA combinado
Lo usan muchos dispositivos reales (altavoces inteligentes).
*   **Ventajas**: Robusto al ruido, preciso, computacionalmente razonable.

#### 4.2. Tracking dinámico (Kalman / Particle Filter)
Después de obtener un ángulo por frame:
*   Se filtra.
*   Se obtiene trayectoria estable.
*   Altamente recomendable para tu GUI.

---

### Recomendación realista para tu proyecto en STM32G473
Dadas tus FFT, DMA, y arquitectura ya montada:

1.  **Empezar por: GCC-PHAT**: Es fácil, funciona bien y no requiere apenas RAM.
2.  **Después: Fase (PDoA) para refinar**: Combinas resultados $\to$ estabilizas el ángulo.
3.  **Opcional: Filtro de Kalman en la salida**: La GUI mostrará un ángulo estable y suave.

### Resumen: lista final de técnicas que puedes investigar
1.  Cross-Correlation clásica
2.  GCC-PHAT
3.  SRP-PHAT
4.  PDoA (Phase Difference of Arrival)
5.  WLS para fase
6.  Beamforming Delay-and-Sum
7.  Superdirective Beamforming
8.  MUSIC
9.  ESPRIT
10. GCC-PHAT + PDoA (híbrido, recomendado)
11. Kalman filter para suavizar DoA

---

### Documentación Histórica y Teórica (Chats)
Para profundizar en la evolución y los fundamentos matemáticos del algoritmo de localización, consulta los siguientes documentos:

*   [**Modelo Geométrico TDOA**](../chats/16_Tarjeta%20stm32g4_sensor%20-%20sound%20detection%20-%20Modelo%20geométrico%20TDOA.pdf): Fundamentos de la trigonometría aplicada al array.
*   [**Técnicas de Localización Sonora**](../chats/17_Tarjeta%20stm32g4_sensor%20-%20sound%20detection%20-%20Técnicas%20localización%20sonora.pdf): Revisión de algoritmos y estado del arte.
*   [**Localización de Sonido STM32**](../chats/23_Tarjeta%20stm32g4_sensor%20-%20sound%20detection%20-%20Localización%20de%20sonido%20STM32.pdf): Detalles de la implementación inicial.
*   [**FFT, DSP y Detección de Dirección (DOA)**](../chats/26_Tarjeta%20stm32g4_sensor%20-%20sound%20detection%20-%20STM32G4%20–%20FFT,%20DSP%20y%20Detección%20de%20Dirección%20(DoA).pdf): Guía completa de procesado de señal.
*   [**Consolidación de Versiones DOA**](../chats/07_Tarjeta%20stm32g4_sensor%20-%20sound%20detection%20-%20Consolidación%20de%20versiones%20DOA.pdf): Diario de cambios y evolución del software.

---

[Volver al Mapa Maestro](./00_sound_detector.md)

<a id="sec-6"></a>
## **[6. Glosario de Parámetros del Algoritmo](#indice-6)**

Para ajustar el rendimiento del localizador, es fundamental entender qué hace cada variable interna en `DOA/tab_DOA9.py`. Estos parámetros actúan como "filtros de calidad" para asegurar que solo los sonidos reales y limpios muevan la aguja.

<a id="sec-6-1"></a>
### **[6.1 Constantes Físicas](#indice-6-1)**
*   **d (m)**: Distancia entre micrófonos opuestos (ADC1-3 o ADC2-4). Por defecto 0.1m (10 cm). Es la base del cálculo trigonométrico; un error aquí escala linealmente en el error del ángulo.
*   **c (m/s)**: Velocidad del sonido (343 m/s a 20°C). Se usa para convertir el retardo de tiempo (lags) en distancia física.
*   **fs (Hz)**: Frecuencia de muestreo (típicamente 48,000 Hz). Define la resolución temporal básica del sistema.

<a id="sec-6-2"></a>
### **[6.2 Filtros de Confianza (Gating)](#indice-6-2)**
*   **r_min (0.2)**: Magnitud mínima del vector de llegada. El algoritmo calcula un vector $(s_x, s_y)$. Si la longitud de este vector es muy pequeña ($< 0.2$), significa que los retardos medidos no son consistentes con una fuente lejana o hay demasiado ruido. En ese caso, la medida se ignora.
*   **psr_min (4.0)**: *Peak-to-Sidelobe Ratio* para pares individuales. Mide qué tan "afilado" es el pico de correlación comparado con el ruido circundante. Un valor de 4.0 exige que el pico sea claramente dominante.
*   **psr_min_2d (5.0)**: Umbral de PSR combinado para el modo 2D. Exige que tanto el eje X como el eje Y tengan mediciones de alta calidad simultáneamente para dar por válido el ángulo.
*   **min_std (1e-4)**: Desviación estándar mínima de la señal. Si un canal de ADC está "muerto" o tiene una señal extremadamente plana, el algoritmo lo descarta para evitar dividir por cero en el GCC-PHAT.
*   **reject_edge_peak (True)**: Si el pico de correlación ocurre justo en el borde de la ventana de búsqueda, se ignora. Esto evita falsos positivos producidos por señales que están fuera del rango físico del array.

<a id="sec-6-3"></a>
### **[6.3 Procesamiento de Señal (DSP)](#indice-6-3)**
*   **alpha (0.2)**: Coeficiente del filtro IIR (suavizado). 
    *   Un valor bajo (0.1 - 0.2) da mucha estabilidad pero reacciona lento a movimientos rápidos.
    *   Un valor alto (0.5 - 0.8) reacciona instantáneamente pero la aguja puede "temblar" más.
*   **phat_eps (1e-12)**: Un valor infinitesimal añadido al denominador del algoritmo GCC-PHAT para evitar errores matemáticos cuando no hay señal (evita la división por cero).
*   **Parabolic Refinement**: No es un parámetro ajustable por el usuario, pero es la técnica que permite al algoritmo "ver" entre muestras de 48kHz, logrando una precisión angular mucho mayor que la que permitiría el tiempo de muestreo puro.

---
---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 26/04/2026
*   **Estado:** Formateado según metodología

