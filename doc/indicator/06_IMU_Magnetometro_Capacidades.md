<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [06 - Capacidades IMU / Magnetómetro Indicator](./00_indicator.md)

Este documento resume las capacidades actuales de la IMU/magnetómetro en la tarjeta STM32F103 Indicator y las compara con la implementación ACC/MAG existente en la tarjeta STM32G473-SENSOR. También recoge funciones del HMC5883L que todavía no están implementadas, y añade el plan de bring-up para la variante de tarjeta con chip discreto QMC5883P.

En la placa Indicator, el término **IMU** se usa de forma práctica para referirse al bloque de orientación/magnetómetro. El hardware actual no usa una IMU completa con acelerómetro integrado: existen pruebas con un módulo externo tipo GY-273/HMC5883L o similar conectado por I2C, y una variante de tarjeta con el QMC5883P discreto montado como `U13`.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estado Actual en Indicator](#sec-1)
<a id="indice-1-1"></a> [1.1 Hardware real](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 Firmware actual](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 Comandos disponibles](#sec-1-3)<br>
<a id="indice-1-4"></a> [1.4 GUI PyIndicator](#sec-1-4)<br>
<a id="indice-1-5"></a> [1.5 Variante discreta QMC5883P](#sec-1-5)<br>

### <a id="indice-2"></a> [2. Comparación con STM32G473-SENSOR](#sec-2)
<a id="indice-2-1"></a> [2.1 Sensor y alcance funcional](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Comandos y protocolo](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 GUI ACC/MAG](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Funciones HMC5883L Pendientes y Útiles](#sec-3)
<a id="indice-3-1"></a> [3.1 Configuración runtime](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Lecturas y unidades físicas](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Heading y calibración](#sec-3-3)<br>
<a id="indice-3-4"></a> [3.4 Diagnóstico, estado y robustez](#sec-3-4)<br>
<a id="indice-3-5"></a> [3.5 Soporte de módulos alternativos](#sec-3-5)<br>
<a id="indice-3-6"></a> [3.6 Bring-up QMC5883P discreto](#sec-3-6)<br>

### <a id="indice-4"></a> [4. Roadmap Recomendado](#sec-4)
### <a id="indice-5"></a> [5. Referencias](#sec-5)

</div>

---

<a id="sec-1"></a>
## **[1. Estado Actual en Indicator](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 Hardware real](#indice-1-1)**

La hoja IMU original del PCB estaba pensada para montar un magnetómetro discreto (`U13`) con sus componentes auxiliares (`R36`, `R37`, `R13`, `C43..C46`). En una de las tarjetas de pruebas esos componentes no están montados porque se usa un módulo externo. En otra tarjeta sí se ha montado el chip discreto `QMC5883P`.

La conexión real usa un módulo externo tipo GY-273/HMC5883L o similar:

| Señal módulo | Señal Indicator | Uso |
|--------------|-----------------|-----|
| `VCC` | `+3.3V` recomendado | Alimentación |
| `GND` | `GND` | Masa común |
| `SCL` | `PB6 / I2C.SCL` | Clock I2C |
| `SDA` | `PB7 / I2C.SDA` | Data I2C |
| `DRDY` / `INT` si existe | `PB5 / MAG_INT` opcional | Data-ready / interrupción |

El firmware actual no usa `MAG_INT`: las lecturas se hacen por polling.

Punto importante: muchos módulos vendidos como GY-273/HMC5883L pueden montar realmente QMC5883L. La identificación fiable es por I2C:

| Chip | Dirección 7-bit típica | Identificación |
|------|------------------------|----------------|
| HMC5883L | `0x1E` | ID `H43` en registros `0x0A..0x0C` |
| QMC5883L | `0x0D` | Registros y protocolo distintos |
| QMC5883P | `0x2C` | `CHIPID=0x80` en registro `0x00` |

<a id="sec-1-2"></a>
### **[1.2 Firmware actual](#indice-1-2)**

La funcionalidad actual se reparte entre varias versiones:

| Versión | Capacidades IMU / magnetómetro |
|---------|--------------------------------|
| `Indicator02` | Inicialización de I2C1 y escaneo/detección del dispositivo en el bus I2C. |
| `Indicator03` | Driver HMC5883L integrado con estructura componente/BSP/aplicación y menú UART. |
| `Indicator04` | Interfaz por comandos para inicializar, leer ID, leer `XYZ` raw y calcular heading básico. |

Capas implementadas:

| Capa | Archivos | Estado |
|------|----------|--------|
| Componente HMC5883L | `Drivers/BSP/Components/hmc5883l/hmc5883l.c/.h` | Implementado para init, deinit, read ID, read status y read XYZ raw. |
| BSP Indicator magnetómetro | `Drivers/BSP/STMF103C8_Indicator/stm32f103_indicator_magnetometer.c/.h` | Implementado para init, read XYZ raw, read XYZ gauss, read status, reset e ID. |
| Algoritmo heading | `Indicator04/Algorithm/Src/mag_calc.c` | Integrado desde `Sensor01` para cálculo `atan2f` y normalización `0..359`. |
| Comandos Indicator04 | `Indicator04/Commands/Src/magnetometer.c` | Implementado para `MagInit`, `ReadMagID`, `ReadMag` y `ReadHead`. |

Configuración por defecto actual:

| Parámetro | Valor actual |
|-----------|--------------|
| Dirección I2C HMC5883L | `0x1E` (7-bit) |
| `Configuration Register A` | `0x70` (`8` muestras promediadas, `15 Hz`, medición normal) |
| `Configuration Register B` | `0x20` (ganancia `±1.3 Ga`, `1090 LSB/Gauss`) |
| `Mode Register` | `0x00` (continuous-measurement mode) |

<a id="sec-1-3"></a>
### **[1.3 Comandos disponibles](#indice-1-3)**

En `Indicator04` están disponibles:

| Comando | Respuesta esperada | Descripción |
|---------|--------------------|-------------|
| `MagInit` | `[MagInit,ok,END]` o `[MagInit,err=init_failed,END]` | Detecta ID HMC5883L y configura el magnetómetro. |
| `ReadMagID` | `[ReadMagID,a=0x48,b=0x34,c=0x33,id=H43,END]` | Lee los registros de identificación. |
| `ReadMag` | `[ReadMag,x=<raw>,y=<raw>,z=<raw>,status=0xNN,END]` | Lee los ejes raw y el registro de estado. |
| `ReadHead` | `[ReadHead,deg=<0..359>,END]` o `[ReadHead,err=<motivo>,END]` | Calcula heading básico con `atan2f` sobre los ejes `X/Y`. |

Limitaciones actuales:

*   `ReadMag` devuelve cuentas raw, no Gauss.
*   `ReadMag` reinicializa el HMC5883L antes de leer; si se añade `SetMag`, conviene evitar esa reinicialización automática para no sobrescribir la configuración runtime.
*   No existe todavía comando `SetMag`.
*   No existe todavía comando explícito para `ReadMagStatus`, `MagReset` o self-test.
*   La lectura `XYZ` del componente se hace mediante lecturas individuales de registros, no como una lectura burst de los 6 bytes.
*   `ReadHead` no aplica todavía calibración real ni compensación de inclinación; puede requerir invertir ejes o añadir offset según la orientación mecánica final del módulo.

<a id="sec-1-4"></a>
### **[1.4 GUI PyIndicator](#indice-1-4)**

La aplicación `PyIndicator` ya tiene:

*   Pestaña de consola serie.
*   Pestaña de LEDs funcionando con el comando `led`.
*   Pestaña ACC/MAG heredada de `PySensor2`, pendiente de adaptación.

Compatibilidad actual de la pestaña ACC/MAG heredada:

| Elemento GUI heredado | Estado frente a Indicator04 |
|-----------------------|-----------------------------|
| `ReadMag` | Compatible en formato básico (`x`, `y`, `z`). |
| Conversión MAG raw -> Gauss | Debe ajustarse: HMC5883L en ganancia `±1.3 Ga` usa `1 / 1090 = 0.000917... Gauss/LSB`, no `0.0015`. |
| `ReadAcc_g` | No aplica: Indicator no tiene acelerómetro. |
| `ReadHead` | Implementado en firmware y parseado por la pestaña. |
| `SetMag` | Aún no implementado en firmware. |
| `SetAcc` | No aplica. |
| `MagInit` / `ReadMagID` | Existen en firmware, pero la pestaña heredada no los expone todavía. |

<a id="sec-1-5"></a>
### **[1.5 Variante discreta QMC5883P](#indice-1-5)**

La tarjeta con `U13 = QMC5883P` se debe tratar como una variante distinta de la tarjeta con módulo externo. Según la revisión de netlist y BOM, la parte útil del circuito para QMC5883P es:

| Señal / componente | Uso en QMC5883P |
|--------------------|-----------------|
| `U13.1 SCK/SCL` | Clock I2C hacia `PB6 / I2C.SCL` |
| `U13.16 SDA` | Data I2C hacia `PB7 / I2C.SDA` |
| `U13.2 VDD` | Alimentación `+3.3V`, compatible con el rango `2.5V..3.6V` |
| `U13.9`, `U13.11` | Masa |
| `U13.10 C1` + `C46` | Reservoir capacitor, `4.7 µF` según BOM |
| `R36`, `R37` | Pull-ups I2C de `SDA` y `SCL`, `4.7 kΩ` según BOM |
| `C43`, `C44` | Desacoplos de alimentación |

En esta variante no se han montado `R13` ni `C45`, lo cual es correcto para QMC5883P porque conectaban pines `NC`. La conexión `MAG_INT/PB5` tampoco se debe usar para QMC5883P: el estado `DRDY` se lee por I2C en el registro `09H`, no por un pin dedicado.

El primer objetivo de firmware no debe ser todavía crear un driver completo, sino confirmar que el chip responde:

```text
direccion I2C 7-bit esperada: 0x2C
registro CHIPID: 0x00
valor esperado: 0x80
```

---

<a id="sec-2"></a>
## **[2. Comparación con STM32G473-SENSOR](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Sensor y alcance funcional](#indice-2-1)**

La documentación actual de `doc/sensor` describe la placa STM32G473-SENSOR con sensor **LSM303AGR**, que integra acelerómetro 3D y magnetómetro 3D.

Comparación:

| Área | STM32G473-SENSOR / LSM303AGR | STM32F103 Indicator / HMC5883L |
|------|------------------------------|--------------------------------|
| Acelerómetro | Sí (`ReadAcc`, `ReadAcc_g`, `SetAcc`) | No disponible en el HMC5883L. |
| Magnetómetro | Sí (`ReadMag`, `SetMag`) | Sí (`ReadMag`, init fijo actual). |
| Heading | Sí (`ReadHead`) | Pendiente. |
| Configuración runtime | Sí, para ACC y MAG | Pendiente para MAG. |
| GUI | Pestaña ACC/MAG completa | Pestaña heredada, pendiente de adaptar a solo magnetómetro + heading. |
| Conversión unidades | ACC en g, MAG a Gauss en GUI | MAG raw actual; Gauss disponible en BSP pero no expuesto por comando. |

Conclusión: Indicator no debe copiar toda la parte de acelerómetro de `PySensor` ni de `Sensor13`, pero sí puede reutilizar la estructura de magnetómetro, heading, buffers, parser y plots.

<a id="sec-2-2"></a>
### **[2.2 Comandos y protocolo](#indice-2-2)**

La documentación `doc/sensor/07_Comandos_Navegacion_Inerciales.md` define para la placa Sensor:

| Comando Sensor | Función | Equivalente útil en Indicator |
|----------------|---------|-------------------------------|
| `ReadMag` | Lectura magnetómetro | Ya existe, pero devuelve raw y status. |
| `ReadHead` | Heading en grados | Pendiente y recomendable. |
| `SetMag` | Configuración ODR/modo/filtros | Pendiente y recomendable, adaptando campos al HMC5883L. |
| `magraw` | Diagnóstico/registros | Pendiente; podría ser útil como `ReadMagStatus` / `ReadMagReg`. |
| `ReadAcc`, `ReadAcc_g`, `SetAcc` | Acelerómetro | No aplica al HMC5883L. |

Formato recomendado para mantener compatibilidad de estilo con Sensor:

```text
[ReadMag,x=<int>,y=<int>,z=<int>,status=0xNN,END]
[ReadHead,deg=<0..360>,END]
[SetMag,ok,ODR=<int>,AVG=<int>,GAIN=<int>,MODE=<int>,END]
```

<a id="sec-2-3"></a>
### **[2.3 GUI ACC/MAG](#indice-2-3)**

La hoja `doc/sensor/26_Python_Acc_Mag_Tab.md` describe una pestaña con tres plots:

*   acelerómetro
*   magnetómetro
*   heading

Para `PyIndicator`, lo más razonable es mantener la arquitectura y eliminar/adaptar lo que no aplica:

| Parte de la pestaña Sensor | Decisión para PyIndicator |
|----------------------------|---------------------------|
| Canvas común y exportación CSV/SVG | Reutilizable. |
| Buffers `mag_x/y/z` | Reutilizable. |
| Buffer `head_deg` | Reutilizable cuando exista `ReadHead`. |
| Buffers `acc_x/y/z` | Eliminar u ocultar. |
| Checkboxes `ReadAcc_g`, `ReadMag`, `ReadHead` | Dejar `ReadMag` y `ReadHead`; quitar `ReadAcc_g`. |
| Diálogo `SetMag` | Reutilizable conceptualmente, cambiando parámetros HMC5883L. |
| Diálogo `SetAcc` | Eliminar. |
| Conversión raw->Gauss | Ajustar a HMC5883L (`1/1090` para configuración actual). |

---

<a id="sec-3"></a>
## **[3. Funciones HMC5883L Pendientes y Útiles](#indice-3)**

<a id="sec-3-1"></a>
### **[3.1 Configuración runtime](#indice-3-1)**

El HMC5883L permite configurar registros que actualmente están fijos en firmware:

| Función | Registro / bits | Utilidad | Prioridad |
|---------|-----------------|----------|-----------|
| Número de muestras promediadas | `Configuration Register A`, `MA1:MA0` | Reducir ruido a costa de tiempo/respuesta. | Media |
| Output Data Rate | `Configuration Register A`, `DO2:DO0` | Ajustar tasa de actualización (`0.75`, `1.5`, `3`, `7.5`, `15`, `30`, `75 Hz`). | Alta |
| Measurement mode | `Configuration Register A`, `MS1:MS0` | Normal / positive bias / negative bias para self-test. | Media |
| Gain | `Configuration Register B`, `GN2:GN0` | Cambiar rango/sensibilidad y evitar saturación. | Alta |
| Operating mode | `Mode Register`, `MD1:MD0` | Continuous, single-measurement o idle. | Alta |

Comando propuesto:

```text
SetMag:<avg>,<odr>,<gain>,<mode>
```

Ejemplo de ACK:

```text
[SetMag,ok,AVG=8,ODR=15,GAIN=1090,MODE=continuous,END]
```

<a id="sec-3-2"></a>
### **[3.2 Lecturas y unidades físicas](#indice-3-2)**

El BSP ya incluye `BSP_MAGNETO_GetXYZ_Gauss()`, pero no está expuesto por comando.

Funciones útiles pendientes:

| Función | Descripción | Uso |
|---------|-------------|-----|
| `ReadMagGauss` | Devolver `x`, `y`, `z` en Gauss. | Simplifica GUI y evita duplicar escala. |
| `ReadMagRaw` | Mantener lectura raw explícita. | Diagnóstico y calibración. |
| `ReadMagStatus` | Devolver `RDY`, `LOCK` y bits relevantes. | Diagnóstico de data-ready y bloqueo. |
| Lectura burst de 6 bytes | Leer `X/Z/Y` en una transacción desde `0x03`. | Más coherente con datasheet y evita inconsistencias. |
| Detección de overflow `-4096` | Marcar muestra saturada/inválida. | Evitar heading erróneo. |

Formato posible:

```text
[ReadMagGauss,x=0.123,y=-0.045,z=0.301,status=0x01,END]
[ReadMagStatus,rdy=1,lock=0,raw=0x01,END]
```

<a id="sec-3-3"></a>
### **[3.3 Heading y calibración](#indice-3-3)**

La funcionalidad más útil a corto plazo, tomando como referencia la placa Sensor, es implementar `ReadHead`.

Implementación mínima:

1. Leer `X/Y` raw.
2. Aplicar offsets básicos.
3. Calcular:

$$
\theta = atan2(y, x)
$$

4. Convertir a grados.
5. Normalizar a rango `0..360`.

Funciones pendientes:

| Función | Utilidad |
|---------|----------|
| `ReadHead` | Heading básico para la GUI. |
| Offsets hard-iron (`x_offset`, `y_offset`) | Centrar nube XY. |
| Factores de escala (`x_scale`, `y_scale`) | Compensación simple de elipse. |
| Calibración guiada | Obtener min/max al rotar el módulo. |
| Filtro IIR/media móvil | Estabilizar heading en reposo. |
| Validación de saturación | No publicar heading si hay overflow o campo anómalo. |

Formato recomendado:

```text
[ReadHead,deg=123,END]
```

Más adelante se podría ampliar:

```text
[ReadHead,deg=123,valid=1,status=0x01,END]
```

Limitación importante: sin acelerómetro no hay compensación de inclinación. El heading será fiable solo si el módulo está aproximadamente horizontal.

<a id="sec-3-4"></a>
### **[3.4 Diagnóstico, estado y robustez](#indice-3-4)**

Funciones del HMC5883L todavía no explotadas:

| Función | Datasheet / registro | Utilidad |
|---------|----------------------|----------|
| `RDY` | Status Register bit 0 | Saber si hay nueva muestra disponible. |
| `LOCK` | Status Register bit 1 | Detectar lecturas parciales de registros de datos. |
| `DRDY` pin | Pin 15 | Interrupción opcional para lectura sincronizada. |
| `MagReset` | Deinit + init | Recuperar sensor sin reiniciar MCU. |
| Self-test positive/negative bias | `MS1:MS0` | Validar sensor y escala. |
| Scale factor calibration | Self-test | Ajustar sensibilidad por eje. |
| Idle/single mode | Mode Register | Reducir consumo o hacer lecturas bajo demanda. |

Comandos posibles:

```text
ReadMagID
ReadMagStatus
MagReset
MagSelfTest
```

<a id="sec-3-5"></a>
### **[3.5 Soporte de módulos alternativos](#indice-3-5)**

Dado que hay tarjetas con módulo externo y tarjetas con chip discreto QMC5883P, conviene considerar detección multi-chip:

| Función | Utilidad |
|---------|----------|
| `MagDetect` | Escanear `0x1E`, `0x0D` y `0x2C`, informar chip probable. |
| Driver QMC5883P | Soportar la tarjeta con chip discreto montado como `U13`. |
| Driver QMC5883L | Soportar módulos alternativos si aparecen en GY-273. |
| Capa común de comando | Mantener `ReadMag`, `ReadHead`, `SetMag` independientemente del chip. |
| Reporte de chip | Incluir `chip=HMC5883L`, `chip=QMC5883L` o `chip=QMC5883P` en diagnóstico. |

Formato posible:

```text
[MagDetect,chip=HMC5883L,addr=0x1E,id=H43,END]
[MagDetect,chip=QMC5883L,addr=0x0D,END]
[MagDetect,chip=QMC5883P,addr=0x2C,id=0x80,END]
```

<a id="sec-3-6"></a>
### **[3.6 Bring-up QMC5883P discreto](#indice-3-6)**

Para la primera prueba de la tarjeta con QMC5883P conviene usar `Indicator02`, no `Indicator03` ni `Indicator04`. `Indicator02` ya inicializa `I2C1` y tiene un menú UART con escaneo I2C. En cambio, `Indicator03` y `Indicator04` entran por el driver HMC5883L, que valida `H43` en `0x1E` y fallará por diseño con QMC5883P.

Cambio mínimo propuesto en `Indicator02`:

1.  Añadir dirección `QMC5883P_I2C_ADDR = 0x2C`.
2.  Probar `HAL_I2C_IsDeviceReady()` en `0x2C`.
3.  Leer registro `0x00`.
4.  Confirmar que devuelve `0x80`.
5.  Mantener el scan completo `0x08..0x77` para diagnóstico.

Salida esperada:

```text
QMC5883P candidate found at 0x2C
QMC5883P CHIPID register 0x00 = 0x80
I2C scan: 0x2C
```

Resultado de la primera prueba en placa con `Indicator02`:

```text
I2C idle levels: SCL=HIGH SDA=HIGH
No response at 0x2C (QMC5883P)
No response at 0x0D (QMC5883L)
No response at 0x1E (HMC5883L)
I2C scan: none
GPIO bit-bang I2C probes
  0x2C QMC5883P: NO ACK
  0x0D QMC5883L: NO ACK
  0x1E HMC5883L: NO ACK
```

Este resultado indica que las líneas I2C quedan en reposo alto, pero ningún dispositivo responde con ACK ni usando el periférico I2C del STM32 ni usando una prueba GPIO bit-bang. La siguiente comprobación debe centrarse en montaje/alimentación/orientación del `QMC5883P`, continuidad de `PB6/PB7` hasta `U13.1/U13.16`, soldadura de `R36/R37`, montaje de `C46` y ausencia de conflictos en el bus, antes de implementar el driver.

### 3.7 Resultado tras resoldar y driver multi-chip operativo

Tras resoldar el `QMC5883P` con estación de aire caliente, el chip responde correctamente. La causa del fallo inicial era de soldadura (huella muy pequeña), no de firmware.

Se ha implementado un **driver multi-chip con auto-detección** integrado en la arquitectura existente Component/BSP/Aplicación de `Indicator03`:

*   **Componente nuevo** `Drivers/BSP/Components/qmc5883p/qmc5883p.{c,h}`: expone `Qmc5883pMagDrv` (mismo tipo `MAGNETO_DrvTypeDef` que el HMC5883L) reutilizando la capa `MAGNETO_IO_Read/Write`.
*   **BSP** `stm32f103_indicator_magnetometer.c`: `BSP_MAGNETO_Init()` sondea primero `QMC5883P@0x2C` (`CHIPID 0x00 == 0x80`) y, si no responde, `HMC5883L@0x1E` (`H43`). Se añaden `BSP_MAGNETO_GetType()`/`BSP_MAGNETO_GetName()` y la escala LSB/Gauss y `ReadStatus`/`Reset` pasan a ser dependientes del chip detectado.
*   **Aplicación** `Indicator03`: `Init_Magnetometer()` reporta el chip al arrancar; `ReadMagID` y `ReadMag` (opciones 17/19) son genéricas e indican el chip activo.

Configuración por defecto del `QMC5883P`: `SIGN(0x29)=0x06`, `CTRL2(0x0B)=0x08` (set/reset on, rango 8 Gauss), `CTRL1(0x0A)=0xCD` (modo normal, ODR 200 Hz, OSR1/OSR2=8). Escala derivada del rango de código `±30000` → `3750 LSB/Gauss` a 8 Gauss (el valor raw es la referencia principal).

Salida real validada por UART (build `Jun 21 2026`):

```text
  Magnetometer init OK: chip=QMC5883P, status=0x19

Magnetometer detection
  QMC5883P found at 0x2C
  CHIPID register 0x00 = 0x80

[ReadMag,chip=QMC5883P,x=-207,y=-949,z=-643,status=0x19,END]
[ReadMag,chip=QMC5883P,x=-224,y=-954,z=-636,status=0x19,END]
[ReadMag,chip=QMC5883P,x=-217,y=-955,z=-626,status=0x19,END]
```

Los valores varían entre lecturas y `status` mantiene el bit `DRDY` activo, confirmando medición continua. La misma imagen de `Indicator03` sigue funcionando sin cambios en la tarjeta con módulo `HMC5883L` gracias a la auto-detección.

---

<a id="sec-4"></a>
## **[4. Roadmap Recomendado](#indice-4)**

Orden recomendado de implementación:

1.  **Confirmar QMC5883P con `Indicator02`**:
    *   escanear `0x2C`
    *   leer `CHIPID` en `0x00`
    *   validar respuesta `0x80`
2.  **Actualizar documentación de la variante QMC5883P**:
    *   mantener separadas las tarjetas con módulo externo y con chip discreto
    *   documentar registros mínimos y diferencias de pinout
3.  **Crear driver QMC5883P solo después de detectar el chip**:
    *   init
    *   read chip ID
    *   read status `09H`
    *   read XYZ raw `01H..06H`
    *   soft reset
4.  **Adaptar PyIndicator solo a magnetómetro**:
    *   eliminar acelerómetro de la pestaña heredada
    *   corregir escala HMC5883L a `1/1090`
    *   añadir botones `MagInit` y `ReadMagID`
5.  **Añadir/validar `ReadHead` básico en firmware**:
    *   `atan2(y, x)`
    *   normalización `0..360`
    *   trama `[ReadHead,deg=...,END]`
6.  **Añadir configuración `SetMag` para HMC5883L y QMC5883P**:
    *   ODR
    *   gain/rango
    *   average/OSR según chip
    *   mode
7.  **Añadir diagnóstico**:
    *   `ReadMagStatus`
    *   detección de overflow `-4096`
    *   `MagReset`
8.  **Añadir calibración simple**:
    *   offsets hard-iron
    *   escala X/Y
    *   comando o modo de captura min/max
9.  **Evaluar soporte QMC5883L**:
    *   mantener escaneo multi-chip
    *   implementar driver si aparece un módulo real con `0x0D`

---

<a id="sec-5"></a>
## **[5. Referencias](#indice-5)**

Documentación local:

*   [00 - Sistema STM32F103 Indicator](./00_indicator.md)
*   [HMC5883L datasheet transcrito](../../Indicator_hw/pdfs/HMC5883L.md)
*   [QMC5883P datasheet transcrito](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.md)
*   [Revisión hardware netlists](../../Indicator_hw/bin_pcb/21_Netlist/netlist_review.md)
*   [07 - Comandos de Navegación Inerciales](../sensor/07_Comandos_Navegacion_Inerciales.md)
*   [26 - Pestaña ACC/MAG](../sensor/26_Python_Acc_Mag_Tab.md)

Firmware relacionado:

*   `Indicator03/Commands/Src/magnetometer.c`
*   `Indicator03/Core/Src/menu.c`
*   `Drivers/BSP/STM32F103C8_Indicator/stm32f103_indicator_magnetometer.c`
*   `Drivers/BSP/Components/hmc5883l/hmc5883l.c`
*   `Drivers/BSP/Components/hmc5883l/hmc5883l.h`
*   `Drivers/BSP/Components/qmc5883p/qmc5883p.c`
*   `Drivers/BSP/Components/qmc5883p/qmc5883p.h`

---

**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 21/06/2026
*   **Estado:** Driver multi-chip HMC5883L/QMC5883P con auto-detección operativo y validado en placa
*   **Ámbito:** IMU/magnetómetro Indicator, HMC5883L, QMC5883P, comparación con STM32G473-SENSOR
