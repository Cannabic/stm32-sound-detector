<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [28 - Algoritmo DOA (variante 1)](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estado actual de la pestaña DOA](#sec-1)
<a id="indice-1-1"></a> [1.1 Versión actual: `tab_DOA_v3.py`](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Versiones históricas en `PySensor2/tabs`](#sec-2)
<a id="indice-2-1"></a> [2.1 DOA 1D Base por Pares](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 DOA 1D con Restricción Física](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 DOA 1D con Rechazo de Pico Plano](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 `tab_DOA4.py`](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 `tab_DOA5.py`](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 `tab_DOA6.py`](#sec-2-6)<br>
<a id="indice-2-7"></a> [2.7 `tab_DOA7.py`](#sec-2-7)<br>
<a id="indice-2-8"></a> [2.8 `tab_DOA8.py`](#sec-2-8)<br>
<a id="indice-2-9"></a> [2.9 `tab_DOA9.py`](#sec-2-9)<br>
<a id="indice-2-10"></a> [2.10 `tab_DOA10.py`](#sec-2-10)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Estado actual de la pestaña DOA](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 Versión actual: `PySensor2/tabs/tab_DOA_v3.py`](#indice-1-1)**

Pendiente de completar.

<a id="sec-2"></a>
## **[2. Versiones históricas en `PySensor2/tabs`](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 DOA 1D Base por Pares](#indice-2-1)**

Archivo: [tab_DOA_v1.py](../../PySensor2/tabs/tab_DOA_v1.py)

La primera versión de la pestaña DOA introduce un flujo operativo sencillo orientado a estimar un ángulo a partir de la correlación temporal entre dos canales ADC seleccionados por el usuario. En esta etapa, la pestaña no utiliza todavía un comando específico de localización acústica ni delega lógica de evento en firmware. En su lugar, reutiliza el comando `ADC_XCORR_STATS`, recibe bloques ADC crudos y realiza en Python todo el cálculo del retardo y del ángulo.

Desde el punto de vista funcional, esta versión trabaja en modo **1D por par seleccionado**. El usuario puede elegir cualquiera de los seis pares posibles entre `CH1..CH4`, fijar la distancia `d` entre micrófonos y lanzar una adquisición periódica mediante `QTimer`. Cada vez que llega una trama completa, la pestaña extrae los buffers de los canales elegidos, los convierte a voltios y calcula la correlación cruzada clásica con `np.correlate`.

Sobre esa correlación, la pestaña obtiene primero un **lag entero** y después aplica un **refinamiento parabólico sub-sample** para mejorar la resolución temporal. A partir del retardo refinado, convierte el TDOA en un ángulo usando la relación geométrica básica del problema. Si el resultado cae fuera del rango físicamente posible, la medida se marca como inválida. Si es válida, se aplica un pequeño filtro IIR para suavizar la lectura mostrada en pantalla.

La operativa de esta primera versión está claramente enfocada a una fase inicial de experimentación. Además, el botón `Clear console` no solo vacía la consola: también detiene la adquisición si estaba activa, reinicia `theta_filt`, limpia el buffer serie pendiente y devuelve el estado visual de la pestaña a `Ready`, aunque no re-habilita explícitamente el selector de par.

- no hay todavía fusión 2D entre ejes ortogonales,
- no existe gating por PSR ni rechazo de picos dudosos,
- no se usa GCC-PHAT,
- no hay detección de evento acústico en firmware.

En consecuencia, el alcance algorítmico de `tab_DOA_v1.py` es el de un **estimador DOA básico por pares**, útil para validar geometría, signo del retardo, conversión a ángulo y comportamiento general del pipeline TDOA antes de introducir filtros de calidad y estimación bidimensional.

#### Pipeline operativo y matemático de `tab_DOA_v1.py`

La lógica interna de esta primera versión puede entenderse como una cadena secuencial de pasos simples, todos ejecutados en el host Python:

1. **Envío del comando `ADC_XCORR_STATS`:** la pestaña no calcula nada en firmware; simplemente solicita de forma periódica una trama ADC mediante el mismo comando usado por la pestaña de correlación cruzada.

   Implementación en código: [tab_DOA_v1.py:254](../../PySensor2/tabs/tab_DOA_v1.py#L254)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   self.recv_buf = ""
   self.parent.serial_port.write(self._cmd.encode())
   ```
   </details><br>

2. **Recepción de la trama serie completa:** los fragmentos entrantes se acumulan en un buffer hasta detectar el cierre `END]`.

   Implementación en código: [tab_DOA_v1.py:260](../../PySensor2/tabs/tab_DOA_v1.py#L260)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   self.recv_buf += chunk
   if "END]" in self.recv_buf:
   ```
   </details><br>

3. **Tokenización y extracción de campos:** el parser separa la trama por comas, localiza `fs=` si está presente y busca los bloques `ADC1`, `ADC2`, `ADC3` y `ADC4`.

   Implementación en código: [tab_DOA_v1.py:278](../../PySensor2/tabs/tab_DOA_v1.py#L278) y [tab_DOA_v1.py:311](../../PySensor2/tabs/tab_DOA_v1.py#L311)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   tokens = [t.strip() for t in raw.split(",") if t.strip()]
   adc = {1: extract_block("ADC1"), 2: extract_block("ADC2"), 3: extract_block("ADC3"), 4: extract_block("ADC4")}
   ```
   </details><br>

4. **Selección del par activo:** a partir del control `Pair`, la pestaña decide qué dos canales usar en ese ciclo, por ejemplo `CH1-CH2` o `CH2-CH4`.

   Implementación en código: [tab_DOA_v1.py:321](../../PySensor2/tabs/tab_DOA_v1.py#L321)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   pair_name, (ch_a, ch_b) = self._pairs[self.pair_combo.currentIndex()]
   adc_a = adc.get(ch_a, [])
   ```
   </details><br>

5. **Conversión ADC a voltios:** cada muestra cruda se transforma con la relación:

   $$V[n] = \text{ADC}[n] \cdot \frac{3.3}{4095}$$

   Implementación en código: [tab_DOA_v1.py:332](../../PySensor2/tabs/tab_DOA_v1.py#L332)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   s1 = np.array(adc_a, dtype=np.float64) * 3.3 / 4095.0
   s2 = np.array(adc_b, dtype=np.float64) * 3.3 / 4095.0
   ```
   </details><br>

6. **Alineación de buffers:** si ambos canales no tienen exactamente la misma longitud útil, se recortan al tamaño mínimo común.

7. **Eliminación implícita de continua dentro de la correlación:** antes de correlacionar, a cada señal se le resta su media:

   $$x_1[n] = s_1[n] - \mu_1, \qquad x_2[n] = s_2[n] - \mu_2$$

8. **Correlación cruzada clásica:** la estimación principal del retardo se obtiene con:

   $$R_{12}[k] = \sum_n x_1[n] \, x_2[n-k]$$

   En la implementación esto se materializa mediante `np.correlate(..., mode="full")`, lo que produce una secuencia de retardos desde `-(N-1)` hasta `+(N-1)`.

   Implementación en código: [tab_DOA_v1.py:342](../../PySensor2/tabs/tab_DOA_v1.py#L342)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   corr = np.correlate(s1 - s1.mean(), s2 - s2.mean(), mode="full")
   lags = np.arange(-N + 1, N)
   ```
   </details><br>

9. **Detección del lag entero:** se localiza el índice del máximo de la correlación y se convierte al retardo entero en muestras:

   $$k_{\max} = \arg\max_k R_{12}[k]$$

   Implementación en código: [tab_DOA_v1.py:348](../../PySensor2/tabs/tab_DOA_v1.py#L348)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   k_max = int(np.argmax(corr))
   lag_int = int(lags[k_max])
   ```
   </details><br>

10. **Refinamiento sub-sample parabólico:** usando el máximo y sus dos vecinos inmediatos, se ajusta una parábola local para obtener un retardo fraccional más fino:

    $$\Delta = \frac{1}{2}\frac{R[k-1]-R[k+1]}{R[k-1]-2R[k]+R[k+1]}$$

    y el retardo refinado queda como:

    $$\tau_{\text{ref}} = \tau_{\text{int}} + \Delta$$

    Implementación en código: [tab_DOA_v1.py:28](../../PySensor2/tabs/tab_DOA_v1.py#L28) y [tab_DOA_v1.py:354](../../PySensor2/tabs/tab_DOA_v1.py#L354)

    <details>
    <summary>Ver bloque de código</summary>

    ```python
    delta = 0.5 * (Rm1 - Rp1) / denom
    lag_ref = float(lag_int + (k_ref - k_max))
    ```
    </details><br>

11. **Conversión a TDOA físico:** el retardo en muestras puede interpretarse también como una diferencia temporal de llegada:

    $$\mathrm{TDOA} = \frac{\tau_{\text{ref}}}{f_s}$$

    Implementación en código: [tab_DOA_v1.py:379](../../PySensor2/tabs/tab_DOA_v1.py#L379)

    <details>
    <summary>Ver bloque de código</summary>

    ```python
    f"TDOA={lag_ref / self.fs * 1e6:+.2f} us "
    ```
    </details><br>

12. **Conversión de retardo a ángulo:** la pestaña aplica el modelo geométrico 1D del array:

    $$x = \frac{c \cdot \tau_{\text{ref}}}{d \cdot f_s}$$

    $$\theta = \arcsin(x)$$

    donde `c` es la velocidad del sonido, `d` la separación entre micrófonos y `f_s` la frecuencia de muestreo. Si `|x| > 1`, el resultado se considera físicamente inválido.

    Implementación en código: [tab_DOA_v1.py:43](../../PySensor2/tabs/tab_DOA_v1.py#L43) y [tab_DOA_v1.py:357](../../PySensor2/tabs/tab_DOA_v1.py#L357)

    <details>
    <summary>Ver bloque de código</summary>

    ```python
    x = (c * lag) / (d * fs)
    angle = lag_to_angle(lag_ref, self.fs, self.d, self.c)
    ```
    </details><br>

13. **Filtrado temporal de salida:** si el ángulo es válido, se suaviza con un filtro IIR de primer orden:

    $$\theta_{f}[n] = (1-\alpha)\,\theta_{f}[n-1] + \alpha\,\theta[n]$$

    con `alpha = 0.1` en esta versión.

    Implementación en código: [tab_DOA_v1.py:362](../../PySensor2/tabs/tab_DOA_v1.py#L362)

    <details>
    <summary>Ver bloque de código</summary>

    ```python
    if self.theta_filt is None:
    self.theta_filt = angle
    else:
    self.theta_filt = (1 - self.alpha) * self.theta_filt + self.alpha * angle
    ```
    </details><br>

14. **Presentación en consola y UI:** finalmente, la pestaña muestra `fs`, `d`, `lag_int`, `lag_ref`, `TDOA`, `angle` y `angle_filt` en consola, y actualiza la etiqueta visual del ángulo.

    Implementación en código: [tab_DOA_v1.py:371](../../PySensor2/tabs/tab_DOA_v1.py#L371) y [tab_DOA_v1.py:376](../../PySensor2/tabs/tab_DOA_v1.py#L376)

    <details>
    <summary>Ver bloque de código</summary>

    ```python
    if self.theta_filt is not None:
    self.angle_label.setText(f"Angle: {self.theta_filt:+.2f}°")
    self.log(f"[DOA {pair_name}] ...")
    ```
    </details><br>

    Ejemplo real de salida en consola:

    <details>
    <summary>Ver ejemplo de salida</summary>

    ```text
    [DOA CH3 - CH4] fs=48000.0 Hz d=0.1000 m lag_int=-3 lag_ref=-3.381 TDOA=-70.43 us angle_filt=-9.51 deg angle=-13.98 deg
    ```
    </details><br>

#### Alcance real de esta primera versión

Aunque el comando usado se llama `ADC_XCORR_STATS`, en esta pestaña la información verdaderamente explotada son sobre todo los bloques ADC y, de forma secundaria, la frecuencia de muestreo. El núcleo matemático relevante no depende todavía de métricas de calidad ni de lógica de decisión avanzada, sino únicamente de la secuencia básica:

**adquisición -> selección de par -> correlación -> refino sub-sample -> conversión geométrica -> suavizado temporal**.

Precisamente por eso esta versión resulta valiosa como punto de partida histórico: es la forma más directa y transparente del algoritmo DOA dentro del proyecto, y permite entender con claridad qué partes son puramente geométricas, qué partes son de procesado temporal y qué mejoras irán apareciendo después en versiones posteriores.

#### Resumen final de `tab_DOA_v1.py`

Como síntesis, esta primera versión puede entenderse como un **prototipo funcional de DOA en 1D**, centrado en demostrar que el sistema ya era capaz de recorrer el camino completo desde la captura ADC hasta la obtención de un ángulo interpretable por el usuario. Su valor principal no está todavía en la robustez, sino en la claridad del pipeline y en la trazabilidad del cálculo.

Las ideas más importantes que deja establecidas esta versión son:
- el cálculo angular se realiza completamente en Python, sin modificar el firmware;
- la pestaña trabaja sobre pares de micrófonos seleccionables, uno por uno;
- la estimación se basa en correlación cruzada clásica más refinamiento sub-sample parabólico;
- el resultado final ya incorpora una conversión geométrica a ángulo y un primer suavizado temporal;
- la arquitectura queda preparada para evolucionar después hacia filtros de calidad, correlación más robusta y fusión bidimensional.

En otras palabras, `tab_DOA_v1.py` no representa todavía una solución madura de localización acústica, pero sí establece el esqueleto matemático y operativo sobre el que se construirán todas las versiones posteriores de la pestaña DOA.

<a id="sec-2-2"></a>
### **[2.2 DOA 1D con Restricción Física](#indice-2-2)**

Archivo: [tab_DOA_v2.py](../../PySensor2/tabs/tab_DOA_v2.py)

La segunda versión no reemplaza el planteamiento de `DOA 1D Base por Pares`, sino que lo conserva casi intacto y le añade una primera capa de robustez física. Por eso conviene leerla como una evolución incremental de la versión 1, no como un algoritmo completamente nuevo.

La operativa general sigue siendo la misma: la pestaña trabaja con `ADC_XCORR_STATS`, mantiene el selector de pares, calcula la correlación clásica en Python, refina el lag por interpolación parabólica, convierte el retardo a ángulo y aplica un filtro IIR temporal. Todo ese esqueleto ya quedó establecido en la sección 2.1 y aquí no cambia de forma sustancial.

Además, esta versión introduce un detalle práctico de interfaz que no estaba en la anterior: al iniciar la adquisición se deshabilita también el botón `Clear console`, y vuelve a habilitarse al detener o limpiar la pestaña. Con ello se evita resetear el estimador en mitad de una lectura activa.

#### Qué aporta realmente `tab_DOA_v2.py`

Las novedades relevantes de esta versión son cuatro:
- lectura de `maxlag=` desde la trama del firmware, si está disponible;
- cálculo de un `maxlag_phys` a partir de `d`, `c` y `fs`;
- búsqueda del máximo de correlación solo dentro de la ventana físicamente válida;
- descarte temprano de señales de baja variación mediante `min_std`.

Estas incorporaciones hacen que el algoritmo deje de aceptar cualquier máximo de correlación dentro del rango completo y empiece a imponer una coherencia mínima con la geometría real del array y con la calidad básica de la señal.

#### Cambios matemáticos respecto a la versión 1

El cambio conceptual más importante aparece en la definición del rango de búsqueda del lag. Frente a la versión 1, donde el máximo se buscaba en toda la correlación, aquí se impone una ventana física:

$$\text{maxlag}_{phys} = \left\lfloor \frac{d}{c} f_s \right\rfloor$$

$$\text{maxlag} = \min(\text{maxlag}_{phys}, \text{maxlag}_{fw})$$

si `maxlag_fw` está disponible. En caso contrario, el algoritmo usa únicamente el límite físico calculado en Python.

Implementación en código: [tab_DOA_v2.py:294](../../PySensor2/tabs/tab_DOA_v2.py#L294) y [tab_DOA_v2.py:356](../../PySensor2/tabs/tab_DOA_v2.py#L356)

<details>
<summary>Ver bloque de código</summary>

```python
elif tok.startswith("maxlag="):
  self.maxlag_fw = int(tok.split("=", 1)[1])
```
</details><br>

<details>
<summary>Ver bloque de código</summary>

```python
maxlag_phys = int((self.d / self.c) * self.fs)
maxlag = min(maxlag_phys, self.maxlag_fw) if self.maxlag_fw is not None else maxlag_phys
maxlag = max(maxlag, 1)
```
</details><br>

A partir de ese límite, la correlación deja de evaluarse globalmente y pasa a recortarse a una región central físicamente admisible:

Implementación en código: [tab_DOA_v2.py:360](../../PySensor2/tabs/tab_DOA_v2.py#L360)

<details>
<summary>Ver bloque de código</summary>

```python
i0 = center - maxlag
i1 = center + maxlag + 1
corr_win = corr[i0:i1]
```
</details><br>

La segunda novedad importante es la introducción de un gating mínimo por desviación estándar. Antes de correlacionar, se comprueba que ambas señales contengan variación suficiente:

$$\sigma(s_1) > \text{min\_std}, \qquad \sigma(s_2) > \text{min\_std}$$

Implementación en código: [tab_DOA_v2.py:343](../../PySensor2/tabs/tab_DOA_v2.py#L343)

<details>
<summary>Ver bloque de código</summary>

```python
if np.std(s1) < self.min_std or np.std(s2) < self.min_std:
  self.log("[DOA] Low signal level -> skip")
```
</details><br>

#### Cambios visibles en la operación de la pestaña

Desde el punto de vista del usuario, esta versión añade pocas diferencias en la interfaz, pero sí cambia el comportamiento interno de la estimación:
- la pestaña puede rechazar medidas antes de correlacionar si el nivel de señal es demasiado bajo;
- el máximo de correlación ya no se busca en todo el eje temporal, sino solo en una región físicamente plausible;
- la consola incorpora el valor `maxlag`, que actúa como parámetro de diagnóstico nuevo;
- durante la adquisición, `Clear console` queda temporalmente deshabilitado.

Implementación en código: [tab_DOA_v2.py:398](../../PySensor2/tabs/tab_DOA_v2.py#L398) y [tab_DOA_v2.py:199](../../PySensor2/tabs/tab_DOA_v2.py#L199)

<details>
<summary>Ver bloque de código</summary>

```python
self.clear_btn.setEnabled(False)
self.log(f"[DOA {pair_name}] fs=... m maxlag={maxlag} ...")
```
</details><br>

#### Resumen final de `tab_DOA_v2.py`

Como resumen, `tab_DOA_v2.py` conserva el núcleo matemático de la versión 1, pero añade dos restricciones que hacen la estimación más razonable en la práctica: una limitación física del rango de retardos y un descarte mínimo de señales poco informativas. No cambia todavía el tipo de correlación ni la geometría del problema, pero sí introduce la primera disciplina física real dentro del pipeline DOA.

En ese sentido, esta versión representa la transición entre un prototipo funcional y una implementación inicial con criterio de validez física.

#### 2.2.1 Diferencias entre v1 y v2

La diferencia funcional principal entre `tab_DOA_v1.py` y `tab_DOA_v2.py` es que la versión 2 añade dos restricciones que no existían en la versión 1:

- limita la búsqueda del pico de correlación a un rango físicamente válido usando `maxlag_phys` y, si llega desde firmware, `maxlag_fw`;
- descarta capturas con señal demasiado débil mediante un umbral mínimo de desviación estándar (`min_std`).

Fuera de esa mejora funcional, ambas versiones comparten prácticamente el mismo esqueleto de código. Las diferencias que permanecen en la parte no común son estas:

- la versión 2 parsea y utiliza el token `maxlag=` recibido en la trama, mientras que la versión 1 no lo necesita;
- la versión 2 incorpora atributos adicionales como `self.maxlag_fw` y `self.min_std`;
- la versión 2 aplica un gating previo de calidad con `np.std(s1)` y `np.std(s2)` antes de aceptar la captura;
- la versión 2 calcula variables adicionales como `center`, `maxlag_phys`, `maxlag`, `i0`, `i1` y `corr_win`;
- la versión 2 busca el máximo sobre `corr_win`, mientras que la versión 1 lo hace sobre la correlación completa `corr`;
- el log normal en consola de la versión 2 incluye `maxlag=...`, mientras que la versión 1 no lo muestra;
- la cabecera del log de la versión 2 añade también `min_std` y `maxlag_fw`.

<a id="sec-2-3"></a>
### **[2.3 DOA 1D con Rechazo de Pico Plano](#indice-2-3)**

Archivo: [tab_DOA_v3.py](../../PySensor2/tabs/tab_DOA_v3.py)

La tercera versión mantiene intacta la base introducida en `DOA 1D con Restricción Física`, pero añade una mejora importante en la validación de la correlación: ya no basta con que el máximo esté dentro de una ventana físicamente plausible, sino que además debe presentar una forma suficientemente marcada frente a sus vecinos inmediatos. En otras palabras, esta versión introduce el primer **criterio local de calidad del pico** activamente integrado en la decisión del algoritmo.

La estructura general de la pestaña sigue siendo la misma que en la versión 2: selector de pares, comando `ADC_XCORR_STATS`, limitación física por `maxlag`, correlación clásica, refinamiento sub-sample, conversión a ángulo y filtrado IIR. Por tanto, esta sección debe leerse como un complemento incremental sobre la 2.2, no como una reexplicación del pipeline completo.

Además, esta versión conserva el comportamiento de UI introducido en la anterior: durante la adquisición también queda deshabilitado `Clear console`, y el reset sigue siendo completo cuando el usuario limpia la pestaña.

#### Qué aporta realmente `tab_DOA_v3.py`

Las novedades relevantes de esta versión son estas:
- se introduce el parámetro `peak_flat_ratio` como umbral de calidad local del pico;
- se compara el valor del pico con la media de sus dos vecinos inmediatos;
- si el pico es demasiado plano, la estimación se descarta antes del refinamiento final;
- el lag refinado se recorta explícitamente con `np.clip` al rango físico permitido;
- el filtro IIR se vuelve algo más reactivo al pasar `alpha` de `0.1` a `0.2`.

Estas modificaciones hacen que el algoritmo no solo sea físicamente coherente, sino también más exigente con la morfología de la correlación. La idea subyacente es simple: una correlación útil no debe presentar un máximo ambiguo o demasiado ancho, sino un pico suficientemente definido.

#### Cambio matemático respecto a la versión 2

La novedad principal aparece en el criterio de “pico no plano”. Una vez localizado el máximo local `peak`, el algoritmo evalúa la media de sus dos vecinos:

$$side = \frac{R[k-1] + R[k+1]}{2}$$

A continuación exige que el pico supere esa referencia local por un factor mínimo:

$$peak \ge \text{peak\_flat\_ratio} \cdot side$$

Si esta condición no se cumple, la medida se descarta. El objetivo no es medir energía global ni SNR, sino detectar si el máximo encontrado es realmente discriminativo o si forma parte de una cresta demasiado plana.

Implementación en código: [tab_DOA_v3.py:328](../../PySensor2/tabs/tab_DOA_v3.py#L328)

<details>
<summary>Ver bloque de código</summary>

```python
peak = corr_win[k_local]
flat_ok = True
if 1 <= k_local < len(corr_win) - 1:
  side = 0.5 * (corr_win[k_local - 1] + corr_win[k_local + 1])
  if side != 0 and peak < self.peak_flat_ratio * side:
    flat_ok = False
```
</details><br>

Y la invalidación explícita del frame ocurre aquí:

Implementación en código: [tab_DOA_v3.py:335](../../PySensor2/tabs/tab_DOA_v3.py#L335)

<details>
<summary>Ver bloque de código</summary>

```python
if not flat_ok:
  self.log("[DOA] Flat correlation peak -> skip")
  return
```
</details><br>

#### Ajustes adicionales introducidos en esta versión

Además del nuevo gating del pico, aparecen dos ajustes secundarios pero relevantes:

1. **Clip del lag refinado al rango físico permitido**

   Una vez calculado el refinamiento parabólico, el retardo fraccional se satura explícitamente a `[-maxlag, +maxlag]`. Esto evita que la interpolación sub-sample empuje el valor final fuera del rango físicamente admitido.

   Implementación en código: [tab_DOA_v3.py:339](../../PySensor2/tabs/tab_DOA_v3.py#L339)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   lag_ref = float(k_ref - center)
   lag_ref = float(np.clip(lag_ref, -maxlag, +maxlag))
   ```
   </details><br>

2. **Filtro temporal algo más reactivo**

   El parámetro `alpha` pasa a `0.2`, por lo que la lectura angular responde con algo más de rapidez a nuevos eventos válidos.

   Implementación en código: [tab_DOA_v3.py:79](../../PySensor2/tabs/tab_DOA_v3.py#L79)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   self.alpha = 0.2
   ```
   </details><br>

#### Cambios visibles en la operación de la pestaña

Desde el punto de vista práctico, esta versión puede comportarse de forma más selectiva que la anterior. Algunas medidas que en `tab_DOA_v2.py` habrían producido un ángulo ahora pueden ser descartadas con el mensaje:

<details>
<summary>Ver ejemplo de salida</summary>

```text
[DOA] Flat correlation peak -> skip
```
</details><br>

#### Resumen final de `tab_DOA_v3.py`

Como síntesis, `tab_DOA_v3.py` representa la primera versión en la que el algoritmo incorpora un **gating activo sobre la forma local del pico de correlación**. La restricción física heredada de la versión 2 se mantiene, pero ahora se añade una segunda exigencia: el máximo debe sobresalir claramente de su entorno inmediato.

Con ello, la pestaña da un paso más hacia una estimación DOA no solo físicamente acotada, sino también más robusta frente a correlaciones ambiguas.

Las ideas clave que deja fijadas esta versión son:
- aparece un criterio explícito de rechazo basado en la morfología local del pico;
- el lag refinado se satura al intervalo físicamente permitido;
- el filtrado angular se vuelve algo más rápido mediante `alpha = 0.2`.
<a id="sec-2-4"></a>
### **[2.4 `tab_DOA4.py`](#indice-2-4)**

Pendiente de completar.

<a id="sec-2-5"></a>
### **[2.5 `tab_DOA5.py`](#indice-2-5)**

Pendiente de completar.

<a id="sec-2-6"></a>
### **[2.6 `tab_DOA6.py`](#indice-2-6)**

Pendiente de completar.

<a id="sec-2-7"></a>
### **[2.7 `tab_DOA7.py`](#indice-2-7)**

Pendiente de completar.

<a id="sec-2-8"></a>
### **[2.8 `tab_DOA8.py`](#indice-2-8)**

Pendiente de completar.

<a id="sec-2-9"></a>
### **[2.9 `tab_DOA9.py`](#indice-2-9)**

Pendiente de completar.

<a id="sec-2-10"></a>
### **[2.10 `tab_DOA10.py`](#indice-2-10)**

Pendiente de completar.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 26/04/2026
*   **Estado:** Formateado según metodología
