<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [25 - Analizador de Espectro (ADC/FFT)](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Adquisición ADC y análisis FFT](#sec-1)
<a id="indice-1-1"></a> [1.1 Objetivo de la pestaña ADC/FFT](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 Flujo general de adquisición y análisis](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 Representación temporal de la señal](#sec-1-3)<br>
<a id="indice-1-4"></a> [1.4 Representación espectral y tipos de FFT](#sec-1-4)<br>
<a id="indice-1-5"></a> [1.5 Métricas de tiempo y rendimiento](#sec-1-5)<br>
<a id="indice-1-6"></a> [1.6 Limitaciones y consideraciones](#sec-1-6)<br>

### <a id="indice-2"></a> [2. Implementación Firmware — ADC_FFT_STATS](#sec-2)
<a id="indice-2-1"></a> [2.1 Visión general del comando y variantes](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Captura ADC y sincronización DMA](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Cálculo FFT en el microcontrolador](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Formato de trama USB](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Medición de tiempos y variantes de salida](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Puntos a revisar](#sec-2-6)<br>

### <a id="indice-3"></a> [3. Implementación Python — tab_adc_fft.py](#sec-3)
<a id="indice-3-1"></a> [3.1 Visión general de la pestaña y objetivo](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 UI y controles](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Modelo de adquisición (QTimer)](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 Recepción serie y parsing de tramas](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Visualización temporal y espectral](#sec-3-5)<br>
<a id="indice-3-6"></a> [3.6 Modos Real FFT y Complex FFT](#sec-3-6)<br>
<a id="indice-3-7"></a> [3.7 Métricas, fase y exportación SVG](#sec-3-7)<br>
<a id="indice-3-8"></a> [3.8 Puntos a revisar](#sec-3-8)<br>

### <a id="indice-4"></a> [4. Documentación Antigua (Referencia)](#sec-4)
<a id="indice-4-1"></a> [4.1 Archivos de Referencia](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Capacidades de Visualización](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Flujo de Adquisición](#sec-4-3)<br>
<a id="indice-4-4"></a> [4.4 Parámetros de Control](#sec-4-4)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Adquisición ADC y análisis FFT](#indice-1)**

Archivos: [read_adc_fft_stats_command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)/[tab_adc_fft.py](../../PySensor2/tabs/tab_adc_fft.py)

<a id="sec-1-1"></a>
### **[1.1 Objetivo de la pestaña ADC/FFT](#indice-1-1)**

La pestaña ADC/FFT está orientada a observar en tiempo real qué está entrando realmente por los cuatro canales analógicos y cómo se distribuye esa señal en frecuencia. Su función principal es servir como herramienta de inspección y diagnóstico: permite validar amplitud, ruido, saturación, contenido espectral y coste temporal del procesado FFT.

En esencia, el sistema se reparte en dos niveles:
1.  MCU (STM32): captura una ventana sincronizada de los cuatro canales, calcula la FFT y envía por USB tanto los datos temporales como los espectros y métricas de tiempo.
2.  Python: solicita periódicamente la trama, la parsea, representa la señal en el dominio del tiempo y de la frecuencia, y muestra opcionalmente fase y estadísticas de ejecución.

<a id="sec-1-2"></a>
### **[1.2 Flujo general de adquisición y análisis](#indice-1-2)**

El flujo de trabajo de esta pestaña sigue un pipeline directo desde el ADC hasta la visualización:

1.  Python envía una petición periódica (`ADC_FFT_STATS` o `ADC_FFTX_STATS`).
2.  El firmware espera a tener un buffer ADC fresco y sincronizado.
3.  El microcontrolador calcula la FFT para cada canal y prepara la trama de salida.
4.  Python recibe la respuesta, separa bloques `ADCx`, `FFTx` y métricas, y actualiza las gráficas.

Este esquema permite inspeccionar simultáneamente la señal cruda y su contenido espectral sin desacoplar una vista de la otra.

<a id="sec-1-3"></a>
### **[1.3 Representación temporal de la señal](#indice-1-3)**

La vista temporal muestra directamente la señal adquirida por cada micrófono tras convertir las cuentas ADC a voltios. En la pestaña, esta representación sirve para comprobar aspectos básicos pero críticos:

- presencia o ausencia de señal
- amplitud efectiva
- clipping o saturación
- offsets DC o asimetrías entre canales
- coherencia visual entre los cuatro micrófonos

En [tab_adc_fft.py](../../PySensor2/tabs/tab_adc_fft.py#L76), cada canal se dibuja con una escala temporal en milisegundos y una escala vertical de `0` a `3.3 V`.

<a id="sec-1-4"></a>
### **[1.4 Representación espectral y tipos de FFT](#indice-1-4)**

La vista espectral es la segunda mitad del diagnóstico. A partir de la misma ventana temporal, el sistema representa la magnitud FFT para cada canal y, en modo complejo, también la fase.

La pestaña soporta dos variantes principales:

- `ADC_FFT_STATS`: usa FFT real y representa magnitud espectral.
- `ADC_FFTX_STATS`: usa FFT compleja, añade fase y amplía la instrumentación de salida.

Esta doble opción permite cubrir dos necesidades distintas:

- inspección rápida de magnitud y armónicos dominantes
- análisis más avanzado cuando interesa estudiar comportamiento de fase o validar el procesado complejo

En la interfaz, la selección entre ambos modos se hace desde el control `FFT Mode`.

<a id="sec-1-5"></a>
### **[1.5 Métricas de tiempo y rendimiento](#indice-1-5)**

Además de representar la señal, esta pestaña mide cuánto cuesta procesarla en el microcontrolador. Para cada canal, la trama puede incluir tiempos de:

- cálculo FFT
- normalización / magnitud
- transmisión USB
- tiempo total por canal

Estas métricas son importantes porque permiten relacionar calidad de visualización con coste computacional real. No solo se trata de “ver la FFT”, sino de saber si el sistema puede sostener esa carga con la frecuencia de muestreo y el tamaño de buffer elegidos.

<a id="sec-1-6"></a>
### **[1.6 Limitaciones y consideraciones](#indice-1-6)**

Aunque la pestaña es muy útil para diagnóstico, hay varias limitaciones que conviene tener presentes:

- la resolución espectral depende directamente de `FFT_SIZE` y de la frecuencia de muestreo
- la visualización está condicionada por el ancho de banda USB y por el tiempo de procesado en el STM32
- la fase solo tiene sentido cuando el modo complejo y el nivel de señal son adecuados
- la amplitud mostrada depende de la conversión ADC a voltios y del centrado aplicado en firmware
- el volumen de datos por trama es alto, por lo que el periodo de petición debe elegirse con cuidado para no saturar la comunicación

<a id="sec-2"></a>
## **[2. Implementación Firmware — ADC_FFT_STATS](#indice-2)**

Archivo: [read_adc_fft_stats_command.c](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)

<a id="sec-2-1"></a>
### **[2.1 Visión general del comando y variantes](#indice-2-1)**

La base principal del firmware para esta pestaña está en [READ_ADC_FFT_STATS_Command](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c#L18). Este comando adquiere una ventana ADC fresca, calcula la FFT de los cuatro canales y devuelve en una sola trama tanto los datos temporales como los espectrales y las métricas de tiempo.

Además de esta variante principal, en el mismo archivo existe una versión extendida:

- `READ_ADC_FFT_STATS_Command`: FFT real con magnitud y tiempos
- `READ_ADC_FFTX_STATS_Command`: FFT compleja con magnitud, fase y tiempos adicionales

También existen otros archivos relacionados, como `read_adc_fft_command.c` o `fft_stats_command.c`, pero la base más coherente con la pestaña actual es `read_adc_fft_stats_command.c`.

<a id="sec-2-2"></a>
### **[2.2 Captura ADC y sincronización DMA](#indice-2-2)**

El comando fuerza primero una nueva adquisición ADC marcando `READ_ADC_BUFFER_FLAG` y `READ_ADC_CHANNELS_HALF_FLAG`, y espera a que el buffer quede disponible antes de empezar el procesado. Esto garantiza que los cuatro canales correspondan al mismo bloque temporal y evita mezclar datos antiguos con datos nuevos.

La sincronización por DMA es importante porque:

- mantiene alineadas las cuatro señales
- desacopla captura y procesado
- reduce la intervención de CPU durante la adquisición

Sin esta disciplina, la comparación entre canales perdería valor tanto en tiempo como en frecuencia.

<a id="sec-2-3"></a>
### **[2.3 Cálculo FFT en el microcontrolador](#indice-2-3)**

Una vez capturado el bloque, el firmware convierte las cuentas ADC a voltios y centra la señal alrededor de `0 V` restando `1.65 V`. Después utiliza CMSIS-DSP para calcular la FFT.

En la variante real:

- se usa `arm_rfft_fast_f32` para la FFT real
- se calcula la magnitud con `arm_cmplx_mag_f32`
- se normaliza dividiendo por `FFT_SIZE`

En la variante compleja:

- se construye un buffer complejo intercalado
- se usa `arm_cfft_f32`
- se calculan magnitud y fase

Este diseño permite que el PC reciba ya el espectro listo para visualizar, sin necesidad de recalcular la FFT en Python.

<a id="sec-2-4"></a>
### **[2.4 Formato de trama USB](#indice-2-4)**

La comunicación usa tramas ASCII largas pero fáciles de depurar. En la variante real, la estructura general es:

`[ADC_FFT_STATS,size=N,fs=F,ADC1,...,ADC2,...,ADC3,...,ADC4,...,FFT1,...,FFT2,...,FFT3,...,FFT4,...,t_fft_ch1=..., ..., END]`

En la variante compleja, aparecen además bloques `FFTXx` y `PHASEx`.

La trama puede entenderse en cuatro partes:

- Cabecera: `size` y `fs`
- Bloques temporales: `ADC1..ADC4`
- Bloques espectrales: `FFT1..FFT4` o `FFTX1..FFTX4`
- Tokens de métricas y terminación `END`

Este formato es costoso en ancho de banda, pero muy cómodo para depuración y para mantener un parser Python simple.

En la implementación actual, los bins FFT se serializan con `%.6f`. Este cambio incrementa el tamaño de la trama, pero reduce la cuantización artificial de bins pequeños y mejora la visualización en dB cuando el espectro contiene componentes débiles. En las pruebas realizadas, el salto importante de calidad se produjo al pasar de `%.4f` a `%.5f`; el paso de `%.5f` a `%.6f` aportó una mejora visual menor a cambio de un aumento adicional del tiempo de transmisión.

<a id="sec-2-5"></a>
### **[2.5 Medición de tiempos y variantes de salida](#indice-2-5)**

El firmware mide tiempos usando el contador DWT del núcleo Cortex-M4. Para cada canal se pueden reportar:

- `t_fft_chX`
- `t_norm_chX`
- `t_tx_chX`
- `t_total_chX`

En la variante compleja aparecen además tiempos de magnitud o fase según la implementación. Estas medidas ayudan a cuantificar el coste real del pipeline y a comparar configuraciones de FFT real frente a FFT compleja.

Desde el punto de vista documental, conviene distinguir claramente entre:

- la salida funcional principal para la pestaña
- las variantes de instrumentación y diagnóstico
- los archivos que parecen copias o experimentos históricos

<a id="sec-2-6"></a>
### **[2.6 Puntos a revisar](#indice-2-6)**

Al tocar esta parte del firmware, conviene revisar al menos estos puntos:

- Coherencia entre `SIGNAL_BUFFER_SIZE`, `FFT_SIZE` y lo que espera Python.
- Integridad de la trama: verificar que todos los bloques `ADCx`, `FFTx` y `END` salen completos.
- Coste de transmisión USB: el tamaño de la trama puede convertirse en el cuello de botella.
- Consistencia entre variante real y compleja: asegurar que ambas usan un formato que el parser Python entienda correctamente.
- Duplicidad de código: revisar el papel actual de `read_adc_fft_command.c` y `fft_stats_command.c` para evitar mantener variantes innecesarias.
- Precisión de serialización: al aumentar de `%.4f` a `%.5f` y luego a `%.6f`, el tiempo de transmisión observado pasó aproximadamente de `10 ms` a `15 ms` y después a `22 ms`. La mejora visual existe, pero todo apunta a que `%.5f` será probablemente el compromiso más razonable cuando se quiera equilibrar calidad espectral y tiempo de refresco.

<a id="sec-3"></a>
## **[3. Implementación Python — tab_adc_fft.py](#indice-3)**

Archivo: [tab_adc_fft.py](../../PySensor2/tabs/tab_adc_fft.py)

<a id="sec-3-1"></a>
### **[3.1 Visión general de la pestaña y objetivo](#indice-3-1)**

La clase [ADCFFTTab](../../PySensor2/tabs/tab_adc_fft.py#L222) gestiona la pestaña de adquisición ADC y espectro FFT en tiempo real. A diferencia de otras pestañas donde Python realiza parte del procesado DSP, aquí la mayor parte del trabajo matemático pesado se hace en el STM32 y la aplicación se centra en recibir, parsear y representar la información.

Su misión principal es mostrar de forma simultánea, canal por canal:

- la señal temporal en voltios
- la magnitud FFT
- la fase, si está disponible
- las métricas de tiempo reportadas por el firmware

Esto la convierte en una herramienta muy útil para validar cadena analógica, muestreo, espectro y coste de procesado.

<a id="sec-3-2"></a>
### **[3.2 UI y controles](#indice-3-2)**

La interfaz ofrece varios controles que afectan a la forma de solicitar y representar la FFT:

- `FFT Mode`: permite alternar entre `Real FFT` y `Complex FFT`.
- `Show Phase`: muestra u oculta la fase cuando la trama la incluye.
- `Show DC`: permite mostrar o ocultar la componente de continua solo en la gráfica, sin modificar la trama recibida.
- `Scale`: conmuta entre representación lineal y representación en dB.
- `Start` / `Stop`: arrancan o detienen la adquisición periódica.

Estos controles actúan principalmente a nivel de visualización y replot, de modo que la misma trama puede inspeccionarse con distintos criterios sin volver a pedir datos al microcontrolador.

La interfaz combina una fila superior de control con una cuadrícula de gráficas. Entre los controles más relevantes están:

- `FFT Mode`: selecciona entre `Real FFT` y `Complex FFT`
- `Show Phase`: activa o desactiva la superposición de fase
- `Start/Stop`: controlan la adquisición periódica
- `Period (s)`: fija la cadencia de petición
- `Fs (Hz)` y `Send Fs`: permiten cambiar la frecuencia de muestreo del sistema
- `Status`: informa del estado de comunicación y parsing

Debajo de esta fila, la pestaña organiza ocho gráficas en una cuadrícula 2x2:

- cuatro gráficas temporales
- cuatro gráficas FFT

Cada canal se representa con una pareja de vistas para relacionar directamente la forma de onda con su contenido espectral.

<a id="sec-3-3"></a>
### **[3.3 Modelo de adquisición (QTimer)](#indice-3-3)**

La adquisición se basa en un `QTimer` que dispara [\_periodic\_request](../../PySensor2/tabs/tab_adc_fft.py#L420). En cada periodo, la pestaña:

- limpia el buffer de recepción
- marca que está esperando una trama
- envía el comando FFT seleccionado por serie

El modo de trabajo es explícitamente periódico y controlado por el usuario. Esto es importante porque las tramas son grandes y no conviene pedir una nueva captura antes de haber procesado la anterior.

<a id="sec-3-4"></a>
### **[3.4 Recepción serie y parsing de tramas](#indice-3-4)**

La recepción serie se hace por fragmentos. [on_serial_chunk](../../PySensor2/tabs/tab_adc_fft.py#L434) concatena los datos hasta encontrar `END]`, que actúa como marcador de fin de trama.

Después, [\_parse\_and\_plot](../../PySensor2/tabs/tab_adc_fft.py#L449) se encarga de:

- extraer `size` y `fs`
- localizar los bloques `ADC1..ADC4`
- localizar los bloques `FFT1..FFT4`, `FFTX1..FFTX4` y `PHASE1..PHASE4`
- extraer los tiempos `t_fft_chX`, `t_norm_chX`, `t_tx_chX` y `t_total_chX`
- convertir los valores ADC a voltios
- almacenar el último paquete en `last_fft_data`

Este parser está basado en bloques etiquetados, lo que hace más robusta la separación entre datos temporales, espectrales y métricas.

<a id="sec-3-5"></a>
### **[3.5 Visualización temporal y espectral](#indice-3-5)**

La representación espectral se ha refinado para facilitar la inspección visual en señales reales. En modo lineal, la gráfica muestra directamente las magnitudes recibidas del STM32. En modo dB, la pestaña usa el máximo del canal como referencia `0 dB` y aplica un suelo dinámico basado en el menor bin positivo recibido.

Este detalle es importante porque la trama ASCII del firmware cuantiza los bins muy pequeños. Si muchos de ellos llegan como `0.00000`, una conversión directa a dB degrada mucho la gráfica. El suelo dinámico implementado en [tab_adc_fft.py](../../PySensor2/tabs/tab_adc_fft.py#L129) evita esos saltos extremos sin alterar los datos originales.

La opción `Show DC` añade además una ayuda visual práctica: permite ocultar el bin `0` cuando la componente de continua domina el espectro e impide ver el resto de frecuencias con claridad.

La representación gráfica se apoya en la clase [Canvas](../../PySensor2/tabs/tab_adc_fft.py#L25), basada en Matplotlib. Cada canal dispone de:

- una gráfica temporal con amplitud en voltios frente a tiempo en milisegundos
- una gráfica FFT con magnitud frente a frecuencia en kHz

Esta organización permite revisar simultáneamente:

- presencia de señal
- diferencias de amplitud entre canales
- saturación o ruido
- armónicos, resonancias o tonos dominantes

La pestaña actualiza ambas vistas de los cuatro canales cada vez que llega una trama válida.

<a id="sec-3-6"></a>
### **[3.6 Modos Real FFT y Complex FFT](#indice-3-6)**

La pestaña soporta dos caminos de visualización:

- `Real FFT`: usa los bloques `FFT1..FFT4`
- `Complex FFT`: usa `FFTX1..FFTX4` y `PHASE1..PHASE4`

Cuando hay fase disponible, la aplicación realiza un `unwrap` antes de dibujarla, lo que evita discontinuidades artificiales de `±180°` y mejora la legibilidad de la curva.

La selección entre ambos modos se hace desde `FFT Mode`, y el comando enviado al firmware cambia automáticamente entre `ADC_FFT_STATS` y `ADC_FFTX_STATS`.

<a id="sec-3-7"></a>
### **[3.7 Métricas, fase y exportación SVG](#indice-3-7)**

Cada gráfica FFT puede mostrar información adicional dentro de la propia figura:

- tiempos de cálculo FFT
- tiempos de normalización
- tiempos de transmisión
- tiempo total por canal

Cuando está activa la fase, se dibuja sobre un segundo eje vertical. Además, cada gráfica espectral incluye un pequeño botón `[ Save SVG ]` que permite exportar la figura en formato vectorial.

Esto hace que la pestaña no sea solo una vista de monitorización, sino también una herramienta práctica para documentación y análisis comparativo.

<a id="sec-3-8"></a>
### **[3.8 Puntos a revisar](#indice-3-8)**

Al tocar esta pestaña, conviene revisar al menos estos puntos:

- Coherencia entre el modo seleccionado y la estructura real de la trama recibida.
- Robustez del parser frente a tramas incompletas o mezcladas.
- Coste de redibujado: ocho gráficas con Matplotlib no son gratuitas en CPU.
- Sincronía entre la frecuencia `fs` mostrada en UI y la reportada por firmware.
- Mantenimiento del código: hay varias variantes FFT en el proyecto y conviene no documentar la equivocada.

<a id="sec-4"></a>
## **[4. Documentación Antigua (Referencia)](#indice-4)**

La pestaña ADC/FFT es una de las herramientas de diagnóstico más potentes de la aplicación. Permite la visualización simultánea en tiempo real de los 4 canales de entrada (micrófonos), mostrando tanto la forma de onda original como su descomposición espectral.

<a id="sec-4-1"></a>
### **[4.1 Archivos de Referencia](#indice-4-1)**
*   Interfaz Python: [`tab_adc_fft.py`](../../PySensor2/tabs/tab_adc_fft.py)
*   Comandos Firmware (C): [`read_adc_fft_stats_command.c`](../../Sensor13/Commands/Src/read_adc_fft_stats_command.c)

<a id="sec-4-2"></a>
### **[4.2 Capacidades de Visualización](#indice-4-2)**

Esta pestaña divide la pantalla en una cuadrícula de 2x2, donde cada celda corresponde a un canal del ADC.

#### 1. Dominio del Tiempo (ADC)
*   Muestra la señal de audio raw capturada por los micrófonos.
*   Escala: 0 a 3.3V (mapeada dinámicamente desde las cuentas de 12 bits del ADC).
*   Permite verificar visualmente la presencia de ruido, saturación (clipping) o ausencia de señal.

#### 2. Dominio de la Frecuencia (FFT)
*   Calcula y representa la magnitud de la Transformada Rápida de Fourier.
*   Modos soportados:
    *   Real FFT (`ADC_FFT_STATS`): Procesamiento optimizado para señales reales.
    *   Complex FFT (`ADC_FFTX_STATS`): Incluye información de fase y es útil para análisis avanzados.
*   Fase: Es posible superponer la curva de fase (en rojo) sobre la de magnitud.
*   Exportación: Cada gráfico FFT tiene un botón para guardar la captura en formato SVG vectorial.

#### 3. Métricas de Rendimiento (Stats)
En la esquina superior derecha de cada gráfico FFT se muestran tiempos de ejecución medidos directamente en el microcontrolador (usando el contador de ciclos DWT):
*   `FFT`: Tiempo de cálculo de la transformada.
*   `Norm`: Tiempo de normalización y cálculo de magnitud.
*   `TX`: Tiempo de transmisión de la trama por USB.
*   `Total`: Tiempo total del ciclo de adquisición-procesado.

<a id="sec-4-3"></a>
### **[4.3 Flujo de Adquisición](#indice-4-3)**

1.  **Petición**: Python solicita datos periódicamente (cada 50ms - 5s).
2.  Captura: El firmware espera a que el DMA llene el buffer de los 4 canales de forma síncrona.
3.  Procesado (DSP): Se utiliza la librería CMSIS-DSP de ARM para calcular la FFT de 256 o 512 puntos.
4.  **Codificación**: Se genera una trama ASCII masiva que contiene los 4 canales de tiempo y los 4 de frecuencia.
5.  **Renderizado**: Python utiliza `PyQtGraph` o `Matplotlib` (según versión) para dibujar miles de puntos sin bloquear la interfaz.

<a id="sec-4-4"></a>
### **[4.4 Parámetros de Control](#indice-4-4)**
*   Fs (Hz): Permite cambiar la frecuencia de muestreo global del sistema directamente desde la pestaña.
*   Period (s): Ajusta la tasa de refresco de la interfaz.

---
*Nota: Esta pestaña es crítica para verificar la respuesta de los micrófonos antes de proceder con el algoritmo de Localización (DOA).*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología


