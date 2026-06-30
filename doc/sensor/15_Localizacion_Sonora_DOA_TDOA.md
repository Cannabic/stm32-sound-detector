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

### <a id="indice-5"></a> [5. PySensor2 — fórmulas iniciales en `tab_DOA_v1` / `v2` / `v3`](#sec-5)
<a id="indice-5-1"></a> [5.1 Conversión de ADC a voltios](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Eliminación de continua / centrado de señal](#sec-5-2)<br>
<a id="indice-5-3"></a> [5.3 Correlación cruzada](#sec-5-3)<br>
<a id="indice-5-4"></a> [5.4 Refinamiento sub-muestra y conversión física](#sec-5-4)<br>
<a id="indice-5-5"></a> [5.5 Límite físico del lag, arcsin 1D y fusión 2D (atan2)](#sec-5-5)<br>
<a id="indice-5-6"></a> [5.6 Retardo físico, lag muestral y desfase senoidal](#sec-5-6)<br>
<a id="indice-5-7"></a> [5.7 Proyecciones s_x, s_y y atan2 (no dos ángulos 1D)](#sec-5-7)<br>
<a id="indice-5-8"></a> [5.8 Lag entero, límite físico y arcsin (Excel / ASENO)](#sec-5-8)<br>
<a id="indice-5-9"></a> [5.9 θ(k) no lineal, sensibilidad dθ/dk y cruz 2D](#sec-5-9)<br>
<a id="indice-5-10"></a> [5.10 Geometría resumida, causas prácticas y validación por capas](#sec-5-10)<br>
<a id="indice-5-11"></a> [5.11 50 kHz vs 100 kHz: lag y resolución angular (10 cm)](#sec-5-11)<br>
<a id="indice-5-12"></a> [5.12 Ejes principales (1–3, 2–4) y pares diagonales opcionales](#sec-5-12)<br>
<a id="indice-5-13"></a> [5.13 Tres orígenes: hoja 28, TDOA 1D y array en cruz 2D](#sec-5-13)<br>
<a id="indice-5-14"></a> [5.14 Tabla de referencia: k, x y ángulo (10 cm, 50 kHz, 1 kHz)](#sec-5-14)<br>
<a id="indice-5-15"></a> [5.15 Tabla 2D: real → lags enteros → reconstrucción](#sec-5-15)<br>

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

<a id="sec-5"></a>
## **[5. PySensor2 — fórmulas iniciales en `tab_DOA_v1` / `v2` / `v3`](#indice-5)**

Sí. En la hoja 28, para las primeras versiones `tab_DOA_v1.py` / `v2` / `v3`, las primeras fórmulas importantes del algoritmo son estas:

<a id="sec-5-1"></a>
### **[5.1 Conversión de ADC a voltios](#indice-5-1)**

Primero se convierte cada muestra cruda del ADC a tensión:

$$V[n] = ADC[n] \cdot \frac{3.3}{4095}$$

Esto no es todavía TDOA, pero es el primer paso de acondicionamiento de señal en Python.

---

<a id="sec-5-2"></a>
### **[5.2 Eliminación de continua / centrado de señal](#indice-5-2)**

Antes de correlacionar, se resta la media de cada canal:

$$x_1[n] = s_1[n] - \mu_1$$

$$x_2[n] = s_2[n] - \mu_2$$

La idea es eliminar el offset DC del ADC para que la correlación dependa de la variación acústica y no del nivel medio.

---

<a id="sec-5-3"></a>
### **[5.3 Correlación cruzada](#indice-5-3)**

Después se calcula la correlación entre los dos canales:

$$R_{12}[k] = \sum_n x_1[n] \cdot x_2[n-k]$$

El máximo de esta función indica el retardo relativo entre los dos micrófonos:

$$k_{\max} = \arg\max_k R_{12}[k]$$

Ese $k_{\max}$ es el **lag entero** en muestras.

---

<a id="sec-5-4"></a>
### **[5.4 Refinamiento sub-muestra y conversión física](#indice-5-4)**

Después vienen las fórmulas siguientes del algoritmo:

$$\Delta = \frac{1}{2} \frac{R[k-1]-R[k+1]}{R[k-1]-2R[k]+R[k+1]}$$

$$k_{\mathrm{ref}} = k_{\max} + \Delta$$

y la conversión física:

$$\mathrm{TDOA} = \frac{k_{\mathrm{ref}}}{f_s}$$

$$x = \frac{c \cdot k_{\mathrm{ref}}}{d \cdot f_s}$$

$$\theta = \arcsin(x)$$

En resumen, las tres primeras fórmulas “de verdad” del algoritmo son: **centrado de señal**, **correlación cruzada** y **búsqueda del máximo de correlación**. La conversión ADC a voltios es previa, pero también aparece como primer paso operativo en la documentación.

---

<a id="sec-5-5"></a>
### **[5.5 Límite físico del lag, arcsin 1D y fusión 2D (`atan2`)](#indice-5-5)**

Sí. Para un **par de micrófonos** separado ($d = 10\,\mathrm{cm} = 0{,}1\,\mathrm{m}$), con ($f_s = 50\,\mathrm{kHz}$), el límite físico del lag viene dado por:

$$k_{\max} = \frac{d}{c}\, f_s$$

*(En este apartado, $k_{\max}$ es el **retardo máximo admisible en muestras** por la geometría del par; no debe confundirse con el índice del máximo de correlación $k_{\max} = \arg\max_k R_{12}[k]$ de la §5.3.)*

tomando ($c \approx 343\,\mathrm{m/s}$):

$$k_{\max} = \frac{0.1}{343} \cdot 50000$$

$$k_{\max} \approx 14{,}58\ \text{muestras}$$

Por tanto, el rango físico de lag sería aproximadamente:

$$-14{,}58 \le k \le +14{,}58$$

En muestras enteras, normalmente usarías:

$$k_{\text{max, int}} = 14$$

o, si quieres incluir margen:

$$k_{\text{max, int}} = 15$$

---

Para la conversión física usada en la hoja 28:

$$x = \frac{c \cdot k}{d \cdot f_s}$$

$$\theta = \arcsin(x)$$

El argumento del arco seno tiene que cumplir:

$$-1 \le x \le +1$$

Eso equivale exactamente a:

$$-\frac{d\, f_s}{c} \le k \le +\frac{d\, f_s}{c}$$

es decir:

$$-14{,}58 \le k \le +14{,}58$$

Con esa fórmula 1D, el ángulo no va de $0^\circ$ a $360^\circ$. Va solo de:

$$-90^\circ \le \theta \le +90^\circ$$

porque `arcsin()` solo devuelve ese rango.

Ejemplos:

| Lag ($k$) | $x = \dfrac{c\,k}{d\,f_s}$ | Ángulo 1D |
| ----------: | -------------------------: | ----------: |
| $-14{,}58$ | $-1$ | $-90^\circ$ |
| $-7{,}29$ | $-0{,}5$ | $-30^\circ$ |
| $0$ | $0$ | $0^\circ$ |
| $+7{,}29$ | $+0{,}5$ | $+30^\circ$ |
| $+14{,}58$ | $+1$ | $+90^\circ$ |

La clave es esta: **un solo par de micrófonos no puede resolver $0^\circ$–$360^\circ$**. Solo mide la proyección del frente de onda sobre el eje de ese par.

Para obtener $0^\circ$–$360^\circ$ necesitas dos ejes, como en tu array en cruz:

* eje X: `ADC1 - ADC3`
* eje Y: `ADC2 - ADC4`

Entonces calculas algo tipo:

$$s_x = \frac{c \cdot k_x}{d \cdot f_s}$$

$$s_y = \frac{c \cdot k_y}{d \cdot f_s}$$

y después:

$$\theta = \operatorname{atan2}(s_y, s_x)$$

Ahí sí puedes obtener:

$$0^\circ \ldots 360^\circ$$

o, según cómo lo normalices:

$$-180^\circ \ldots +180^\circ$$

Para ($d = 10\,\mathrm{cm}$) y ($f_s = 50\,\mathrm{kHz}$), los límites físicos serían:

$$k_x,\, k_y \in [-14{,}58,\, +14{,}58]$$

pero no cualquier combinación extrema es físicamente válida si interpretas $(s_x, s_y)$ como componentes de una dirección plana. En campo lejano ideal debería cumplirse aproximadamente:

$$s_x^2 + s_y^2 \le 1$$

Así que:

* ($k_x = +14{,}58$, $k_y = 0$) sería dirección sobre +X.
* ($k_x = 0$, $k_y = +14{,}58$) sería dirección sobre +Y.
* ($k_x = +10{,}31$, $k_y = +10{,}31$) sería aproximadamente $45^\circ$.
* ($k_x = +14{,}58$, $k_y = +14{,}58$) no sería físicamente coherente, porque daría una norma mayor que 1.

En resumen: para tu caso, el lag físico máximo por eje es aproximadamente **±14,6 muestras**. Para 1D eso equivale a **±90°**. Para $360^\circ$ necesitas fusionar dos pares ortogonales con `atan2`.

---

<a id="sec-5-6"></a>
### **[5.6 Retardo físico, lag muestral y desfase senoidal](#indice-5-6)**

Sí, es un follón porque estás mezclando **tres mundos distintos**:

1. **Retardo físico real** por distancia entre micrófonos.
2. **Lag en muestras** que calcula la correlación.
3. **Desfase de una senoide**, que además es periódico y puede ser ambiguo.

La forma simple de verlo para tus pruebas es esta:

Con:

$$d = 10\,\mathrm{cm}$$

$$f_s = 50\,\mathrm{kHz}$$

el sistema solo puede medir físicamente retardos entre:

$$-14{,}6\ \text{muestras} \quad \text{y} \quad +14{,}6\ \text{muestras}$$

Ese es el dato importante.

Luego, si tú usas una senoide de frecuencia ($f$), ese lag máximo se traduce a desfase así:

$$\phi_{\text{máx}} = 360^\circ \cdot \frac{14{,}6}{N_{\text{periodo}}}$$

donde:

$$N_{\text{periodo}} = \frac{f_s}{f}$$

Ejemplo fácil:

### Si usas 1 kHz

$$N_{\text{periodo}} = \frac{50000}{1000} = 50\ \text{muestras}$$

Entonces:

$$\phi_{\text{máx}} = 360^\circ \cdot \frac{14{,}6}{50}$$

$$\phi_{\text{máx}} \approx 105^\circ$$

Así que para una prueba con senoide de **1 kHz**, el rango físico completo de tu array equivale aproximadamente a:

$$-105^\circ \ldots +105^\circ$$

Eso ya es manejable.

Mi recomendación práctica:

| Frecuencia de prueba | Desfase máximo físico aprox. |
| -------------------: | ---------------------------: |
| 500 Hz | $\pm 52^\circ$ |
| 1 kHz | $\pm 105^\circ$ |
| 1.5 kHz | $\pm 157^\circ$ |
| 2 kHz | $\pm 210^\circ$ |

Pero para no liarte, usa **1 kHz** y prueba estos desfases:

| Desfase senoidal | Lag equivalente aprox. | Ángulo 1D aprox. |
| ---------------: | ---------------------: | ---------------: |
| $0^\circ$ | $0$ muestras | $0^\circ$ |
| $\pm 30^\circ$ | $\pm 4{,}17$ muestras | $\pm 16{,}6^\circ$ |
| $\pm 60^\circ$ | $\pm 8{,}33$ muestras | $\pm 34{,}8^\circ$ |
| $\pm 90^\circ$ | $\pm 12{,}5$ muestras | $\pm 59^\circ$ |
| $\pm 105^\circ$ | $\pm 14{,}6$ muestras | $\pm 90^\circ$ |

Quédate con esta regla:

**A 1 kHz y 50 kHz de muestreo, cada muestra son 7,2° de desfase eléctrico.**

$$1\ \text{muestra} = 7{,}2^\circ$$

Y el límite físico de 10 cm son unas **14,6 muestras**, o sea unos **105° de desfase** a 1 kHz.

---

<a id="sec-5-7"></a>
### **[5.7 Proyecciones $s_x$, $s_y$ y atan2 (no dos ángulos 1D)](#indice-5-7)**

Sí, pero con una corrección importante: **no conviene pensar que obtienes dos ángulos y luego los combinas**. Lo correcto es pensar que obtienes **dos componentes/proyecciones** de la dirección.

Con un array en cruz:

* Par X: micrófonos izquierda-derecha, por ejemplo `ADC1 - ADC3`
* Par Y: micrófonos abajo-arriba, por ejemplo `ADC2 - ADC4`

Cada par te da un lag:

$$k_x$$

$$k_y$$

Luego los normalizas:

$$s_x = \frac{c \cdot k_x}{d \cdot f_s}$$

$$s_y = \frac{c \cdot k_y}{d \cdot f_s}$$

Esos $s_x$ y $s_y$ son como las “sombras” o proyecciones de la dirección de llegada sobre cada eje.

Después el ángulo real 2D se calcula con:

$$\theta = \operatorname{atan2}(s_y, s_x)$$

Eso sí te da un ángulo completo:

$$0^\circ \ldots 360^\circ$$

o, según cómo lo representes:

$$-180^\circ \ldots +180^\circ$$

---

Ejemplo simple con ($d = 10\,\mathrm{cm}$), ($f_s = 50\,\mathrm{kHz}$):

Ya vimos que:

$$k_{\text{máx}} \approx 14{,}58$$

*(Aquí $k_{\text{máx}}$ es la cota de retardo en muestras del §5.5.)*

Entonces:

### Fuente desde +X

$$k_x = +14{,}58$$

$$k_y = 0$$

$$s_x = 1$$

$$s_y = 0$$

$$\theta = \operatorname{atan2}(0,\,1) = 0^\circ$$

---

### Fuente desde +Y

$$k_x = 0$$

$$k_y = +14{,}58$$

$$s_x = 0$$

$$s_y = 1$$

$$\theta = \operatorname{atan2}(1,\,0) = 90^\circ$$

---

### Fuente a 45°

$$s_x = \cos(45^\circ) = 0{,}707$$

$$s_y = \sin(45^\circ) = 0{,}707$$

Por tanto:

$$k_x = 14{,}58 \cdot 0{,}707 \approx 10{,}31$$

$$k_y = 14{,}58 \cdot 0{,}707 \approx 10{,}31$$

$$\theta = \operatorname{atan2}(0{,}707,\, 0{,}707) = 45^\circ$$

---

### Fuente a 180°

$$k_x = -14{,}58$$

$$k_y = 0$$

$$s_x = -1$$

$$s_y = 0$$

$$\theta = \operatorname{atan2}(0,\,-1) = 180^\circ$$

---

La idea clave:

$$k_x = k_{\text{máx}}\cos(\theta)$$

$$k_y = k_{\text{máx}}\sin(\theta)$$

y al revés:

$$\theta = \operatorname{atan2}(k_y,\, k_x)$$

si ambos pares tienen la misma distancia ($d$) y la misma frecuencia de muestreo.

Así que sí: haces lo mismo con el otro par, pero **no para obtener dos ángulos 1D**, sino para obtener dos lags/proyecciones. Con esas dos proyecciones calculas el ángulo real con `atan2`.

---

<a id="sec-5-8"></a>
### **[5.8 Lag entero, límite físico y arcsin (Excel / ASENO)](#indice-5-8)**

Te salen bien los cálculos. Lo que pasa es que **el lag entero no llega exactamente a ±90°** porque tu límite físico no es un número entero.

Con tus datos:

$$d = 0{,}10\,\mathrm{m}$$

$$f_s = 50000\,\mathrm{Hz}$$

$$c = 343\,\mathrm{m/s}$$

el lag máximo físico es:

$$k_{\text{máx}} = \frac{d\, f_s}{c}$$

$$k_{\text{máx}} = \frac{0{,}10 \cdot 50000}{343} = 14{,}577$$

Es decir:

$$k_{\text{máx}} \approx 14{,}58$$

Por eso:

* con ($k = 14$), todavía no estás en ($+90^\circ$)
* con ($k = 15$), te pasas del límite físico y Excel da `#¡NUM!`

Tu tabla muestra justo eso:

$$x = \frac{c\, k}{d\, f_s}$$

Para ($k = 14$):

$$x = \frac{343 \cdot 14}{0{,}1 \cdot 50000} = 0{,}9604$$

$$\theta = \arcsin(0{,}9604) = 73{,}82^\circ$$

Correcto.

Para ($k = 15$):

$$x = \frac{343 \cdot 15}{0{,}1 \cdot 50000} = 1{,}029$$

Como ($x > 1$), `ASENO()` no puede calcularlo. Por eso sale `#¡NUM!`.

El valor que daría exactamente ($+90^\circ$) no es ($k = 15$), sino:

$$k = 14{,}577$$

Y para ($-90^\circ$):

$$k = -14{,}577$$

Por tanto, la tabla correcta no va a tener exactamente $\pm 90^\circ$ si usas solo lags enteros. Tendrías:

| Lag | Ángulo |
| --: | -----: |
| $-14$ | $-73{,}82^\circ$ |
| $-14{,}577$ | $-90^\circ$ |
| $0$ | $0^\circ$ |
| $+14$ | $+73{,}82^\circ$ |
| $+14{,}577$ | $+90^\circ$ |

Esto además explica por qué el **refinamiento sub-sample** es importante. Si la correlación te da:

$$k_{\mathrm{ref}} = 14{,}58$$

entonces sí puedes llegar a:

$$\theta \approx 90^\circ$$

pero si solo aceptas enteros, el último valor válido antes de saturar es ($k = 14$), que corresponde a unos ($73{,}8^\circ$).

En Excel, para evitar el error `#¡NUM!`, puedes saturar ($x$) antes de aplicar `ASENO`:

```excel
=GRADOS(ASENO(MAX(-1;MIN(1;E2))))
```

donde `E2` es tu columna `x`.

Pero ojo: eso oculta que ($k = 15$) es físicamente inválido. Para análisis técnico yo pondría otra columna de validez:

```excel
=SI(ABS(E2)>1;"INVALIDO";GRADOS(ASENO(E2)))
```

La conclusión: tu tabla está bien. El límite real no es $\pm 15$ muestras, sino $\pm 14{,}58$ muestras. Por eso con lags enteros saltas de $\pm 73{,}8^\circ$ directamente a inválido.

---

<a id="sec-5-9"></a>
### **[5.9 θ(k) no lineal, sensibilidad dθ/dk y cruz 2D](#indice-5-9)**

Exacto. **El ángulo no varía linealmente con ($k$)**, porque la conversión usa un arco seno:

$$\theta = \arcsin\left(\frac{c\,k}{d\, f_s}\right)$$

Si definimos:

$$k_{\text{máx}} = \frac{d\, f_s}{c}$$

entonces:

$$\theta = \arcsin\left(\frac{k}{k_{\text{máx}}}\right)$$

En tu caso:

$$k_{\text{máx}} = 14{,}577$$

Por tanto:

$$\theta = \arcsin\left(\frac{k}{14{,}577}\right)$$

La consecuencia es justo lo que has visto: **cada muestra no equivale siempre al mismo número de grados**.

Cerca de ($k = 0$), la relación es casi lineal. Por ejemplo:

| Paso de lag | Cambio angular aprox. |
| ----------: | --------------------: |
| $0 \to 1$ | $3{,}93^\circ$ |
| $1 \to 2$ | $3{,}96^\circ$ |
| $2 \to 3$ | $3{,}99^\circ$ |
| $3 \to 4$ | $4{,}05^\circ$ |

Pero cerca del límite físico, la curva se dispara:

| Paso de lag | Cambio angular aprox. |
| ----------: | --------------------: |
| $10 \to 11$ | $5{,}68^\circ$ |
| $11 \to 12$ | $6{,}42^\circ$ |
| $12 \to 13$ | $7{,}69^\circ$ |
| $13 \to 14$ | $10{,}72^\circ$ |
| $14 \to 14{,}58$ | $16{,}18^\circ$ |

Así que sí: **la resolución angular empeora cerca de $\pm 90^\circ$** si tu resolución de lag es fija.

Dicho de otra forma: un error pequeño en lag produce poco error angular cerca de $0^\circ$, pero produce mucho error angular cuando estás cerca de los extremos.

La sensibilidad viene de la derivada:

$$\frac{\mathrm{d}\theta}{\mathrm{d}k} = \frac{1}{k_{\text{máx}}\,\sqrt{1 - \left(\frac{k}{k_{\text{máx}}}\right)^2}}$$

Cuando ($k$) se acerca a ($k_{\text{máx}}$), el denominador se hace muy pequeño y la sensibilidad tiende a infinito.

Interpretación práctica para tu sistema:

* Cerca de $0^\circ$ tienes buena resolución angular.
* Cerca de $\pm 90^\circ$ la estimación angular es mucho más delicada.
* Por eso el refinamiento sub-sample ayuda mucho.
* Y por eso, para 2D, conviene usar los dos ejes y `atan2`, no confiar demasiado en un único par cuando está cerca de su saturación física.

En el array en cruz, cuando un eje está cerca de saturación, el otro normalmente está cerca de cero. La combinación 2D ayuda a estabilizar la dirección global.

---

<a id="sec-5-10"></a>
### **[5.10 Geometría resumida, causas prácticas y validación por capas](#indice-5-10)**

Eso es exactamente lo bueno que está pasando ahora: al rehacer las cuentas tú mismo estás separando lo que antes estaba todo mezclado en “el algoritmo”.

Y la idea de “solo falta un milagro” la matizaría bastante: no falta un milagro, falta **domar las condiciones de ensayo**.

Ahora mismo ya tienes entendidas varias piezas críticas:

$$k_{\text{máx}} = \frac{d\, f_s}{c}$$

$$x = \frac{k}{k_{\text{máx}}}$$

$$\theta = \arcsin(x)$$

y para 2D:

$$s_x = \frac{k_x}{k_{\text{máx}}}$$

$$s_y = \frac{k_y}{k_{\text{máx}}}$$

$$\theta = \operatorname{atan2}(s_y,\, s_x)$$

Eso ya es el corazón geométrico del sistema.

Lo que puede estar fallando no tiene por qué ser “la teoría”, sino cosas más terrenales:

* signos de los pares;
* correspondencia real ADC ↔ micrófono físico;
* orientación real de la caja;
* inversión de fase por la cadena analógica;
* señales senoidales demasiado ambiguas para correlación;
* reflexiones de la mesa/caja/sala;
* pico de correlación plano;
* nivel de señal bajo o saturado;
* filtros analógicos introduciendo fase distinta entre canales;
* error al interpretar grados 1D como dirección 2D.

Yo lo plantearía así: si con una tabla Excel ya ves que ($k = 14$) no significa $90^\circ$ sino $73{,}8^\circ$, acabas de encontrar una fuente típica de confusión que puede hacer parecer que “no funciona” aunque sí esté haciendo algo coherente.

Para avanzar sin volverte loco, yo haría una validación por capas:

Primero, **validación matemática pura**: meter lags artificiales conocidos y comprobar que la conversión da lo esperado.

Después, **validación con senoidales sintéticas**: dos señales generadas en Python con desfase conocido y ver si la correlación recupera el lag.

Luego, **validación eléctrica/DAC**: señales desfasadas generadas hacia la placa, sin acústica.

Y solo al final, **validación acústica real** con micrófonos, caja, sala y fuente sonora.

El “milagro” suele aparecer cuando dejas de pedirle al sistema completo que funcione de golpe y empiezas a obligar a cada bloque a demostrar que no miente.

---

<a id="sec-5-11"></a>
### **[5.11 50 kHz vs 100 kHz: lag y resolución angular (10 cm)](#indice-5-11)**

Sí, exactamente. Al subir de **50 kHz a 100 kHz**, duplicas el número de muestras disponibles para representar el mismo retardo físico.

Con ($d = 0{,}1\,\mathrm{m}$) y ($c = 343\,\mathrm{m/s}$):

$$\mathrm{TDOA}_{\max} = \frac{d}{c}$$

$$\mathrm{TDOA}_{\max} = \frac{0{,}1}{343} = 291{,}5\,\mu\mathrm{s}$$

Ese tiempo físico no cambia. Lo que cambia es cuántas muestras caben dentro.

A **50 kHz**:

$$k_{\text{máx}} = 291{,}5\,\mu\mathrm{s} \cdot 50000 = 14{,}58$$

A **100 kHz**:

$$k_{\text{máx}} = 291{,}5\,\mu\mathrm{s} \cdot 100000 = 29{,}15$$

Así que pasas de tener un rango físico de:

$$-14{,}58 \ldots +14{,}58$$

a:

$$-29{,}15 \ldots +29{,}15$$

Y eso mejora mucho la resolución angular, porque cada muestra representa menos tiempo:

$$T_s = \frac{1}{f_s}$$

A 50 kHz:

$$T_s = 20\,\mu\mathrm{s}$$

A 100 kHz:

$$T_s = 10\,\mu\mathrm{s}$$

O sea, con 100 kHz un error de 1 muestra equivale a la mitad de error temporal que antes.

Cerca de $0^\circ$, la resolución angular aproximada por muestra es:

$$\Delta\theta \approx \arcsin\left(\frac{1}{k_{\text{máx}}}\right)$$

A 50 kHz:

$$\Delta\theta \approx \arcsin\left(\frac{1}{14{,}58}\right) \approx 3{,}93^\circ$$

A 100 kHz:

$$\Delta\theta \approx \arcsin\left(\frac{1}{29{,}15}\right) \approx 1{,}97^\circ$$

Así que sí: **duplicar ($f_s$) prácticamente duplica la resolución angular en la zona central**.

Pero hay un matiz importante: esto mejora la **resolución geométrica por muestra**, no necesariamente la precisión real del sistema. La precisión final también depende de:

* calidad del pico de correlación,
* SNR,
* ancho de banda de la señal,
* fase de los filtros analógicos,
* sincronía ADC,
* reflexiones acústicas,
* si usas lag entero o sub-sample.

Aun así, desde el punto de vista matemático, tu observación es totalmente correcta: **100 kHz es mucho más cómodo que 50 kHz para TDOA con 10 cm de separación**.

---

<a id="sec-5-12"></a>
### **[5.12 Ejes principales (1–3, 2–4) y pares diagonales opcionales](#indice-5-12)**

Sí: **para la estimación 2D básica con TDOA por correlación se usan los dos ejes principales**.

En tu geometría en cruz/cuadrado, lo natural es usar:

$$X = \text{ADC1} - \text{ADC3}$$

$$Y = \text{ADC2} - \text{ADC4}$$

Es decir:

* eje X: micrófono de $0^\circ$ contra micrófono de $180^\circ$;
* eje Y: micrófono de $90^\circ$ contra micrófono de $270^\circ$.

Cada eje te da un lag:

$$k_x$$

$$k_y$$

Luego normalizas cada lag respecto al máximo físico:

$$k_{\text{máx}} = \frac{d\, f_s}{c}$$

$$s_x = \frac{k_x}{k_{\text{máx}}}$$

$$s_y = \frac{k_y}{k_{\text{máx}}}$$

y finalmente:

$$\theta = \operatorname{atan2}(s_y,\, s_x)$$

Eso te da el ángulo 2D.

Los pares diagonales, por ejemplo `ADC1-ADC2`, `ADC1-ADC4`, `ADC2-ADC3`, `ADC3-ADC4`, **no son necesarios para la estimación básica 2D**, pero pueden servir para:

* comprobar coherencia;
* detectar errores;
* mejorar robustez;
* hacer una estimación por mínimos cuadrados usando más pares;
* rechazar medidas si los pares diagonales contradicen los ejes principales.

Pero para empezar, la versión clara es:

$$\text{ADC1} - \text{ADC3} \;\Rightarrow\; k_x$$

$$\text{ADC2} - \text{ADC4} \;\Rightarrow\; k_y$$

$$\theta = \operatorname{atan2}(k_y,\, k_x)$$

Siempre con cuidado con el signo, porque según cómo definas el orden de cada resta/correlación puede que tengas que invertir ($k_x$), ($k_y$), o sumar una rotación fija al ángulo final.

---

<a id="sec-5-13"></a>
### **[5.13 Tres orígenes: hoja 28, TDOA 1D y array en cruz 2D](#indice-5-13)**

De tres sitios, mezclados:

1. **De la hoja 28 que acabamos de leer** ([documentación de las pestañas DOA](./28_Python_DOA_Tab.md))

   Ahí está documentado el pipeline inicial de `tab_DOA_v1.py` a `tab_DOA_v4.py`: correlación cruzada, lag entero, refinamiento parabólico, conversión a TDOA y conversión geométrica a ángulo. En concreto, la hoja 28 incluye estas fórmulas:

   $$\mathrm{TDOA} = \frac{\tau_{\mathrm{ref}}}{f_s}$$

   $$x = \frac{c \cdot \tau_{\mathrm{ref}}}{d \cdot f_s}$$

   $$\theta = \arcsin(x)$$

   y también el límite físico:

   $$k_{\text{máx}} = \left\lfloor \frac{d}{c}\, f_s \right\rfloor$$

   *(En la práctica, esta cota en muestras enteras convive con el valor físico continuo $k_{\text{máx}} = d\,f_s/c$ del apartado 2.)*

2. **De la geometría básica de TDOA**

   Para un par de micrófonos, el retardo máximo ocurre cuando la onda llega alineada con el eje del par. Por eso:

   $$\mathrm{TDOA}_{\max} = \frac{d}{c}$$

   y en muestras:

   $$k_{\text{máx}} = \frac{d\, f_s}{c}$$

   La relación 1D sale de:

   $$\Delta t = \frac{d}{c}\sin(\theta)$$

   pasando a muestras:

   $$k = f_s\,\Delta t$$

   de ahí:

   $$k = \frac{d\, f_s}{c}\sin(\theta)$$

   y despejando:

   $$\theta = \arcsin\left(\frac{c\, k}{d\, f_s}\right)$$

3. **De la geometría 2D del array en cruz que hemos estado usando en este proyecto**

   Para obtener dirección completa en plano necesitas dos proyecciones ortogonales. En tu caso lo hemos definido muchas veces como:

   $$X = \text{ADC1} - \text{ADC3}$$

   $$Y = \text{ADC2} - \text{ADC4}$$

   Cada eje da un lag. Esos lags se normalizan:

   $$s_x = \frac{k_x}{k_{\text{máx}}}$$

   $$s_y = \frac{k_y}{k_{\text{máx}}}$$

   y el ángulo 2D se calcula con:

   $$\theta = \operatorname{atan2}(s_y,\, s_x)$$

   Esto último no estaba desarrollado en detalle en la parte de la hoja 28 que hemos mirado, porque la hoja 28 documenta primero las versiones 1D. Viene de la geometría 2D de tu disposición de micrófonos y de la forma en que hemos definido tu array en conversaciones anteriores: `ADC1=0°`, `ADC2=90°`, `ADC3=180°`, `ADC4=270°`.

Dicho de forma muy simple:
**la hoja 28 te da la conversión 1D lag→ángulo; la geometría del array en cruz convierte dos lags 1D en un ángulo 2D mediante `atan2`.**

---

<a id="sec-5-14"></a>
### **[5.14 Tabla de referencia: k, x y ángulo (10 cm, 50 kHz, 1 kHz)](#indice-5-14)**

Tabla alineada con la hoja de cálculo de validación: $c = 343\,\mathrm{m/s}$, $d = 0{,}1\,\mathrm{m}$, $f_s = 50\,\mathrm{kHz}$, tono de prueba $1\,\mathrm{kHz}$ ($360^\circ$ por periodo $\Rightarrow$ $7{,}2^\circ$ por muestra).

$$k_{\text{máx}} = \frac{d\, f_s}{c} \approx 14{,}577\ \text{muestras}$$

Columna **Desfase (1 kHz)**: rango aproximado de fase eléctrica en grados asociado a ese lag ($k \cdot 7{,}2^\circ \pm 3{,}6^\circ$, bordes redondeados).

$$x = \frac{c\, k}{d\, f_s}, \qquad \theta = \arcsin(x)\ \text{(en grados)}$$

| Desfase aprox. (1 kHz) | $k$ | $x$ | $\theta$ (°) |
| ---------------------- | --: | ----: | -----------: |
| (−108)–(−101) | $-14{,}5$ | $-0{,}995$ | $-84{,}10$ |
| (−104)–(−97) | $-14$ | $-0{,}960$ | $-73{,}82$ |
| (−97)–(−90) | $-13$ | $-0{,}892$ | $-63{,}10$ |
| (−90)–(−83) | $-12$ | $-0{,}823$ | $-55{,}41$ |
| (−83)–(−76) | $-11$ | $-0{,}755$ | $-48{,}99$ |
| (−76)–(−68) | $-10$ | $-0{,}686$ | $-43{,}31$ |
| (−68)–(−61) | $-9$ | $-0{,}617$ | $-38{,}13$ |
| (−61)–(−54) | $-8$ | $-0{,}549$ | $-33{,}28$ |
| (−54)–(−47) | $-7$ | $-0{,}480$ | $-28{,}70$ |
| (−47)–(−40) | $-6$ | $-0{,}412$ | $-24{,}31$ |
| (−40)–(−32) | $-5$ | $-0{,}343$ | $-20{,}06$ |
| (−32)–(−25) | $-4$ | $-0{,}274$ | $-15{,}93$ |
| (−25)–(−18) | $-3$ | $-0{,}206$ | $-11{,}88$ |
| (−18)–(−11) | $-2$ | $-0{,}137$ | $-7{,}89$ |
| (−11)–(−4) | $-1$ | $-0{,}069$ | $-3{,}93$ |
| (−4)–(4) | $0$ | $0{,}000$ | $0{,}00$ |
| (4)–(11) | $1$ | $0{,}069$ | $3{,}93$ |
| (11)–(18) | $2$ | $0{,}137$ | $7{,}89$ |
| (18)–(25) | $3$ | $0{,}206$ | $11{,}88$ |
| (25)–(32) | $4$ | $0{,}274$ | $15{,}93$ |
| (32)–(40) | $5$ | $0{,}343$ | $20{,}06$ |
| (40)–(47) | $6$ | $0{,}412$ | $24{,}31$ |
| (47)–(54) | $7$ | $0{,}480$ | $28{,}70$ |
| (54)–(61) | $8$ | $0{,}549$ | $33{,}28$ |
| (61)–(68) | $9$ | $0{,}617$ | $38{,}13$ |
| (68)–(76) | $10$ | $0{,}686$ | $43{,}31$ |
| (76)–(83) | $11$ | $0{,}755$ | $48{,}99$ |
| (83)–(90) | $12$ | $0{,}823$ | $55{,}41$ |
| (90)–(97) | $13$ | $0{,}892$ | $63{,}10$ |
| (97)–(104) | $14$ | $0{,}960$ | $73{,}82$ |
| (101)–(108) | $14{,}5$ | $0{,}995$ | $84{,}10$ |

Los extremos $\pm 14{,}5$ muestran el retardo casi al límite físico; el ángulo no llega a $\pm 90^\circ$ porque $k_{\text{máx}}$ no es entero (véase §5.8).

---

<a id="sec-5-15"></a>
### **[5.15 Tabla 2D: ángulo real → lags enteros → ángulo reconstruido](#indice-5-15)**

Referencia para un array en cruz con separación $d = 0{,}1\,\mathrm{m}$, $f_s = 50\,\mathrm{kHz}$, $c = 343\,\mathrm{m/s}$ y

$$k_{\text{máx}} = \frac{d\, f_s}{c} \approx 14{,}577\ \text{muestras}.$$

Para cada ángulo real $\theta$ (paso $5^\circ$): $s_x = \cos\theta$, $s_y = \sin\theta$; lags teóricos $k_x = k_{\text{máx}}\, s_x$, $k_y = k_{\text{máx}}\, s_y$; **lags enteros** por redondeo al entero más cercano (`REDONDEAR` / `round`); reconstrucción

$$\theta_{\mathrm{rec}} = \operatorname{atan2}(k_y^{\mathrm{int}},\, k_x^{\mathrm{int}})$$

en grados; columna **θ rec 0…360** es la misma dirección expresada en $[0^\circ,\,360^\circ)$. El **err** es la diferencia angular mínima entre $\theta_{\mathrm{rec}}$ y $\theta$ real (en $(-180^\circ,\,180^\circ]$), de modo que coincidencias como $270^\circ \equiv -90^\circ$ dan error nulo.

En múltiplos de $45^\circ$ el error es **0**; el error absoluto máximo de esta tabla es **≈ 2,09°** (discretización de lags).

| θ real (°) | s_x=cos θ | s_y=sin θ | k_x | k_y | k_x int | k_y int | θ rec (−180…180) | θ rec 0…360 | err (°) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 1,0000 | 0,0000 | 14,58 | 0,00 | 15 | 0 | 0,00 | 0,00 | 0,00 |
| 5 | 0,9962 | 0,0872 | 14,52 | 1,27 | 15 | 1 | 3,81 | 3,81 | -1,19 |
| 10 | 0,9848 | 0,1736 | 14,36 | 2,53 | 14 | 3 | 12,09 | 12,09 | 2,09 |
| 15 | 0,9659 | 0,2588 | 14,08 | 3,77 | 14 | 4 | 15,95 | 15,95 | 0,95 |
| 20 | 0,9397 | 0,3420 | 13,70 | 4,99 | 14 | 5 | 19,65 | 19,65 | -0,35 |
| 25 | 0,9063 | 0,4226 | 13,21 | 6,16 | 13 | 6 | 24,78 | 24,78 | -0,22 |
| 30 | 0,8660 | 0,5000 | 12,62 | 7,29 | 13 | 7 | 28,30 | 28,30 | -1,70 |
| 35 | 0,8192 | 0,5736 | 11,94 | 8,36 | 12 | 8 | 33,69 | 33,69 | -1,31 |
| 40 | 0,7660 | 0,6428 | 11,17 | 9,37 | 11 | 9 | 39,29 | 39,29 | -0,71 |
| 45 | 0,7071 | 0,7071 | 10,31 | 10,31 | 10 | 10 | 45,00 | 45,00 | 0,00 |
| 50 | 0,6428 | 0,7660 | 9,37 | 11,17 | 9 | 11 | 50,71 | 50,71 | 0,71 |
| 55 | 0,5736 | 0,8192 | 8,36 | 11,94 | 8 | 12 | 56,31 | 56,31 | 1,31 |
| 60 | 0,5000 | 0,8660 | 7,29 | 12,62 | 7 | 13 | 61,70 | 61,70 | 1,70 |
| 65 | 0,4226 | 0,9063 | 6,16 | 13,21 | 6 | 13 | 65,22 | 65,22 | 0,22 |
| 70 | 0,3420 | 0,9397 | 4,99 | 13,70 | 5 | 14 | 70,35 | 70,35 | 0,35 |
| 75 | 0,2588 | 0,9659 | 3,77 | 14,08 | 4 | 14 | 74,05 | 74,05 | -0,95 |
| 80 | 0,1736 | 0,9848 | 2,53 | 14,36 | 3 | 14 | 77,91 | 77,91 | -2,09 |
| 85 | 0,0872 | 0,9962 | 1,27 | 14,52 | 1 | 15 | 86,19 | 86,19 | 1,19 |
| 90 | 0,0000 | 1,0000 | 0,00 | 14,58 | 0 | 15 | 90,00 | 90,00 | 0,00 |
| 95 | -0,0872 | 0,9962 | -1,27 | 14,52 | -1 | 15 | 93,81 | 93,81 | -1,19 |
| 100 | -0,1736 | 0,9848 | -2,53 | 14,36 | -3 | 14 | 102,09 | 102,09 | 2,09 |
| 105 | -0,2588 | 0,9659 | -3,77 | 14,08 | -4 | 14 | 105,95 | 105,95 | 0,95 |
| 110 | -0,3420 | 0,9397 | -4,99 | 13,70 | -5 | 14 | 109,65 | 109,65 | -0,35 |
| 115 | -0,4226 | 0,9063 | -6,16 | 13,21 | -6 | 13 | 114,78 | 114,78 | -0,22 |
| 120 | -0,5000 | 0,8660 | -7,29 | 12,62 | -7 | 13 | 118,30 | 118,30 | -1,70 |
| 125 | -0,5736 | 0,8192 | -8,36 | 11,94 | -8 | 12 | 123,69 | 123,69 | -1,31 |
| 130 | -0,6428 | 0,7660 | -9,37 | 11,17 | -9 | 11 | 129,29 | 129,29 | -0,71 |
| 135 | -0,7071 | 0,7071 | -10,31 | 10,31 | -10 | 10 | 135,00 | 135,00 | 0,00 |
| 140 | -0,7660 | 0,6428 | -11,17 | 9,37 | -11 | 9 | 140,71 | 140,71 | 0,71 |
| 145 | -0,8192 | 0,5736 | -11,94 | 8,36 | -12 | 8 | 146,31 | 146,31 | 1,31 |
| 150 | -0,8660 | 0,5000 | -12,62 | 7,29 | -13 | 7 | 151,70 | 151,70 | 1,70 |
| 155 | -0,9063 | 0,4226 | -13,21 | 6,16 | -13 | 6 | 155,22 | 155,22 | 0,22 |
| 160 | -0,9397 | 0,3420 | -13,70 | 4,99 | -14 | 5 | 160,35 | 160,35 | 0,35 |
| 165 | -0,9659 | 0,2588 | -14,08 | 3,77 | -14 | 4 | 164,05 | 164,05 | -0,95 |
| 170 | -0,9848 | 0,1736 | -14,36 | 2,53 | -14 | 3 | 167,91 | 167,91 | -2,09 |
| 175 | -0,9962 | 0,0872 | -14,52 | 1,27 | -15 | 1 | 176,19 | 176,19 | 1,19 |
| 180 | -1,0000 | 0,0000 | -14,58 | 0,00 | -15 | 0 | 180,00 | 180,00 | 0,00 |
| 185 | -0,9962 | -0,0872 | -14,52 | -1,27 | -15 | -1 | -176,19 | 183,81 | -1,19 |
| 190 | -0,9848 | -0,1736 | -14,36 | -2,53 | -14 | -3 | -167,91 | 192,09 | 2,09 |
| 195 | -0,9659 | -0,2588 | -14,08 | -3,77 | -14 | -4 | -164,05 | 195,95 | 0,95 |
| 200 | -0,9397 | -0,3420 | -13,70 | -4,99 | -14 | -5 | -160,35 | 199,65 | -0,35 |
| 205 | -0,9063 | -0,4226 | -13,21 | -6,16 | -13 | -6 | -155,22 | 204,78 | -0,22 |
| 210 | -0,8660 | -0,5000 | -12,62 | -7,29 | -13 | -7 | -151,70 | 208,30 | -1,70 |
| 215 | -0,8192 | -0,5736 | -11,94 | -8,36 | -12 | -8 | -146,31 | 213,69 | -1,31 |
| 220 | -0,7660 | -0,6428 | -11,17 | -9,37 | -11 | -9 | -140,71 | 219,29 | -0,71 |
| 225 | -0,7071 | -0,7071 | -10,31 | -10,31 | -10 | -10 | -135,00 | 225,00 | 0,00 |
| 230 | -0,6428 | -0,7660 | -9,37 | -11,17 | -9 | -11 | -129,29 | 230,71 | 0,71 |
| 235 | -0,5736 | -0,8192 | -8,36 | -11,94 | -8 | -12 | -123,69 | 236,31 | 1,31 |
| 240 | -0,5000 | -0,8660 | -7,29 | -12,62 | -7 | -13 | -118,30 | 241,70 | 1,70 |
| 245 | -0,4226 | -0,9063 | -6,16 | -13,21 | -6 | -13 | -114,78 | 245,22 | 0,22 |
| 250 | -0,3420 | -0,9397 | -4,99 | -13,70 | -5 | -14 | -109,65 | 250,35 | 0,35 |
| 255 | -0,2588 | -0,9659 | -3,77 | -14,08 | -4 | -14 | -105,95 | 254,05 | -0,95 |
| 260 | -0,1736 | -0,9848 | -2,53 | -14,36 | -3 | -14 | -102,09 | 257,91 | -2,09 |
| 265 | -0,0872 | -0,9962 | -1,27 | -14,52 | -1 | -15 | -93,81 | 266,19 | 1,19 |
| 270 | -0,0000 | -1,0000 | -0,00 | -14,58 | 0 | -15 | -90,00 | 270,00 | 0,00 |
| 275 | 0,0872 | -0,9962 | 1,27 | -14,52 | 1 | -15 | -86,19 | 273,81 | -1,19 |
| 280 | 0,1736 | -0,9848 | 2,53 | -14,36 | 3 | -14 | -77,91 | 282,09 | 2,09 |
| 285 | 0,2588 | -0,9659 | 3,77 | -14,08 | 4 | -14 | -74,05 | 285,95 | 0,95 |
| 290 | 0,3420 | -0,9397 | 4,99 | -13,70 | 5 | -14 | -70,35 | 289,65 | -0,35 |
| 295 | 0,4226 | -0,9063 | 6,16 | -13,21 | 6 | -13 | -65,22 | 294,78 | -0,22 |
| 300 | 0,5000 | -0,8660 | 7,29 | -12,62 | 7 | -13 | -61,70 | 298,30 | -1,70 |
| 305 | 0,5736 | -0,8192 | 8,36 | -11,94 | 8 | -12 | -56,31 | 303,69 | -1,31 |
| 310 | 0,6428 | -0,7660 | 9,37 | -11,17 | 9 | -11 | -50,71 | 309,29 | -0,71 |
| 315 | 0,7071 | -0,7071 | 10,31 | -10,31 | 10 | -10 | -45,00 | 315,00 | 0,00 |
| 320 | 0,7660 | -0,6428 | 11,17 | -9,37 | 11 | -9 | -39,29 | 320,71 | 0,71 |
| 325 | 0,8192 | -0,5736 | 11,94 | -8,36 | 12 | -8 | -33,69 | 326,31 | 1,31 |
| 330 | 0,8660 | -0,5000 | 12,62 | -7,29 | 13 | -7 | -28,30 | 331,70 | 1,70 |
| 335 | 0,9063 | -0,4226 | 13,21 | -6,16 | 13 | -6 | -24,78 | 335,22 | 0,22 |
| 340 | 0,9397 | -0,3420 | 13,70 | -4,99 | 14 | -5 | -19,65 | 340,35 | 0,35 |
| 345 | 0,9659 | -0,2588 | 14,08 | -3,77 | 14 | -4 | -15,95 | 344,05 | -0,95 |
| 350 | 0,9848 | -0,1736 | 14,36 | -2,53 | 14 | -3 | -12,09 | 347,91 | -2,09 |
| 355 | 0,9962 | -0,0872 | 14,52 | -1,27 | 15 | -1 | -3,81 | 356,19 | 1,19 |

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 11/05/2026
*   **Módulo:** Algoritmos de Localización (DOA/TDOA)
*   **Estado:** Formateado según metodología
