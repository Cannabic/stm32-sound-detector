<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [28 - Algoritmo DOA (variante 1)](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estado actual de la pestaña DOA](#sec-1)
<a id="indice-1-1"></a> [1.1 Versión actual: `tab_DOA_v3.py`](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Evolución de versiones](#sec-2)
<a id="indice-2-1"></a> [2.1 `tab_DOA_v1.py` — host, dos ejes y heading 2D](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 DOA 1D con Restricción Física](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 DOA 1D con Rechazo de Pico Plano](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 `tab_DOA_v4.py`](#sec-2-4)<br>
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
## **[2. Evolución de versiones](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 `tab_DOA_v1.py` — host, dos ejes y heading 2D](#indice-2-1)**

Archivo actual: [tab_DOA_v1.py](../../PySensor2/tabs/tab_DOA_v1.py)

Copia de respaldo del diseño anterior (selector de par único, una sola correlación, `ADC_XCORR_STATS`, filtro IIR): [tab_DOA_v1_backup.py](../../PySensor2/tabs/DOA/tab_DOA_v1_backup.py)

A **mayo de 2026** esta pestaña dejó de ser un estimador 1D con selector de seis pares para alinearse con la **geometría base de TDOA v1** usada en `PySensor4` ([`doa.py`](../../PySensor4/commands/doa.py)) y con el guion documental de la [hoja 68](../../PySensor4/doc/68_PySensor4_TDOA_Incremental_Test_Plan.md) (baseline `lag → asin → heading`). El **núcleo matemático** sigue siendo el mismo que en el histórico: correlación cruzada en el host con AC implícito (resta de media), máximo global, refinamiento parabólico sub-muestra y conversión **θ = arcsin(x)** con **x = c·τ / (d·f_s)** (τ = retardo en muestras, *lag* refinado). Lo que cambia es el **contrato de trama**, la **geometría fija de pares** y la **presentación** de resultados.

#### Comando y trama

- La pestaña envía periódicamente **`ADC_XCORR_RMS_STATS`** (misma familia de frame que el comando homónimo en firmware Sensor13: bloques `ADC1`…`ADC4`, tokens `RMS1=`…`RMS4=` en **cuentas ADC**, luego bloques `XCORR..` del micro, etc.).
- Se parsean `fs=`, los cuatro bloques ADC y los RMS; los RMS se escalan a **mV** con el factor **3,3/4095** (V por cuenta ADC), igual que en `doa.py`.
- El retardo y los ángulos por eje se calculan **solo a partir de los bloques ADC** en Python (no se usan los lags `XCORR` del firmware para la estimación mostrada).

#### Geometría: dos ejes fijos y heading 2D

- **Eje X:** pares **CH1–CH3** (`estimate_lag_angle_from_adc` sobre `adc[1]` y `adc[3]`).
- **Eje Y:** pares **CH2–CH4** (`adc[2]` y `adc[4]`).
- Para cada eje se obtienen `lag_ref` (muestras, fraccionario), los ángulos **θx** / **θy** cuando **|x| ≤ 1**, y el argumento geométrico **x** antes del `asin` (`x_geom` en código).
- **Heading v1:** igual que en `doa.py`, **heading = atan2(x_y, x_x)** aplicado a los **argumentos geométricos** *x* de cada eje (los mismos que entran en `asin`), no a los ángulos θ en grados. Si **x_x² + x_y² > 1**, el heading se marca como no aplicable (`n/a (x^2 + y^2 > 1)`).

#### Interfaz

- Controles: **Period (s)**, **d (m)**, **min RMS (mV)** (por defecto 20), log opcional, `Clear console`.
- **No** hay selector de par: los pares están fijados como arriba.
- La etiqueta principal muestra de forma compacta el **heading** y, si aplica, **θx** y **θy**.
- **Umbral `min RMS`:** se usa para marcar internamente `low_rms` y registrarlo en el **log incremental a archivo** si está habilitado; **no** se imprime línea de calidad en la consola de la pestaña (diseño deliberado para una sola línea legible).

#### Salida por consola (una línea por trama)

Formato actual (un único `log` por frame):

```text
RMS AC: CH1=484.1 mV CH2=490.2 mV CH3=490.8 mV CH4=487.2 mV | Pair X (1-3): lag=+6.993 samples | Pair Y (2-4): lag=-6.860 samples | Theta X (1-3): +28.67 deg | Theta Y (2-4): -28.07 deg | Heading v1 (atan2(y,x)): -44.45 deg
```

Referencias de implementación: ensamblado de la línea en [tab_DOA_v1.py:390](../../PySensor2/tabs/tab_DOA_v1.py#L390)–[tab_DOA_v1.py:422](../../PySensor2/tabs/tab_DOA_v1.py#L422); doble estimación en [tab_DOA_v1.py:379](../../PySensor2/tabs/tab_DOA_v1.py#L379)–[tab_DOA_v1.py:380](../../PySensor2/tabs/tab_DOA_v1.py#L380).

#### Pipeline resumido (host)

1. **Petición serie:** `write(self._cmd)` con `ADC_XCORR_RMS_STATS\n` — [tab_DOA_v1.py:303](../../PySensor2/tabs/tab_DOA_v1.py#L303)–[tab_DOA_v1.py:308](../../PySensor2/tabs/tab_DOA_v1.py#L308).
2. **Ensamblado de trama** hasta `END]` — [tab_DOA_v1.py:310](../../PySensor2/tabs/tab_DOA_v1.py#L310)–[tab_DOA_v1.py:317](../../PySensor2/tabs/tab_DOA_v1.py#L317).
3. **Tokenización, `fs`, bloques ADC, RMS** — [tab_DOA_v1.py:322](../../PySensor2/tabs/tab_DOA_v1.py#L322)–[tab_DOA_v1.py:362](../../PySensor2/tabs/tab_DOA_v1.py#L362).
4. **Por cada eje:** voltios desde cuentas, `np.correlate` en modo `full`, argmax, parábola, `lag_to_angle_and_x` — función [estimate_lag_angle_from_adc](../../PySensor2/tabs/tab_DOA_v1.py#L71)–[tab_DOA_v1.py:98](../../PySensor2/tabs/tab_DOA_v1.py#L98).
5. **Heading** y una línea de texto unificada; log a disco opcional con `low_rms` — [tab_DOA_v1.py:401](../../PySensor2/tabs/tab_DOA_v1.py#L401)–[tab_DOA_v1.py:425](../../PySensor2/tabs/tab_DOA_v1.py#L425).

#### Lo que esta versión no incluye (frente a v2–v4)

Siguen **fuera** de `tab_DOA_v1.py` las capas “avanzadas” de otras pestañas: ventana `maxlag` física/firmware, `min_std`, `peak_flat_ratio`, PSR, rechazo de pico en borde, GCC-PHAT, etc. La v1 se mantiene como **referencia de correlación clásica + refinamiento parabólico + geometría dual alineada con PySensor4**, con consola mínima.

#### Resumen

`tab_DOA_v1.py` es la pestaña **base** con **dos correlaciones en host** (1–3 y 2–4), **RMS AC** coherentes con firmware/`doa.py`, **heading 2D** con la misma definición que el CLI, y **salida compacta en una línea**. El backup en `tabs/DOA/` conserva el comportamiento histórico 1D con selector de par para comparaciones o recuperación.

<a id="sec-2-2"></a>
### **[2.2 DOA 1D con Restricción Física](#indice-2-2)**

Archivo: [tab_DOA_v2.py](../../PySensor2/tabs/tab_DOA_v2.py)

La segunda versión conserva el planteamiento **1D con selector de pares** (el mismo tipo de flujo que tenía la **v1 histórica**, hoy conservada en [tab_DOA_v1_backup.py](../../PySensor2/tabs/DOA/tab_DOA_v1_backup.py)) y le añade una primera capa de robustez física. La **v1 actual** descrita en [§2.1](#sec-2-1) es un desarrollo paralelo (dos ejes fijos, otra trama); para comparar “v1 antigua ↔ v2” conviene usar el backup.

La operativa de **v2** sigue siendo: `ADC_XCORR_STATS`, selector de pares, correlación clásica en Python, refinamiento parabólico, conversión a ángulo y filtro IIR temporal.

Además, esta versión introduce un detalle práctico de interfaz que no estaba en la anterior: al iniciar la adquisición se deshabilita también el botón `Clear console`, y vuelve a habilitarse al detener o limpiar la pestaña. Con ello se evita resetear el estimador en mitad de una lectura activa.

#### Qué aporta realmente `tab_DOA_v2.py`

Las novedades relevantes de esta versión son cuatro:
- lectura de `maxlag=` desde la trama del firmware, si está disponible;
- cálculo de un `maxlag_phys` a partir de `d`, `c` y `fs`;
- búsqueda del máximo de correlación solo dentro de la ventana físicamente válida;
- descarte temprano de señales de baja variación mediante `min_std`.

Estas incorporaciones hacen que el algoritmo deje de aceptar cualquier máximo de correlación dentro del rango completo y empiece a imponer una coherencia mínima con la geometría real del array y con la calidad básica de la señal.

#### Cambios matemáticos respecto a la versión 1

El cambio conceptual más importante aparece en la definición del rango de búsqueda del lag. Frente al **modelo 1D sin ventana** (v1 histórica / backup o, en la v1 actual, correlación completa sin `maxlag` físico), aquí se impone una ventana física:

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

Tras la actualización de **v1** (2026), ya no es cierto que ambas pestañas compartan “el mismo esqueleto” al pie de la letra: **v1** usa `ADC_XCORR_RMS_STATS`, **dos** correlaciones fijas (1–3 y 2–4), RMS en trama, heading 2D y una sola línea de consola; **v2** sigue el modelo **1D por par seleccionado** con `ADC_XCORR_STATS`, ventana `maxlag` y `min_std`.

La diferencia funcional principal que **v2** añade frente a **v1** sigue siendo:

- limitar la búsqueda del pico de correlación a un rango físicamente válido usando `maxlag_phys` y, si llega desde firmware, `maxlag_fw`;
- descartar capturas con señal demasiado débil mediante un umbral mínimo de desviación estándar (`min_std`).

Otras diferencias notables entre el **v1 actual** y **v2**:

- **Comando / trama:** v1 `ADC_XCORR_RMS_STATS` (+ RMS); v2 `ADC_XCORR_STATS` (sin RMS en el flujo descrito de v2).
- **Pares:** v1 fijos 1–3 y 2–4; v2 selector de pares en la UI.
- **Salida:** v1 una línea compacta con RMS, dos lags, dos ángulos de eje (θ) y heading; v2 línea tipo `[DOA CHa-CHb]` con `maxlag`, etc.
- **v2** parsea `maxlag=`, usa `corr_win`, `center`, clip implícito en la ventana; **v1** busca el máximo en la correlación **completa** (sin recorte físico).
- **v2** deshabilita `Clear console` durante la lectura (comportamiento de interfaz); **v1** también deshabilita controles al iniciar, pero la lista de controles incluye `min RMS` en lugar del combo de par.

<a id="sec-2-3"></a>
### **[2.3 DOA 1D con Rechazo de Pico Plano](#indice-2-3)**

Archivo: [tab_DOA_v3.py](../../PySensor2/tabs/tab_DOA_v3.py)

La tercera versión mantiene intacta la base introducida en `DOA 1D con Restricción Física`, pero añade una mejora importante en la validación de la correlación: ya no basta con que el máximo esté dentro de una ventana físicamente plausible, sino que además debe presentar una forma suficientemente marcada frente a sus vecinos inmediatos. En otras palabras, esta versión introduce el primer **criterio local de calidad del pico** activamente integrado en la decisión del algoritmo.

La estructura general del algoritmo sigue siendo la misma que en la versión 2: limitación física por `maxlag`, correlación clásica, refinamiento sub-sample, conversión a ángulo y filtrado IIR. Por tanto, esta sección debe leerse como un complemento incremental sobre la 2.2, no como una reexplicación del pipeline completo.

#### Qué aporta realmente `tab_DOA_v3.py`

Las novedades relevantes de esta versión son estas:
- se introduce el parámetro `peak_flat_ratio` como umbral de calidad local del pico;
- se compara el valor del pico con la media de sus dos vecinos inmediatos;
- si el pico es demasiado plano, se emite advertencia diagnóstica y la estimación continúa (modo actual para pruebas con senoidales periódicas);
- el lag refinado se recorta explícitamente con `np.clip` al rango físico permitido;
- el filtro IIR se vuelve algo más reactivo al pasar `alpha` de `0.1` a `0.2`.

Estas modificaciones hacen que el algoritmo no solo sea físicamente coherente, sino también más exigente con la morfología de la correlación. La idea subyacente es simple: una correlación útil no debe presentar un máximo ambiguo o demasiado ancho, sino un pico suficientemente definido.

#### Cambio matemático respecto a la versión 2

La novedad principal aparece en el criterio de “pico no plano”. Una vez localizado el máximo local `peak`, el algoritmo evalúa la media de sus dos vecinos:

$$side = \frac{R[k-1] + R[k+1]}{2}$$

A continuación exige que el pico supere esa referencia local por un factor mínimo:

$$peak \ge \text{peak\_flat\_ratio} \cdot side$$

Si esta condición no se cumple, en el ajuste actual se registra una advertencia y se continúa el cálculo para no bloquear ensayos sintéticos con señales periódicas. El objetivo sigue siendo detectar si el máximo encontrado es realmente discriminativo o si forma parte de una cresta demasiado plana.

Implementación en código: [tab_DOA_v3.py:414](../../PySensor2/tabs/tab_DOA_v3.py#L414)

<details>
<summary>Ver bloque de código</summary>

```python
peak = corr_win[k_local]
flat_ok = True
peak_side_ratio = None
side = None
if 1 <= k_local < len(corr_win) - 1:
  side = 0.5 * (corr_win[k_local - 1] + corr_win[k_local + 1])
  if side > 0:
    peak_side_ratio = peak / side
  if side > 0 and peak < self.peak_flat_ratio * side:
    flat_ok = False
```
</details><br>

Y el manejo operativo del criterio se realiza aquí:

Implementación en código: [tab_DOA_v3.py:432](../../PySensor2/tabs/tab_DOA_v3.py#L432)

<details>
<summary>Ver bloque de código</summary>

```python
if peak_side_ratio is not None and side is not None:
  self.log(
    f"[DOA DEBUG] peak={peak:.6g} side={side:.6g} "
    f"peak/side={peak_side_ratio:.4f} threshold={self.peak_flat_ratio:.4f}"
  )

if not flat_ok:
  self.log("[DOA] Flat correlation peak -> warning (continuing)")
```
</details><br>

#### Ajustes adicionales introducidos en esta versión

Además del nuevo gating del pico, aparecen dos ajustes secundarios pero relevantes:

1. **Clip del lag refinado al rango físico permitido**

   Una vez calculado el refinamiento parabólico, el retardo fraccional se satura explícitamente a `[-maxlag, +maxlag]`. Esto evita que la interpolación sub-sample empuje el valor final fuera del rango físicamente admitido.

   Implementación en código: [tab_DOA_v3.py:439](../../PySensor2/tabs/tab_DOA_v3.py#L439)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   lag_ref = float(k_ref - center)
   lag_ref = float(np.clip(lag_ref, -maxlag, +maxlag))
   ```
   </details><br>

2. **Filtro temporal (sin cambio respecto a v2 en el valor de `alpha`)**

   En el estado actual de `tab_DOA_v3.py`, el parámetro `alpha` se mantiene en `0.1`.

   Implementación en código: [tab_DOA_v3.py:83](../../PySensor2/tabs/tab_DOA_v3.py#L83)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   self.alpha = 0.1
   ```
   </details><br>

#### Cambios visibles en la operación de la pestaña

Desde el punto de vista práctico, esta versión añade un indicador de ambigüedad local del pico. En señales periódicas (por ejemplo senoidales de banco), es habitual que `peak/side` quede cerca de 1, por lo que el criterio se usa como advertencia para no frenar la validación del resto del pipeline:

<details>
<summary>Ver ejemplo de salida</summary>

```text
[DOA DEBUG] peak=345.217 side=343.655 peak/side=1.0045 threshold=1.0200
[DOA] Flat correlation peak -> warning (continuing)
```
</details><br>

#### Resumen final de `tab_DOA_v3.py`

Como síntesis, `tab_DOA_v3.py` representa la primera versión en la que el algoritmo incorpora un **gating activo sobre la forma local del pico de correlación**. La restricción física heredada de la versión 2 se mantiene, pero ahora se añade una segunda exigencia: el máximo debe sobresalir claramente de su entorno inmediato.

Con ello, la pestaña da un paso más hacia una estimación DOA no solo físicamente acotada, sino también más robusta frente a correlaciones ambiguas.

Las ideas clave que deja fijadas esta versión son:
- aparece un criterio explícito de rechazo basado en la morfología local del pico;
- el lag refinado se satura al intervalo físicamente permitido;
- el filtrado angular mantiene `alpha = 0.1` en el estado actual.
<a id="sec-2-4"></a>
### **[2.4 `tab_DOA_v4.py`](#indice-2-4)**

Archivo: [tab_DOA_v4.py](../../PySensor2/tabs/tab_DOA_v4.py)

La versión 4 mantiene toda la base funcional de la versión 3 (ventana física por `maxlag`, `min_std`, clip de `lag_ref`, y gating local por `peak_flat_ratio`), pero añade dos criterios nuevos de calidad para estabilizar la interpretación del retardo:

- un control explícito de saturación cuando el pico cae en el borde de la ventana (`|lag_int| >= maxlag`);
- una métrica PSR (Peak-to-Sidelobe Ratio) para cuantificar si el pico domina suficientemente sobre los lóbulos laterales.

#### Formulación matemática (v4)

De forma compacta, los nuevos criterios de la versión 4 pueden resumirse así:

1. **PSR (Peak-to-Sidelobe Ratio)**

   $$\mathrm{PSR}=\frac{R[k_{\text{peak}}]-\mu_{\text{side}}}{\sigma_{\text{side}}}$$

   donde μ_side y σ_side se calculan excluyendo una zona de guarda alrededor del índice de pico `k_peak`.  
   Criterio de calidad:

   $$\mathrm{PSR}<\mathrm{PSR}_{\min}\Rightarrow \text{medida de baja confianza}$$

2. **Rechazo por borde (saturación de ventana)**

   $$|k_{\text{peak}}|\ge k_{\max}\Rightarrow \text{rechazar (pico en borde)}$$

   con

   $$k_{\max}=\min\!\left(\left\lfloor\frac{d}{c}f_s\right\rfloor,\ \text{maxlag}_{fw}\right)$$

   (si no existe límite de firmware, se usa solo el término físico **⌊(d/c)·f_s⌋**).

3. **Refinamiento y clip físico del lag (heredado y mantenido en v4)**

   $$k_{\text{ref}}=k_{\text{peak}}+\delta,\quad \delta\in[-0.5,0.5]$$
   $$k_{\text{ref}}\leftarrow \mathrm{clip}(k_{\text{ref}},-k_{\max},+k_{\max})$$

   Esto garantiza consistencia geométrica antes de convertir a TDOA y ángulo.

#### Qué aporta realmente `tab_DOA_v4.py`

Las novedades algorítmicas de esta versión son:

1. **PSR como métrica adicional de calidad del pico**

   Se calcula `psr = (peak - mu_side) / sigma_side` sobre la ventana local de correlación excluyendo un pequeño guard alrededor del máximo. Esto añade una medida más robusta que la comparación solo con vecinos inmediatos.

   Implementación en código: [tab_DOA_v4.py:61](../../PySensor2/tabs/tab_DOA_v4.py#L61) y [tab_DOA_v4.py:449](../../PySensor2/tabs/tab_DOA_v4.py#L449)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   def compute_psr(corr_win, k_peak):
     peak = float(corr_win[k_peak])
     guard = 1
     mask = np.ones(len(corr_win), dtype=bool)
     mask[max(0, k_peak - guard):min(len(corr_win), k_peak + guard + 1)] = False
     side = corr_win[mask]
     mu = float(np.mean(side))
     sd = float(np.std(side))
     psr = (peak - mu) / sd
     return psr, peak, mu, sd
   ```
   </details><br>

2. **Rechazo de pico en borde de ventana**

   Si el máximo aparece justo en el límite de búsqueda, la medida se marca como saturada y se descarta, evitando interpretar como válido un retardo potencialmente truncado por la propia ventana.

   Implementación en código: [tab_DOA_v4.py:441](../../PySensor2/tabs/tab_DOA_v4.py#L441)

   <details>
   <summary>Ver bloque de código</summary>

   ```python
   if self.reject_edge_peak and abs(lag_int) >= maxlag:
     self.log("[DOA] Peak at edge (saturation) -> skip")
     return
   ```
   </details><br>

3. **Integración con el pipeline heredado**

   Tras los nuevos criterios de calidad, la cadena principal se conserva: correlación, refinamiento parabólico, clip físico de `lag_ref`, conversión angular y filtrado IIR.

   Implementación en código: [tab_DOA_v4.py:416](../../PySensor2/tabs/tab_DOA_v4.py#L416), [tab_DOA_v4.py:423](../../PySensor2/tabs/tab_DOA_v4.py#L423) y [tab_DOA_v4.py:483](../../PySensor2/tabs/tab_DOA_v4.py#L483)

#### Cambios visibles en la operación de la pestaña

En señales periódicas de banco es habitual que la versión 4 emita advertencias consecutivas (`Low PSR` y `Flat correlation peak`) y aun así continúe para mostrar el resultado completo del pipeline, incluyendo `psr=...` en la línea final:

<details>
<summary>Ver ejemplo de salida</summary>

```text
[DOA] Low PSR (1.18 < 1.30) -> warning (continuing)
[DOA DEBUG] peak=605.966 side=600.762 peak/side=1.0087 threshold=1.0200
[DOA] Flat correlation peak -> warning (continuing)
[DOA CH1 - CH3] fs=48000.0 Hz d=0.1000 m maxlag=13 lag_int=+6 lag_ref=+5.964 TDOA=+124.25 us angle_filt=+25.23 deg angle=+25.23 deg psr=1.18
```
</details><br>

#### Resumen final de `tab_DOA_v4.py`

La versión 4 no reemplaza el criterio de pico local de v3, sino que lo complementa con dos defensas nuevas: PSR y control de saturación en borde. Con ello, la decisión final sobre un `lag` queda mejor protegida frente a picos ambiguos o recortados por la ventana física.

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
*   **Última actualización:** 09/05/2026
*   **Estado:** Formateado según metodología; sección 2.1 actualizada al comportamiento actual de `tab_DOA_v1.py` y diferencias v1/v2 revisadas.
