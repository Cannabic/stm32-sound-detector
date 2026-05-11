<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [17 - Revision de Netlists de la Tarjeta de Deteccion Sonora, Sensor Board v2](./00_sound_detector.md)

## Indice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Introduccion](#sec-1)
<a id="indice-1-1"></a> [1.1 Objetivo](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 Fuentes](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 Estado actual](#sec-1-3)<br>

### <a id="indice-2"></a> [2. Revision de la hoja Top (Sheet01)](#sec-2)
<a id="indice-2-1"></a> [2.1 Alcance](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Redes globales](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Interconexion con bloques](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Observaciones](#sec-2-4)<br>

### <a id="indice-3"></a> [3. Revision del microcontrolador (Sheet02)](#sec-3)
<a id="indice-3-1"></a> [3.1 Alcance](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Alimentacion y desacoplo](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Clock, reset y debug](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 ADC, perifericos e interfaces](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Observaciones](#sec-3-5)<br>

### <a id="indice-4"></a> [4. Revision del bloque Power (Sheet03)](#sec-4)
<a id="indice-4-1"></a> [4.1 Alcance](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Topologia general](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Regulacion y distribucion](#sec-4-3)<br>
<a id="indice-4-4"></a> [4.4 Protecciones y observaciones](#sec-4-4)<br>

### <a id="indice-5"></a> [5. Revision del bloque Audio (Sheet04)](#sec-5)
<a id="indice-5-1"></a> [5.1 Alcance](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Topologia de entrada y acondicionamiento](#sec-5-2)<br>
<a id="indice-5-3"></a> [5.3 Ganancia, filtrado y salida al ADC](#sec-5-3)<br>
<a id="indice-5-4"></a> [5.4 Observaciones](#sec-5-4)<br>

### <a id="indice-6"></a> [6. Revision del bloque RS485 (Sheet05)](#sec-6)
<a id="indice-6-1"></a> [6.1 Alcance](#sec-6-1)<br>
<a id="indice-6-2"></a> [6.2 Transceiver y niveles logicos](#sec-6-2)<br>
<a id="indice-6-3"></a> [6.3 Terminacion, bias y protecciones](#sec-6-3)<br>
<a id="indice-6-4"></a> [6.4 Observaciones](#sec-6-4)<br>

### <a id="indice-7"></a> [7. Revision del bloque Magnetometer (Sheet06)](#sec-7)
<a id="indice-7-1"></a> [7.1 Alcance](#sec-7-1)<br>
<a id="indice-7-2"></a> [7.2 Alimentacion e interfaz](#sec-7-2)<br>
<a id="indice-7-3"></a> [7.3 Integracion con el resto del sistema](#sec-7-3)<br>
<a id="indice-7-4"></a> [7.4 Observaciones](#sec-7-4)<br>

### <a id="indice-8"></a> [8. Revision del bloque USB (Sheet07)](#sec-8)
<a id="indice-8-1"></a> [8.1 Alcance](#sec-8-1)<br>
<a id="indice-8-2"></a> [8.2 Alimentacion USB y protecciones](#sec-8-2)<br>
<a id="indice-8-3"></a> [8.3 Lineas de datos](#sec-8-3)<br>
<a id="indice-8-4"></a> [8.4 Observaciones](#sec-8-4)<br>

### <a id="indice-9"></a> [9. Revision de interfaces entre bloques](#sec-9)

### <a id="indice-10"></a> [10. Revision fisica de PCB](#sec-10)

### <a id="indice-11"></a> [11. Estado de la revision y proximos pasos](#sec-11)
<a id="indice-11-1"></a> [11.1 Estado de la documentacion](#sec-11-1)<br>
<a id="indice-11-2"></a> [11.2 Revisiones pendientes](#sec-11-2)<br>
<a id="indice-11-3"></a> [11.3 Referencias tecnicas y normativas](#sec-11-3)<br>

### <a id="indice-12"></a> [12. Notas abiertas](#sec-12)

</div>

## <a id="sec-1"></a> **[1. Introduccion](#indice-1)**

### <a id="sec-1-1"></a> **[1.1 Objetivo](#indice-1-1)**

Este documento recoge la revision progresiva de los netlists del proyecto Sensor2 y su comparacion con:

- la documentacion tecnica de cada bloque
- los valores reales del BOM
- el esquematico exportado
- la implementacion fisica del PCB
- futuras comprobaciones funcionales, EMC y de integracion

La idea es usar este archivo como cuaderno de trabajo y como base para un resumen final mas estructurado.

### <a id="sec-1-2"></a> **[1.2 Fuentes](#indice-1-2)**

- Carpeta de netlists:
  - `Hardware/bin_pcb/21_Netlists`
- BOM:
  - `Hardware/bin_pcb/11_BOM`
- Esquematicos:
  - `Hardware/bin_pcb/12_Schematics`
- STM32CubeMX:
  - `Hardware/bin_pcb/22_STM32CubeMX`
- Recursos mecanicos o de integracion:
  - `Hardware/bin_pcb/20_PCBA_Mechanical`

### <a id="sec-1-3"></a> **[1.3 Estado actual](#indice-1-3)**

### Hojas identificadas

- `Sheet01_Top.NET`
- `Sheet02_MCU_32.NET`
- `Sheet03_Power.NET`
- `Sheet04_Audio.NET`
- `Sheet05_rs485.NET`
- `Sheet06_Magnetometer.NET`
- `Sheet07_USB.NET`

### Estado inicial

- plantilla creada
- estructura preparada segun la guia de reviews de hardware
- revision incremental completada en primera pasada para todas las hojas funcionales

---

## <a id="sec-2"></a> **[2. Revision de la hoja Top (Sheet01)](#indice-2)**

### <a id="sec-2-1"></a> **[2.1 Alcance](#indice-2-1)**

La revision de esta hoja queda limitada por el propio formato del netlist exportado.

### <a id="sec-2-2"></a> **[2.2 Redes globales](#indice-2-2)**

El archivo `Sheet01_Top.NET` no contiene una estructura funcional completa del bloque Top. Lo que aparece en el netlist es, esencialmente, una lista reducida de redes globales o etiquetas exportadas:

- `ACC-MAG.INT1`
- `ACC-MAG.INT2`
- `ACC-MAG.INT_MAG`
- `I2C.SCL`
- `I2C.SDA`
- `MIC1`
- `MIC2`
- `MIC3`
- `MIC4`
- `rs485.DIR`
- `rs485.RX`
- `rs485.TX`
- `USB.D_N`
- `USB.D_P`

### <a id="sec-2-3"></a> **[2.3 Interconexion con bloques](#indice-2-3)**

Con este contenido no es posible reconstruir de forma fiable:

- el diagrama de bloques visible en el esquematico Top
- la jerarquia entre bloques
- las alimentaciones globales
- la interconexion estructural completa de la tarjeta
- ni la arquitectura general del sistema a partir de esta hoja aislada

### <a id="sec-2-4"></a> **[2.4 Observaciones](#indice-2-4)**

Conclusion de esta fase:

- el formato del netlist y el contenido exportado de `Sheet01_Top.NET` no son suficientes para realizar una revision funcional completa de la hoja Top de forma aislada
- esta hoja no define circuiteria nueva ni permite reconstruir por si sola los detalles internos de cada bloque
- una vez revisadas las demas hojas, la `Top` puede interpretarse de forma valida como hoja de interconexion global del sistema
- las seÃ±ales globales visibles en esta hoja son coherentes con la arquitectura general reconstruida de la tarjeta:
  - `MIC1..MIC4`
  - `I2C.SCL`, `I2C.SDA`
  - `ACC-MAG.INT1`, `ACC-MAG.INT2`, `ACC-MAG.INT_MAG`
  - `rs485.DIR`, `rs485.RX`, `rs485.TX`
  - `USB.D_P`, `USB.D_N`
- por tanto, el valor principal de esta hoja dentro de la revision es confirmar la interconexion logica entre bloques ya analizados
- su revision detallada sigue requiriendo el esquematico Top original si se quiere recuperar el contexto visual del diagrama de bloques o la estructura jerarquica completa

---

## <a id="sec-3"></a> **[3. Revision del microcontrolador (Sheet02)](#indice-3)**

### <a id="sec-3-1"></a> **[3.1 Alcance](#indice-3-1)**

La revision de esta hoja se ha iniciado a partir del netlist y del BOM. En esta fase se ha contrastado tambien la asignacion de pines con la exportacion de `STM32CubeMX`.

### <a id="sec-3-2"></a> **[3.2 Alimentacion y desacoplo](#indice-3-2)**

El componente principal del bloque es:

- `U1 = STM32G473CET6`

El netlist muestra una separacion clara entre dominio digital y dominio analogico:

- alimentacion digital a `+3.3V` sobre:
  - `VBAT`
  - `VDD` pines `24`, `36`, `48`
- masas digitales en:
  - `VSS` pines `23`, `35`, `47`
- dominio analogico independiente:
  - `VDDA`
  - `VREF`
  - `VSSA = AGND`

La distribucion observada es:

- `+3.3V -> L1 -> VDDA -> L2 -> VREF`
- `GND -> L3 -> AGND`

Esto sugiere una intencion explicita de aislar el dominio analogico del digital mediante ferritas:

- `L1` desacopla `VDDA` desde la alimentacion principal
- `L2` separa adicionalmente `VREF` respecto de `VDDA`
- `L3` crea una referencia `AGND` separada para `VSSA`

Los condensadores visibles en el bloque son coherentes con una mezcla de desacoplo local y filtrado:

- `100 nF`
- `1 uF`
- `10 nF`
- `4.7 uF`

En esta fase, la topologia de alimentacion del microcontrolador y de su dominio analogico parece razonable y deliberada.

### <a id="sec-3-3"></a> **[3.3 Clock, reset y debug](#indice-3-3)**

La red de `RESET` esta formada por:

- `R2 = 10k` como pull-up a `+3.3V`
- `SW1` como pulsador a `GND`
- `C12 = 100 nF`
- salida al conector de depuracion

Esta implementacion es la habitual para `NRST` y resulta coherente.

La red de `BOOT0` aparece como:

- `R3 = 10k` a `GND`
- pin `PB8/BOOT0`

Tambien esta implementacion resulta coherente para fijar el arranque normal desde memoria Flash.

La interfaz de depuracion visible en el netlist incluye:

- `PA13 = SWDIO`
- `PA14 = SWCLK`
- `NRST`
- `+3.3V`
- `GND`

La cabecera `J1` contiene por tanto una interfaz `SWD` razonable para programacion y depuracion.

Observacion importante de esta fase:

- en el netlist no aparece ningun cristal externo ni red HSE/LSE asociada al microcontrolador

Esto no implica por si mismo un error, pero condicionaba la lectura funcional de algunos pines hasta contrastarlo con `STM32CubeMX`.

### <a id="sec-3-4"></a> **[3.4 ADC, perifericos e interfaces](#indice-3-4)**

El mapeo funcional visible en el netlist incluye:

- `USB`
  - `PA11 = USB.D_N`
  - `PA12 = USB.D_P`
- `RS485`
  - `PA1 = rs485.DIR`
  - `PA2 = rs485.TX`
  - `PA3 = rs485.RX`
- `I2C`
  - `PA15 = I2C.SCL`
  - `PB7 = I2C.SDA`
- interrupciones del sensor `LSM303AGR`
  - `PB4 = ACC-MAG.INT1`
  - `PB5 = ACC-MAG.INT2`
  - `PB6 = ACC-MAG.INT_MAG`
- salidas expuestas como `DAC`
  - `PA4 = DAC1`
  - `PA5 = DAC2`
- entradas de audio
  - `PF0 = MIC1`
  - `PA0 = MIC2`
  - `PB11 = MIC3`
  - `PB12 = MIC4`
- LED de usuario
  - `PB0 = LED`

Este reparto de seÃ±ales es coherente con los bloques perifericos ya revisados.

### <a id="sec-3-5"></a> **[3.5 Observaciones](#indice-3-5)**

Tras contrastar la hoja con la exportacion de `STM32CubeMX` ubicada en `Hardware/bin_pcb/22_STM32CubeMX/SensorBoard.txt`, se confirman los siguientes puntos:

- `PA11` y `PA12` estan configurados como `USB_DM` y `USB_DP`
- `PA1`, `PA2` y `PA3` estan configurados como `USART2_DE`, `USART2_TX` y `USART2_RX`
- `PA15` y `PB7` estan configurados como `I2C1_SCL` e `I2C1_SDA`
- `PB4`, `PB5` y `PB6` se usan para `MAG_INT1`, `MAG_INT2` y `MAG_INT`
- `PA4` y `PA5` se usan como `DAC1_OUT1` y `DAC1_OUT2`
- `PB0` se usa como salida `LED`
- `PA9` y `PA10` quedan asignados a `USART1_TX` y `USART1_RX`
- `PF0-OSC_IN` aparece configurado como `ADC1_IN10`

Por tanto:

- no se esta utilizando oscilador externo en `PF0`
- el uso de `PF0/OSCIN` como entrada `MIC1` es coherente con la configuracion real del microcontrolador

En esta fase no se observan discrepancias graves entre el netlist del microcontrolador y la configuracion exportada desde `STM32CubeMX`.

Quedan abiertos para una segunda pasada mas fina:

- revisar con mas detalle si la estrategia de reloj basada en oscilador interno es la mas adecuada para los requisitos temporales reales del sistema
- comprobar si falta alguna documentacion explicita de las etiquetas funcionales en las entradas analogicas `MIC1..MIC4`

---

## <a id="sec-4"></a> **[4. Revision del bloque Power (Sheet03)](#indice-4)**

### <a id="sec-4-1"></a> **[4.1 Alcance](#indice-4-1)**

La hoja `Sheet03_Power.NET` no representa una arquitectura de potencia compleja, sino un subbloque simple de regulacion local.

### <a id="sec-4-2"></a> **[4.2 Topologia general](#indice-4-2)**

El netlist muestra una topologia compatible con un regulador lineal de 3 pines:

- entrada `VCC`
- salida `+3.3V`
- referencia `GND`

Los componentes visibles en la hoja son:

- `U2`
- `D1`
- `C13`, `C14`
- `C15`, `C16`

Interpretacion funcional preliminar:

- `U2` actua como regulador lineal desde `VCC` hacia `+3.3V`
- `C13` y `C14` forman el desacoplo de entrada
- `C15` y `C16` forman el desacoplo de salida
- `D1` aparece entre `VCC` y `GND`, con funcion probable de proteccion o clamp en la entrada

### <a id="sec-4-3"></a> **[4.3 Regulacion y distribucion](#indice-4-3)**

El contraste con el BOM permite identificar los componentes principales:

- `U2` = `LD1117DT33CTR`
  - descripcion: regulador lineal de `3.3V`
  - fabricante: `STMicroelectronics`
- `C13`, `C15`
  - `100uF`
  - tantalio
  - `16V`
- `C14`, `C16`
  - `100nF`
  - ceramicos X7R
  - `100V`

Con esta informacion, la lectura tecnica del bloque es coherente con una regulacion lineal local de `VCC` a `+3.3V`.

### <a id="sec-4-4"></a> **[4.4 Protecciones y observaciones](#indice-4-4)**

El BOM muestra una incoherencia en la identificacion del diodo `D1`:

- en una columna aparece `B140HW-7`
- en otra aparece `B360A-13-F`

Por tanto, debe dejarse constancia de que existe una errata o inconsistencia documental asociada al parametro de identificacion del diodo Schottky.

En esta fase, la conclusion prudente es:

- la topologia del bloque Power es clara y funcionalmente coherente
- `U2` queda identificado con suficiente confianza como regulador lineal de `3.3V`
- `D1` debe verificarse mas adelante contra el esquematico o la libreria original para cerrar con precision su referencia real

---

## <a id="sec-5"></a> **[5. Revision del bloque Audio (Sheet04)](#indice-5)**

### <a id="sec-5-1"></a> **[5.1 Alcance](#indice-5-1)**

SÃ­, en `Sheet04_Audio.NET` ya sale bastante mÃ¡s informaciÃ³n Ãºtil. La lectura provisional de esta hoja es la siguiente.

El bloque de audio parece estar formado por `4` canales practicamente identicos de acondicionamiento analogico para microfono:

- `U7`, `U8`, `U9`, `U10` son `MAX4466EXK+T`
- `MIC1` a `MIC4` son conectores de `3 pines`
- `D3` a `D6` son TVS `AQ4020-01FTG-C`
- la alimentacion analogica del bloque es `VDDA`
- la referencia analogica es `AGND`

### <a id="sec-5-2"></a> **[5.2 Topologia de entrada y acondicionamiento](#indice-5-2)**

La topologia que se deja reconstruir para cada canal es bastante clara.

Desde `VDDA` se genera una alimentacion filtrada para el microfono:

- `R13/R14/R27/R28 = 510R`
- `C22/C23/C32/C33 = 4.7 uF`

Eso parece un filtrado RC local antes de polarizar cada entrada.

La linea que va al conector de microfono lleva proteccion y desacoplo:

- `R15/R17/R29/R31 = 1k1`
- `R21/R22/R35/R36 = 10R`
- `D3/D4/D5/D6` a `GND`
- `C26/C27/C36/C37 = 33 nF`

Esto sugiere una entrada protegida y filtrada antes de entrar al amplificador.

La entrada no inversora del `MAX4466` esta acoplada en AC y polarizada a punto medio:

- `R16/R18/R30/R32 = 1M` a `VDDA`
- `R23/R25/R37/R39 = 1M` a `AGND`
- `C26/C27/C36/C37 = 33 nF` entre la linea de microfono y `IN+`

Eso encaja con una polarizacion a aproximadamente `VDDA/2` para poder amplificar seÃ±al AC con alimentacion simple.

### <a id="sec-5-3"></a> **[5.3 Ganancia, filtrado y salida al ADC](#indice-5-3)**

La entrada inversora implementa la realimentacion del amplificador:

- `R19/R20/R33/R34 = 1M`
- `R24/R26/R38/R40 = 1k`
- `C24/C25/C34/C35 = 100 pF`
- `C28/C30/C38/C40 = 1 uF`

Esto parece una realimentacion no inversora con respuesta en frecuencia moldeada, no solo una ganancia plana.

La conclusion tecnica provisional seria:

- la hoja `Audio` implementa un front-end analogico de `4` microfonos
- cada canal incluye:
  - filtrado y polarizacion de la linea de microfono
  - proteccion ESD/TVS
  - acoplo AC
  - polarizacion a punto medio
  - preamplificacion con `MAX4466`
  - salida analogica independiente `MIC1..MIC4` hacia el resto del sistema

#### Analisis preliminar de la topologia del filtro por canal

Si se analiza un canal individual, la topologia puede separarse en tres subbloques:

1. polarizacion filtrada del microfono
2. acoplo AC hacia la entrada no inversora
3. red de realimentacion dependiente de la frecuencia

##### 1. Polarizacion del microfono

La red formada por `R13 = 510R` y `C22 = 4.7 uF` es compatible con un filtrado RC local de la linea de polarizacion del microfono.

$$
f = \frac{1}{2 \pi R C}
$$

$$
f = \frac{1}{2 \pi \cdot 510 \cdot 4.7 \times 10^{-6}} \approx 66 \text{ Hz}
$$

Esta red no parece ser el filtro principal de audio, sino un desacoplo local de la alimentacion o bias del microfono.

##### 2. Acoplo AC y polarizacion de la entrada no inversora

La seÃ±al del microfono entra al pin `IN+` del `MAX4466` a traves de `C26 = 33 nF`. Esa entrada queda polarizada mediante:

- `R16 = 1M` hacia `VDDA`
- `R23 = 1M` hacia `AGND`

$$
R_{eq} = R16 \parallel R23 = \frac{1M \cdot 1M}{1M + 1M} = 500k\Omega
$$

$$
f_{HP,in} = \frac{1}{2 \pi R_{eq} C26}
$$

$$
f_{HP,in} = \frac{1}{2 \pi \cdot 500 \times 10^3 \cdot 33 \times 10^{-9}} \approx 9.6 \text{ Hz}
$$

Esto encaja con un acoplo AC de muy baja frecuencia destinado a bloquear la componente continua y centrar la seÃ±al alrededor de `VDDA/2`.

##### 3. Red de realimentacion y respuesta en frecuencia

La entrada inversora utiliza:

- `R19 = 1M` desde la salida a `IN-`
- `C24 = 100 pF` en paralelo con `R19`
- `R24 = 1k` desde `IN-` hacia la red inferior
- `C28 = 1 uF` desde esa red a `AGND`

$$
A_{mid} \approx 1 + \frac{R19}{R24} = 1 + \frac{1M}{1k} \approx 1001
$$

$$
20 \log_{10}(1001) \approx 60 \text{ dB}
$$

$$
f_{low} = \frac{1}{2 \pi R24 \, C28}
$$

$$
f_{low} = \frac{1}{2 \pi \cdot 1 \times 10^3 \cdot 1 \times 10^{-6}} \approx 159 \text{ Hz}
$$

$$
f_{high} = \frac{1}{2 \pi R19 \, C24}
$$

$$
f_{high} = \frac{1}{2 \pi \cdot 1 \times 10^6 \cdot 100 \times 10^{-12}} \approx 1.59 \text{ kHz}
$$

Por tanto, la interpretacion provisional de un canal es la de un preamplificador con respuesta moldeada en frecuencia:

- acoplo pasa-altos de entrada alrededor de `9.6 Hz`
- incremento de la ganancia util a partir de aproximadamente `159 Hz`
- caida de ganancia en alta a partir de aproximadamente `1.59 kHz`

$$
H(s) \approx H_{acoplo}(s) \cdot H_{amp}(s)
$$

$$
H_{acoplo}(s) \approx \frac{s / \omega_1}{1 + s / \omega_1}
$$

$$
f_1 \approx 9.6 \text{ Hz}
$$

$$
H_{amp}(s) \approx \left(1 + \frac{R_f}{R_g}\right)
\cdot \frac{s / \omega_2}{1 + s / \omega_2}
\cdot \frac{1}{1 + s / \omega_3}
$$

$$
R_f = 1M\Omega,\quad R_g = 1k\Omega
$$

$$
f_2 \approx 159 \text{ Hz}, \quad f_3 \approx 1.59 \text{ kHz}
$$

En esta fase, la lectura mas razonable es que cada canal se comporta aproximadamente como un pasa-banda para seÃ±al de audio util, aunque la funcion de transferencia exacta aun deberia contrastarse con un analisis mas formal o con simulacion.

#### Estimacion aproximada de la ganancia en la banda de paso

$$
A_v(s)=1+\frac{Z_f}{Z_g}
$$

$$
Z_f = R_{19} \parallel \frac{1}{sC_{24}} = \frac{R_{19}}{1+sR_{19}C_{24}}
$$

$$
Z_g = R_{24} + \frac{1}{sC_{28}} = \frac{1+sR_{24}C_{28}}{sC_{28}}
$$

$$
A_v(s)=1+\frac{sR_{19}C_{28}}{(1+sR_{19}C_{24})(1+sR_{24}C_{28})}
$$

Para los valores del canal:

- `R19 = 1 MOhm`
- `C24 = 100 pF`
- `R24 = 1 kOhm`
- `C28 = 1 uF`

$$
\tau_h = R_{19}C_{24} = 10^{-4}\;s
$$

$$
\tau_l = R_{24}C_{28} = 10^{-3}\;s
$$

$$
\omega_{pk}=\frac{1}{\sqrt{\tau_h\tau_l}}
$$

$$
f_{pk}=\frac{1}{2\pi\sqrt{\tau_h\tau_l}}
$$

$$
f_{pk}\approx \frac{1}{2\pi\sqrt{10^{-4}\cdot10^{-3}}}\approx 503\;Hz
$$

$$
\left|\frac{Z_f}{Z_g}\right|_{pk}\approx
\frac{R_{19}}{R_{24}}\cdot\frac{\tau_l}{\tau_h+\tau_l}
$$

$$
\left|\frac{Z_f}{Z_g}\right|_{pk}\approx
1000\cdot\frac{10^{-3}}{10^{-4}+10^{-3}}\approx 909
$$

$$
A_{v,pk}\approx 1+909 \approx 910\;V/V
$$

$$
G_{pk}=20\log_{10}(910)\approx 59.2\;dB
$$

$$
A_{mid}\approx 1+\frac{R_{19}}{R_{24}}=1001
$$

$$
G_{mid}\approx 20\log_{10}(1001)\approx 60.0\;dB
$$

La interpretacion practica es que el canal presenta:

- una frecuencia de pico en torno a `503 Hz`
- una ganancia maxima aproximada de `910 V/V`
- una ganancia maxima aproximada de `59.2 dB`

Estos resultados son ademas coherentes con las simulaciones y con las medidas obtenidas en la pestaÃ±a `transfer function` de la aplicacion Python.

#### Limitacion introducida por el GBW del MAX4466

Segun el datasheet del `MAX4466`, este modelo:

- tiene una ganancia-ancho de banda (`GBW`) de `600 kHz`
- no es estable a ganancia unitaria
- requiere una ganancia minima estable de `+5 V/V`

$$
GBW = 600 \text{ kHz}
$$

$$
f_{opamp} \approx \frac{GBW}{A_v}
$$

$$
A_{v,pk} \approx 910 \text{ V/V}
$$

$$
f_{opamp} \approx \frac{600000}{910} \approx 659 \text{ Hz}
$$

$$
A_{mid} \approx 1001
$$

$$
f_{opamp} \approx \frac{600000}{1001} \approx 599 \text{ Hz}
$$

La conclusion practica es que el `GBW` del `MAX4466` limita de forma directa la funcion de transferencia real del canal.

Esto implica que:

- la respuesta del circuito no depende solo de la red RC externa
- la banda util real queda condicionada tambien por la ganancia finita del operacional
- la limitacion del operacional aparece en el mismo orden de magnitud que la frecuencia del pico estimado del filtro, alrededor de `503 Hz`

Esta observacion es coherente con los resultados obtenidos tanto en simulacion como en las medidas realizadas con la pestaÃ±a `transfer function`.

#### Comparacion preliminar entre `MAX4466` y `LMV651`

Como posible mejora futura de esta etapa se ha considerado el reemplazo del `MAX4466` por el `LMV651`, manteniendo encapsulado `SC70-5` y compatibilidad de pinout en alimentacion simple.

| Parametro | `MAX4466` | `LMV651` | Observacion |
|---|---:|---:|---|
| `GBW` | `600 kHz` | `12 MHz` | Ventaja clara para `LMV651` |
| `Consumo quiescente` | `24 uA` | `116 uA` | Ventaja para `MAX4466` |
| `Ruido de tension` | `80 nV/sqrt(Hz)` | `17 nV/sqrt(Hz)` | Ventaja clara para `LMV651` |
| `Slew rate` | `0.3 V/us` | `3.0 V/us` | Ventaja clara para `LMV651` |
| `Estabilidad` | `Av >= 5` | `ganancia unidad` | Ventaja para `LMV651` |
| `Rango de alimentacion` | `2.4 V a 5.5 V` | `2.7 V a 5.5 V` | Ambos validos a `3.3 V` |
| `Salida rail-to-rail` | `Si` | `Si` | Equivalente en esta aplicacion |
| `Offset de entrada` | `~1 mV tipico` | `0.1 mV tipico`, `+-1.5 mV max` | El `LMV651` parece mejor en valor tipico |
| `CMRR / PSRR` | `126 dB / 112 dB` | `100 dB / 95 dB` | Ventaja para `MAX4466` |
| `Encapsulado y pinout` | `SC70-5` | `SC70-5` | Compatibles para sustitucion fisica |

La lectura practica de esta comparacion es la siguiente:

- el `MAX4466` esta claramente mas optimizado para micropotencia que para ancho de banda
- el `LMV651` ofrece una mejora muy importante en `GBW`, ruido y `slew rate`
- el precio a pagar es un consumo superior, aunque sigue siendo bajo en terminos absolutos
- para una futura revision de la tarjeta, el `LMV651` aparece como un candidato serio si la prioridad es mejorar la banda util y permitir ganancias mas altas sin estrangular la respuesta en frecuencia

### <a id="sec-5-4"></a> **[5.4 Observaciones](#indice-5-4)**

Hay ademas un detalle que conviene dejar marcado para una revision mas fina mas adelante:

- los TVS van a `GND`, mientras que la parte analogica del amplificador referencia a `AGND`
- esto no implica necesariamente un fallo, pero si es un punto a comprobar en esquema y layout, porque el camino de retorno de transitorios y la union `GND/AGND` puede ser relevante para ruido

En esta fase no se registra todavia como hallazgo, sino como observacion abierta.

---

## <a id="sec-6"></a> **[6. Revision del bloque RS485 (Sheet05)](#indice-6)**

### <a id="sec-6-1"></a> **[6.1 Alcance](#indice-6-1)**

La revision de esta hoja se ha iniciado y, en esta fase, ya permite reconstruir con bastante claridad la topologia general del interfaz RS-485.

### <a id="sec-6-2"></a> **[6.2 Transceiver y niveles logicos](#indice-6-2)**

El componente principal del bloque es:

- `U3 = MAX3485ESA+T`

Se trata de un transceptor `RS-485 half-duplex` alimentado a `+3.3V`.

La interconexion logica con el microcontrolador es la siguiente:

- `DI` recibe la seÃ±al `rs485.TX`
- `RO` entrega la seÃ±al recibida hacia `rs485.RX` a traves de `R6 = 0R`
- `DE` se controla con la seÃ±al `rs485.DIR`
- `\RE` queda forzado a nivel bajo mediante `R10 = 1k` a `GND`

Esto implica que el receptor queda permanentemente habilitado, mientras que el driver se conmuta mediante la seÃ±al `rs485.DIR`.

### <a id="sec-6-3"></a> **[6.3 Terminacion, bias y protecciones](#indice-6-3)**

En la parte de linea diferencial se observa la siguiente red:

- `R5 = 120R` entre `A` y `B`
- `R4 = 1k` desde `+3.3V` hacia `A`
- `R9 = 1k` desde `B` hacia `GND`
- `R7 = 10R` en serie con `A`
- `R8 = 10R` en serie con `B`
- `D2 = DESD5V0L2BTQ-7`

Interpretacion funcional preliminar:

- `R5 = 120R` actua como terminacion clasica del bus `RS-485`
- `R4` y `R9` forman una red de bias o failsafe para fijar el estado del bus en reposo
- `R7` y `R8` introducen un pequeno desacoplo serie entre el transceptor y la linea externa
- `D2` proporciona proteccion TVS/ESD entre las lineas diferenciales y `GND`

La conexion fisica exportada por el bloque se realiza mediante dos bornes:

- `X1`
  - `GND`
  - `A`
- `X2`
  - `B`
  - `VCC`

Esto sugiere que la interfaz externa no solo expone el par diferencial `A/B`, sino tambien `GND` y `VCC`, formando una salida de `4 hilos`.

### <a id="sec-6-4"></a> **[6.4 Observaciones](#indice-6-4)**

En esta fase, la conclusion provisional es:

- el bloque implementa una interfaz `RS-485 half-duplex` basada en `MAX3485`
- incorpora terminacion de linea
- incorpora red de bias en reposo
- incorpora proteccion TVS
- incorpora resistencias serie en la salida de linea
- exporta alimentacion junto con la comunicacion diferencial

#### Analisis preliminar de la red de bias del bus

El contraste con el datasheet del `MAX3485` permite fijar varios datos relevantes:

- el dispositivo admite hasta `32 transceivers on the bus`
- la resistencia minima de entrada del receptor es del orden de `12 kOhm`
- el receptor conmuta con una diferencia entre `A` y `B` del orden de `200 mV`
- el dispositivo incluye `fail-safe` para entradas abiertas, pero eso no sustituye una polarizacion robusta cuando el bus esta terminado

Si se considera unicamente la red local observada en la hoja:

- `R4 = 1 kOhm` desde `+3.3V` hacia `A`
- `R9 = 1 kOhm` desde `B` hacia `GND`
- `R5 = 120 Ohm` entre `A` y `B`

$$
I = \frac{3.3}{1000 + 120 + 1000} \approx 1.56 \text{ mA}
$$

$$
V_{AB} = I \cdot 120 \approx 0.1875 \text{ V} = 187.5 \text{ mV}
$$

Este valor queda ya por debajo de los `200 mV` que conviene considerar como nivel diferencial garantizado de conmutacion del receptor.

$$
120 \parallel 120 = 60 \text{ Ohm}
$$

$$
I = \frac{3.3}{1000 + 60 + 1000} \approx 1.60 \text{ mA}
$$

$$
V_{AB} = I \cdot 60 \approx 96 \text{ mV}
$$

Con doble terminacion, la polarizacion de reposo queda claramente por debajo del margen deseable. Si ademas se anade la carga de receptores conectados al bus, el sesgo diferencial disminuye aun mas.

La conclusion tecnica provisional es:

- la red de bias `1k / 1k` resulta muy justa incluso con una sola terminacion de `120 Ohm`
- con dos terminaciones tipicas de bus RS-485, la polarizacion en reposo pasa a ser claramente insuficiente
- el circuito puede funcionar en configuraciones cortas o poco cargadas
- pero como interfaz RS-485 general de bus multipunto, esta red de bias debe considerarse mejorable

#### Criterio de dimensionado recomendable para la red de bias

Para estimar valores de bias mas razonables, puede fijarse primero un caso de diseÃ±o conservador:

- `VCC = 3.3 V`
- una sola red de bias en todo el bus
- objetivo minimo de reposo:

$$
V_{AB,\ idle} \ge 200 \text{ mV}
$$

- objetivo recomendable con margen:

$$
V_{AB,\ idle} \approx 250 \text{ a } 300 \text{ mV}
$$

Si se usa una red simetrica:

- `Rpu` desde `3.3V` hacia `A`
- `Rpd` desde `B` hacia `GND`
- `Rpu = Rpd = R`

$$
V_{AB} = V_{CC}\frac{R_{eq}}{2R + R_{eq}}
$$

donde `Req` es la carga diferencial total vista por la red de bias.

##### Caso 1. Una sola terminacion de 120 Ohm

$$
R_{eq} \approx 120 \text{ Ohm}
$$

$$
R \le \frac{R_{eq}}{2}\left(\frac{V_{CC}}{V_{AB}} - 1\right)
$$

$$
R \le \frac{120}{2}\left(\frac{3.3}{0.25} - 1\right)
= 60(13.2 - 1) \approx 732 \text{ Ohm}
$$

En este caso, un valor como `680 Ohm` seria razonable.

##### Caso 2. Dos terminaciones de 120 Ohm

$$
120 \parallel 120 = 60 \text{ Ohm}
$$

$$
R \le \frac{60}{2}\left(\frac{3.3}{0.25} - 1\right)
= 30(12.2) \approx 366 \text{ Ohm}
$$

Aqui `680 Ohm` deja de ser valido. `390 Ohm` queda cerca del limite y `330 Ohm` ya pasa a ser una opcion mas razonable.

##### Caso 3. Dos terminaciones y hasta 32 nodos

$$
R_{IN,\ min} \approx 12 \text{ kOhm}
$$

$$
R_{rx} = \frac{12k}{32} = 375 \text{ Ohm}
$$

$$
R_{eq} = 60 \parallel 375 \approx 51.7 \text{ Ohm}
$$

$$
R \le \frac{51.7}{2}\left(\frac{3.3}{0.25} - 1\right)
\approx 315 \text{ Ohm}
$$

Esto deja bastante claro el margen real de distintos valores practicos:

- `390 Ohm / 390 Ohm`
  - solo seria razonable si el bus va a estar muy poco cargado
- `330 Ohm / 330 Ohm`
  - opcion equilibrada para `3.3V`
- `270 Ohm / 270 Ohm`
  - opcion mas conservadora con mayor margen frente a ruido y carga

Una estimacion rapida para el caso exigente `Req â‰ˆ 51.7 Ohm` da:

- con `390 Ohm`

$$
V_{AB} \approx 205 \text{ mV}
$$

- con `330 Ohm`

$$
V_{AB} \approx 240 \text{ mV}
$$

- con `270 Ohm`

$$
V_{AB} \approx 287 \text{ mV}
$$

La recomendacion practica derivada de este analisis seria:

- `1k / 1k` es una red demasiado debil para un bus RS-485 general
- `680 Ohm / 680 Ohm` solo puede aceptarse en casos ligeros o poco cargados
- `330 Ohm / 330 Ohm` es una opcion razonable y equilibrada
- `270 Ohm / 270 Ohm` ofrece un margen mejor si se quiere una solucion mas robusta

Ademas de los valores de bias, conviene dejar fijados dos criterios de arquitectura del bus:

- la terminacion de `120 Ohm` no deberia quedar fija salvo que esta placa vaya a estar siempre en un extremo del bus
- la red de bias deberia existir en un unico punto del bus, y no repetirse en todos los nodos

#### Compromiso entre robustez y consumo

La reduccion del valor de las resistencias de bias mejora la robustez del sesgo diferencial del bus, pero aumenta la corriente de reposo y, por tanto, el consumo de potencia.

$$
I \approx \frac{V_{CC}}{R_{pu} + R_{eq} + R_{pd}}
$$

Si `Rpu = Rpd = R`, al disminuir `R`:

- aumenta la corriente de reposo
- aumenta la potencia disipada en la red de bias
- aumenta la tension diferencial `V_{AB}` disponible en reposo
- mejora el margen frente al umbral del receptor y frente al ruido

Tomando como caso exigente:

$$
R_{eq} \approx 51.7 \text{ Ohm}
$$

se obtienen las siguientes corrientes aproximadas:

- con `1k / 1k`

$$
I \approx \frac{3.3}{1000 + 51.7 + 1000} \approx 1.61 \text{ mA}
$$

- con `330 / 330`

$$
I \approx \frac{3.3}{330 + 51.7 + 330} \approx 4.63 \text{ mA}
$$

- con `270 / 270`

$$
I \approx \frac{3.3}{270 + 51.7 + 270} \approx 5.58 \text{ mA}
$$

La potencia total consumida por la red de bias seria aproximadamente:

- con `1k / 1k`

$$
P \approx 3.3 \cdot 1.61 \text{ mA} \approx 5.3 \text{ mW}
$$

- con `330 / 330`

$$
P \approx 3.3 \cdot 4.63 \text{ mA} \approx 15.3 \text{ mW}
$$

- con `270 / 270`

$$
P \approx 3.3 \cdot 5.58 \text{ mA} \approx 18.4 \text{ mW}
$$

La conclusion practica es que el coste de consumo existe, pero no es desproporcionado si la red de bias se implementa en un unico punto del bus. El problema aparece si varios nodos incorporan simultaneamente su propia red de bias, ya que:

- el consumo total aumenta de forma innecesaria
- el comportamiento electrico del bus se degrada
- el criterio de polarizacion deja de estar controlado desde un unico punto

Por tanto, de cara a una nueva version de la tarjeta, la decision no deberia tomarse solo en funcion del valor aislado de las resistencias, sino del uso real previsto del sistema:

- longitud del cable
- numero de nodos
- numero de terminaciones efectivas
- nivel de ruido del entorno
- presupuesto total de consumo
- si el bus permanece energizado continuamente o solo de forma ocasional

Como criterio de ingenieria, esta parte del diseÃ±o debe tratarse como un compromiso entre robustez del enlace y consumo de reposo, no como una eleccion puramente local del esquema.

Quedan abiertos para una segunda pasada los siguientes puntos:

- comprobar si la terminacion de `120R` debe estar siempre montada o si deberia ser configurable segun la posicion del nodo dentro del bus
- recalcular valores de bias mas adecuados para garantizar una tension diferencial de reposo claramente superior a `200 mV`, con margen

---

## <a id="sec-7"></a> **[7. Revision del bloque Magnetometer (Sheet06)](#indice-7)**

### <a id="sec-7-1"></a> **[7.1 Alcance](#indice-7-1)**

La revision de esta hoja se ha iniciado. El bloque es relativamente simple desde el punto de vista de netlist, pero el cruce con el datasheet del `LSM303AGR` permite detectar un fallo real de conexion en la seleccion de interfaz.

### <a id="sec-7-2"></a> **[7.2 Alimentacion e interfaz](#indice-7-2)**

El netlist muestra:

- `U6 = LSM303AGR`
- `VDD` y `VDD_IO` conectados a `+3.3V`
- `R11` y `R12` como pull-up `I2C` de `4k7`
- `INT_1_XL`, `INT_2_XL` e `INT_MAG` exportadas al resto del sistema
- `C18 = 220 nF` conectado al pin `C1`
- `C19`, `C20`, `C21` como desacoplo de alimentacion

El cruce con el datasheet confirma varias conexiones correctas:

- el condensador del pin `C1` debe ser de `220 nF`
- `VDD` y `VDD_IO` pueden trabajar a `3.3V`
- en modo `I2C`, las lineas `SCL` y `SDA` deben llevar resistencias pull-up externas

Sin embargo, el datasheet tambien indica de forma explicita que, para usar la interfaz `I2C`, los pines:

- `CS_XL`
- `CS_MAG`

deben quedar atados a `VDD_IO`.

En el netlist de esta hoja no aparecen conectados ni el pin `2 = CS_XL` ni el pin `3 = CS_MAG`.

Por tanto, la conclusion tecnica es clara:

- el diseÃ±o de esta hoja deja sin fijar correctamente la seleccion de interfaz del `LSM303AGR`
- para uso en `I2C`, los pines `CS_XL` y `CS_MAG` deberian haberse conectado a `VDD_IO`
- tal como esta exportado el netlist, esta condicion no se cumple

Este punto debe registrarse como un fallo real de diseÃ±o de esquema/netlist.

### <a id="sec-7-3"></a> **[7.3 Integracion con el resto del sistema](#indice-7-3)**

En las placas ya fabricadas, este problema se resolvio a posteriori mediante un puente para llevar esos pines a `VDD_IO`.

Por tanto:

- el hardware pudo recuperarse mediante retrabajo
- pero la correccion no estaba contenida en la version original del esquema ni en el netlist revisado
- este tipo de error debe considerarse critico en una futura revision de la tarjeta, porque afecta directamente a la seleccion de interfaz y al funcionamiento basico del sensor

### <a id="sec-7-4"></a> **[7.4 Observaciones](#indice-7-4)**

Ademas del fallo anterior, el datasheet incluye una observacion importante de integracion fisica:

- corrientes superiores a `10 mA` deben mantenerse a varios milimetros del sensor para no degradar la medida magnetica por campos generados en pistas o conductores proximos

Este punto no se puede cerrar solo con el netlist y debera revisarse mas adelante contra el layout real del PCB.

---

## <a id="sec-8"></a> **[8. Revision del bloque USB (Sheet07)](#indice-8)**

### <a id="sec-8-1"></a> **[8.1 Alcance](#indice-8-1)**

La revision de esta hoja se ha iniciado. La topologia observada corresponde a una arquitectura basada en proteccion de `VBUS`, proteccion ESD en las lineas de datos y una etapa de conmutacion o aislamiento de alimentacion mediante MOSFET.

### <a id="sec-8-2"></a> **[8.2 Alimentacion USB y protecciones](#indice-8-2)**

El bloque principal de USB esta formado por:

- `J2`
  - conector `USB micro-B`
- `U11 = NCP361SNT1G`
  - proteccion de `VBUS` frente a sobretension y sobrecorriente
- `U12 = USBLC6-2SC6`
  - proteccion ESD de las lineas de datos
- `Q1 = RTR020P02HZGTL`
  - MOSFET P de alto lado
- `C42 = 100 nF`
  - desacoplo entre `VCC` y `GND`

La ruta de alimentacion se reconstruye de la siguiente forma:

- `VBUS` entra desde `J2` como `V_USB`
- pasa por `D7`
- entra a `U11` por el pin `IN`
- sale protegido por el pin `OUT`
- la salida protegida llega al drenador de `Q1`

El pin `#EN` de `U11` esta conectado a `GND`, por lo que el dispositivo queda habilitado de forma permanente.

La presencia de `Q1` sugiere una etapa de conmutacion de alto lado o una funcion de OR-ing simple entre la rama procedente del USB y la alimentacion interna `VCC`. La puerta del MOSFET se lleva a `GND` a traves de `R43 = 10R`, de modo que el transistor tiende a conducir y permite que la rama USB protegida alimente `VCC` bajo determinadas condiciones.

En el BOM, `R41` y `R42` aparecen como `0R` pero `Not Fitted`, lo que sugiere que esta parte del circuito se dejo como configuracion opcional o de depuracion, y no como camino principal obligatorio en la version montada.

### <a id="sec-8-3"></a> **[8.3 Lineas de datos](#indice-8-3)**

Las lineas de datos presentan una estructura clasica y coherente con una interfaz USB Full-Speed protegida:

- `D-` entra desde el conector como `D_N`
- `D+` entra desde el conector como `D_P`
- ambas lineas pasan por resistencias serie:
  - `R44 = 22R`
  - `R45 = 22R`
- despues alcanzan `U12`, que implementa la proteccion ESD
- desde `U12` salen hacia el resto de la tarjeta como:
  - `USB.D_N`
  - `USB.D_P`

Esta arquitectura encaja con una practica habitual:

- resistencias serie para acondicionamiento de integridad de seÃ±al
- TVS/ESD dedicado para proteger el microcontrolador o la logica interna frente a descargas externas

### <a id="sec-8-4"></a> **[8.4 Observaciones](#indice-8-4)**

En esta fase, la conclusion provisional es:

- la parte de proteccion de `VBUS` es coherente
- la parte de proteccion de `D+` y `D-` es coherente
- la etapa basada en `Q1` es compatible con una estrategia simple de convivencia entre alimentacion USB y alimentacion interna

Se detecta ademas un fallo de diseÃ±o en el tratamiento del pin `ID` del conector `USB micro-B`.

En el netlist:

- `J2` corresponde a un conector `USB micro-B`
- el pin `ID` de `J2` se conecta a `GND` mediante `R46 = 0R`

Para una interfaz `USB micro-B` utilizada como dispositivo USB convencional, el pin `ID` no deberia conectarse a masa, sino quedar sin conectar.

Por tanto, este punto debe registrarse como un fallo de diseÃ±o del esquema:

- la conexion `ID -> GND` no es la opcion correcta para un conector `micro-B` de uso normal como dispositivo
- introduce una configuracion impropia del pin `ID`
- no aporta valor funcional en el caso previsto y puede generar ambiguedad sobre el rol USB esperado

De cara a una futura version de la tarjeta:

- la resistencia `R46` deberia eliminarse del esquema o mantenerse como `Not Fitted`
- el pin `ID` del conector `micro-B` deberia quedar sin conexion

De cara a la version actual de la placa:

- conviene retirar `R46` para dejar el pin `ID` sin conectar

---

## <a id="sec-9"></a> **[9. Revision de interfaces entre bloques](#indice-9)**

Pendiente de consolidar en una segunda pasada usando el conjunto completo de hojas revisadas.

---

## <a id="sec-10"></a> **[10. Revision fisica de PCB](#indice-10)**

Pendiente. El netlist no aporta por si solo informacion suficiente sobre placement, distancias, retornos o proximidad entre dominios.

---

## <a id="sec-11"></a> **[11. Estado de la revision y proximos pasos](#indice-11)**

### <a id="sec-11-1"></a> **[11.1 Estado de la documentacion](#indice-11-1)**

- primera pasada de revision electrica completada sobre:
  - `Top`
  - `uC`
  - `Power`
  - `Audio`
  - `RS485`
  - `Magnetometer`
  - `USB`

### <a id="sec-11-2"></a> **[11.2 Revisiones pendientes](#indice-11-2)**

- revisar el layout fisico del `LSM303AGR`
- revisar placement y retornos de `Audio`, especialmente `AGND` frente a `GND`
- cerrar criterios definitivos de terminacion y bias de `RS485`
- revisar con mas detalle la estrategia de alimentacion USB mediante `Q1`
- consolidar la seccion de interfaces entre bloques

### <a id="sec-11-3"></a> **[11.3 Referencias tecnicas y normativas](#indice-11-3)**

- datasheets de:
  - `STM32G473CET6`
  - `LD1117DT33CTR`
  - `MAX4466`
  - `MAX3485`
  - `LSM303AGR`
  - `NCP361SNT1G`
  - `USBLC6-2SC6`

## <a id="sec-12"></a> **[12. Notas abiertas](#indice-12)**

- El netlist por si solo da conectividad, no geometria fisica del PCB.
- Para revisar placement, retornos, ruido y proximidad entre dominios hara falta consultar layout o capturas/medidas reales.
- Conviene mantener este documento como registro incremental de cada hoja revisada.
