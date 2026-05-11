<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [03 - Comandos de Generación de Señal](./00_sound_detector.md)

Documento del grupo de comandos `SetSignal`, `AddSignal` y `SetOffset`.

Este grupo de comandos controla los dos canales del DAC del STM32G473 para generar señales analógicas. Soporta generación de formas de onda básicas y composición de señales aditivas.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Comandos Disponibles](#sec-1)
<a id="indice-1-1"></a> [1.1 SetSignal (Configuración Base)](#sec-1-1)<br>
<a id="indice-1-2"></a> [1.2 AddSignal (Composición Aditiva)](#sec-1-2)<br>
<a id="indice-1-3"></a> [1.3 Set2Signals (Configuración Dual)](#sec-1-3)<br>
<a id="indice-1-4"></a> [1.4 SetOffset (Reset de Señal)](#sec-1-4)<br>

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

| Parámetro       | Tipo   | Descripción |
| :-------------- | :----- | :---------- |
| `<CH>`          | uint8  | Canal DAC (`1` o `2`). |
| `<TYPE>`        | uint8  | Tipo de onda (1=Seno, 2=Tri, 3=Sqr). |
| `<AMP>`         | uint16 | Amplitud pico de la componente. |
| `<FREQ_FACTOR>` | int    | **Entero en la linea de comando** (texto que envias por serie): valor = **factor multiplicativo respecto a la frecuencia ya definida en el buffer** × **1000**. Ej.: doble de frecuencia → `2000` (el firmware divide entre 1000 y obtiene `2.0`). Medio → `500`. |
| `<PHASE>`       | int32  | Fase en **décimas de grado** (ej.: `900` = 90,0°). |
| `<SAMPLES>`     | uint32 | Resolución (muestras por ciclo). |

**Protocolo (Sensor13, `signal_commands.c`):** el token `<FREQ_FACTOR>` se parsea con **entero ASCII sin decimales** (`strtol` hasta fin de cadena). No usar `2.0` en la trama: sería inválido o distinto de lo previsto. El eco `[ADD_SIGNAL]` muestra el factor ya convertido a float (p. ej. `2000` → `factor:2.000`).

**Compatibilidad con host:** si una aplicación envía decimales como texto (`2.000`), el parser actual **no** los acepta; hay que enviar el entero `2000`. Las GUIs deben formatear el factor en este escalado.

La misma regla aparece en la tabla **2.3** de `01_Protocolo_Comunicacion.md` (fila `AddSignal`), para quien consulte solo el resumen del protocolo.

---

<a id="sec-1-3"></a>
### **[1.3 Set2Signals (Configuración Dual)](#indice-1-3)**

Configura los dos canales DAC (CH1 y CH2) en un único comando. Es el comando recomendado para preparar escenarios de correlación y pruebas duales de forma consistente.

**Sintaxis:** `Set2Signals:<TYPE1>,<AMP1>,<PHASE1>,<TYPE2>,<AMP2>,<PHASE2>,<FREQ>,<SAMPLES>`

| Parámetro   | Tipo   | Descripción |
| :---------- | :----- | :---------- |
| `<TYPE1>`   | uint8  | Tipo de onda en CH1 (`1` seno, `2` triángulo, `3` cuadrada). |
| `<AMP1>`    | uint16 | Amplitud pico de CH1. |
| `<PHASE1>`  | int32  | Fase de CH1 en **décimas de grado** (`600` = 60.0°). |
| `<TYPE2>`   | uint8  | Tipo de onda en CH2 (`1` seno, `2` triángulo, `3` cuadrada). |
| `<AMP2>`    | uint16 | Amplitud pico de CH2. |
| `<PHASE2>`  | int32  | Fase de CH2 en **décimas de grado** (`600` = 60.0°). |
| `<FREQ>`    | uint32 | Frecuencia base en Hz, compartida por CH1 y CH2. |
| `<SAMPLES>` | uint32 | Resolución (muestras por ciclo), compartida por CH1 y CH2. |

**Ejemplo práctico (una tarjeta):**

*   CH1 -> `TYPE=1`, `AMP=30`, `PHASE=0`
*   CH2 -> `TYPE=1`, `AMP=28`, `PHASE=600`
*   Frecuencia base compartida: `1000 Hz`, `SAMPLES=100`

Trama:
`Set2Signals:1,30,0,1,28,600,1000,100`

---

<a id="sec-1-4"></a>
### **[1.4 SetOffset (Reset de Señal)](#indice-1-4)**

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
*   **Memoria/Resolución**: En el estado actual del sistema, usar `SAMPLES` distinto de `100` puede introducir distorsión en la señal DAC. Para operación fiable, fijar `SAMPLES=100`.
*   **Nota de implementación actual**: Aunque el firmware valida `SAMPLES` contra `MAX_NUM_SAMPLES`, la configuración estable de trabajo para generación y pruebas es `n=100`.

---
*Nota: Este conjunto de comandos permite convertir el sensor en un generador de señales de laboratorio básico para pruebas de audio.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 07/05/2026
*   **Estado:** Formateado según metodología