<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [05 - Comandos de Adquisición ADC](./00_sound_detector.md)

Este grupo de comandos permite extraer los datos brutos (raw data) de los 4 micrófono analógicos conectados al STM32G473, así como obtener valores calculados como el RMS.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Comandos Activos](#sec-1)
<a id="indice-1-1"></a> [1.1 ReadADC](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 READ_RMS](#sec-1-2)<br>

### <a id="indice-2"></a> [2. Flujo de Datos y Sincronización](#sec-2)

### <a id="indice-3"></a> [3. Archivos Involucrados](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Comandos Activos](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 ReadADC](#indice-1-1)**

Es el comando principal para obtener una ráfaga de datos de los 4 canales simultáneamente.

**Sintaxis:** `ReadADC` (sin argumentos)

*   **Funcionamiento**: Dispara una bandera que espera a que el DMA complete una adquisición completa del buffer (`SIGNAL_BUFFER_SIZE` = 512 muestras).
*   **Formato de Salida**:
    `[READ_ADC]<datos_ch1>|<datos_ch2>|<datos_ch3>|<datos_ch4>`
    *   Cada bloque de datos contiene valores de 12 bits (0-4095) separados por comas.
    *   Los canales están separados por el carácter `|`.

---

<a id="sec-1-2"></a>
### **[1.2 READ_RMS](#indice-1-2)**

Calcula el valor eficaz (RMS) de los canales seleccionados. Útil para medir niveles de sonido sin transmitir todo el buffer de audio.

**Sintaxis:** `READ_RMS:<CH1>,<CH2>,<CH3>,<CH4>`
*   Parámetros: `1` para habilitar el canal, `0` para ignorarlo.
*   Ejemplo: `READ_RMS:1,0,0,1` (Calcula RMS solo para canal 1 y 4).

**Formato de Respuesta**:
`[READ_RMS,<val1>,<val2>,<val3>,<val4>,END]`
*   Los valores son flotantes (ej: `0.123`).

---

<a id="sec-2"></a>
## **[2. Flujo de Datos y Sincronización](#indice-2)**

Todos estos comandos dependen del **flag de DMA**:
1. El comando pone `READ_ADC_BUFFER_FLAG = 1`.
2. El micro bloquea la ejecución en un bucle `while` hasta que la interrupción de DMA del ADC termina de llenar los buffers.
3. Se transmiten los datos por USB-CDC.

**`Optimización`**
Para visualización en tiempo real en Python, `ReadADC` es más eficiente que pedir los canales uno por uno, ya que garantiza que las muestras de los 4 micrófono corresponden al mismo instante de tiempo (fase preservada).

---

<a id="sec-3"></a>
## **[3. Archivos Involucrados](#indice-3)**

*   **Firmware**: [`read_adc_command.c`](../../Sensor13/Commands/Src/read_adc_command.c).
*   **Dashboard**: Pestaña **"4. ADC/FFT"**, aunque esta suele usar el comando más avanzado `ADC_FFT` para recibir también la transformada.

---
*Nota: Este comando es la base de los algoritmos de localización sonora (DOA) que analizan la diferencia de fase entre estos buffers.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología