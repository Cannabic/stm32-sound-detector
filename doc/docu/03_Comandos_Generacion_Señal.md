<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [03 - Comandos de Generación de Señal](./00_sound_detector.md)

Documento del grupo de comandos `SetSignal`, `AddSignal` y `SetOffset`.

Este grupo de comandos controla los dos canales del DAC del STM32G473 para generar señales analógicas. Soporta generación de formas de onda básicas y composición de señales aditivas.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Comandos Disponibles](#sec-1)
<a id="indice-1-1"></a> [1.1 SetSignal (Configuración Base)](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 AddSignal (Composición Aditiva)](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 SetOffset (Reset de Señal)](#sec-1-3)<br>

### <a id="indice-2"></a> [2. Respuesta del Microcontrolador](#sec-2)

### <a id="indice-3"></a> [3. Limitaciones y Rangos](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Comandos Disponibles](#indice-1)**

<a id="sec-1-1"></a>
### **[1.1 SetSignal (Configuración Base)](#indice-1-1)**

Sobreescribe el buffer del canal con una nueva señal.

**Sintaxis:** `SetSignal:<CH>,<TYPE>,<AMP>,<FREQ>,<PHASE>,<SAMPLES>`

| Parámetro   | Tipo   | Descripción                                                |
| :---------- | :----- | :--------------------------------------------------------- |
| `<CH>`      | uint8  | Canal DAC (`1` o `2`).                                     |
| `<TYPE>`    | uint8  | Tipo de onda: `1` (Seno), `2` (Triángulo), `3` (Cuadrada). |
| `<AMP>`     | uint16 | Amplitud pico (0–2047 por hardware, 4095 total).           |
| `<FREQ>`    | uint32 | Frecuencia absoluta en Hz (ej: `1000` para 1 kHz).         |
| `<PHASE>`   | int32  | Fase en **décimas de grado** (ej: `900` para 90.0°).       |
| `<SAMPLES>` | uint32 | Resolución (muestras por ciclo del buffer).                |

---

<a id="sec-1-2"></a>
### **[1.2 AddSignal (Composición Aditiva)](#indice-1-2)**

Suma una nueva componente a la señal ya existente en el buffer. Útil para generar armónicos o ruido.

**Sintaxis:** `AddSignal:<CH>,<TYPE>,<AMP>,<FREQ_FACTOR>,<PHASE>,<SAMPLES>`

| Parámetro       | Tipo      | Descripción                                                    |
| :-------------- | :-------- | :------------------------------------------------------------- |
| `<CH>`          | uint8     | Canal DAC (`1` o `2`).                                         |
| `<TYPE>`        | uint8     | Tipo de onda (1=Seno, 2=Tri, 3=Sqr).                           |
| `<AMP>`         | uint16    | Amplitud pico de la componente.                                |
| `<FREQ_FACTOR>` | float/int | Factor multiplicativo de frecuencia (ej: `2.0` para el doble). |
| `<PHASE>`       | int32     | Fase en **décimas de grado** (ej: `0`).                        |
| `<SAMPLES>`     | uint32    | Resolución.                                                    |

**`Posible Inconsistencia Detectada`**
En el código actual del micro (`signal_commands.c`), `AddSignal` espera que el factor de frecuencia y la fase se envíen como **enteros escalados** (factor x1000 y fase x10). Sin embargo, el Dashboard de Python envía estos valores como strings con decimales (ej: `2.000` y `90.00`). Esto puede causar que el micro interprete valores mucho menores de lo esperado.

---

<a id="sec-1-3"></a>
### **[1.3 SetOffset (Reset de Señal)](#indice-1-3)**

Limpia el buffer y establece un valor DC constante (normalmente el punto medio 2048).

**Sintaxis:** `SetOffset:<CH>,<SAMPLES>`

---

<a id="sec-2"></a>
## **[2. Respuesta del Microcontrolador](#indice-2)**

En éxito, el micro responde con un tag `[SET_SIGNAL]`, `[ADD_SIGNAL]` o `[SetOffset]`:
*   Ejemplo: `[SET_SIGNAL] CH1 OK type:1 amp:1000 freq:1000 phase:0.0 samples:100`

---

<a id="sec-3"></a>
## **[3. Limitaciones y Rangos](#indice-3)**

*   **Amplitud Máxima**: El DAC es de 12 bits, pero el firmware parece limitar a `2047` para evitar saturación en señales aditivas.
*   **Frecuencia Máxima**: Definida por la constante `MAX_SIGNAL_FREQ` en el firmware.
*   **Memoria**: El número de muestras (`SAMPLES`) no debe exceder `MAX_NUM_SAMPLES` (normalmente 2048).

---
*Nota: Este conjunto de comandos permite convertir el sensor en un generador de señales de laboratorio básico para pruebas de audio.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología