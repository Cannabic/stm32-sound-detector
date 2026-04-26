<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [07 - Comandos de Navegación Inerciales](./00_sound_detector.md)

Este grupo de comandos permite interactuar con el sensor **LSM303AGR**, que integra un acelerómetro 3D y un magnetómetro 3D. Estos datos son fundamentales para conocer la orientación, inclinación y rumbo (heading) del sensor.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Acelerómetro (comandos `accel`, `ReadAcc`, `ReadAcc_g`, `SetAcc`)](#sec-1)
<a id="indice-1-1"></a> [1.1 Configuración (SetAcc)](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Magnetómetro (comandos `magraw`, `ReadMag`, `ReadHead`, `SetMag`)](#sec-2)
<a id="indice-2-1"></a> [2.1 Configuración (SetMag)](#sec-2-1)<br>

### <a id="indice-3"></a> [3. Detalles de Implementación (Firmware)](#sec-3)

### <a id="indice-4"></a> [4. Archivos Involucrados](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Acelerómetro (comandos `accel`, `ReadAcc`, `ReadAcc_g`, `SetAcc`)](#indice-1)**

El acelerómetro mide la aceleración en los ejes X, Y y Z.

| Comando         | Formato de Respuesta | Descripción                                                          |
| :-------------- | :------------------- | :------------------------------------------------------------------- |
| **`ReadAcc`**   | `[ReadAcc,X,Y,Z]`    | Devuelve los valores brutos (raw) de los ejes.                       |
| **`ReadAcc_g`** | `[ReadAcc_g,X,Y,Z]`  | Devuelve los valores convertidos a **unidades `g`** (flotantes).     |
| **`accel`**     | (Varios)             | Comando de diagnóstico para habilitar/deshabilitar o leer registros. |
| **`SetAcc`**    | `[OK,SetAcc]`        | **Configuración**: `ODR,FS,MODE,HPF_EN,HPF_CUT`.                     |

<a id="sec-1-1"></a>
### **[1.1 Configuración (SetAcc)](#indice-1-1)**

*   **ODR**: Tasa de datos de salida (Output Data Rate).
*   **FS**: Escala completa (Full Scale: 2g, 4g, 8g, 16g).
*   **MODE**: Modo de potencia (Normal, Low Power, High Resolution).

---

<a id="sec-2"></a>
## **[2. Magnetómetro (comandos `magraw`, `ReadMag`, `ReadHead`, `SetMag`)](#indice-2)**

El magnetómetro mide el campo magnético terrestre para funcionar como brújula digital.

| Comando        | Formato de Respuesta | Descripción                                                     |
| :------------- | :------------------- | :-------------------------------------------------------------- |
| **`ReadMag`**  | `[ReadMag,X,Y,Z]`    | Devuelve las lecturas del campo magnético en mGauss.            |
| **`ReadHead`** | `[ReadHead,Heading]` | Devuelve el **rumbo (heading)** calculado en grados (0-360°).   |
| **`magraw`**   | (Varios)             | Lectura directa de registros y diagnóstico de salud del sensor. |
| **`SetMag`**   | `[OK,SetMag]`        | **Configuración**: `ODR,MODE,LPF,OFFC,TEMP`.                    |

<a id="sec-2-1"></a>
### **[2.1 Configuración (SetMag)](#indice-2-1)**

*   **ODR**: Frecuencia de actualización (10Hz, 20Hz, 50Hz, 100Hz).
*   **MODE**: Modo de operación (Continuous, Single-shot).
*   **LPF**: Filtro paso bajo (Low Pass Filter) para reducir ruido.

---

<a id="sec-3"></a>
## **[3. Detalles de Implementación (Firmware)](#indice-3)**

1.  **Protocolo**: Los sensores se comunican con el STM32 mediante el bus **I2C**.
2.  **Sincronización**: Al solicitar una lectura (`ReadAcc` o `ReadMag`), el micro bloquea brevemente hasta recibir los datos frescos del bus I2C.
3.  **Filtrado**: El cálculo del `Heading` incluye algoritmos de compensación para entregar un valor de grados estable respecto al Norte magnético.

---

<a id="sec-4"></a>
## **[4. Archivos Involucrados](#indice-4)**

*   **Acelerómetro**: [`accelerometer.c`](../../Sensor13/Commands/Src/accelerometer.c)
*   **Magnetómetro**: [`magnetometer.c`](../../Sensor13/Commands/Src/magnetometer.c)
*   **Drivers**: Estos archivos dependen de los drivers BSP del `LSM303AGR`.

---
*Nota: Estos datos se visualizan en el Dashboard dentro de la pestaña **"5. Acc/Mag"**, donde se pueden ver gráficos de nivel e inclinación en tiempo real.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología