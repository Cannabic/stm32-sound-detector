<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [04 - Comando Frecuencia de Muestreo](./00_sound_detector.md)

Este comando gestiona la tasa de muestreo (Sampling Rate) del ADC para la captura de audio y procesamiento de señales. Es el punto central de configuración para todos los algoritmos que dependen del tiempo (FFT, DOA, X-Corr).

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Formato del Comando](#sec-1)
<a id="indice-1-1"></a> [1.1 Parámetros](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Mecanismo de Control (Hardware)](#sec-2)

### <a id="indice-3"></a> [3. Formato de Respuesta](#sec-3)

### <a id="indice-4"></a> [4. Evolución de Parámetros](#sec-4)

### <a id="indice-5"></a> [5. Archivos Involucrados](#sec-5)

### <a id="indice-6"></a> [6. Notas Técnicas](#sec-6)

</div>

---

<a id="sec-1"></a>
## **[1. Formato del Comando](#indice-1)**

**Sintaxis:** `SetSamplingFrequency:<FS_HZ>`

<a id="sec-1-1"></a>
### **[1.1 Parámetros](#indice-1-1)**

*   **`<FS_HZ>`** (uint32): Frecuencia de muestreo deseada en Hercios (Hz).
    *   **Rango permitido**: 100 Hz – 150,000 Hz (ampliado de 50 kHz para soportar audio de alta resolución).
    *   **Valor por defecto**: 48,000 Hz (definido por `DEFAULT_F_SAMPLING`).
    *   **Configuración operativa actual**: 96,000 Hz.

---

<a id="sec-2"></a>
## **[2. Mecanismo de Control (Hardware)](#indice-2)**

1.  **Cálculo del Timer (TIM3)**: El comando reconfigura el Timer 3, que actúa como disparador (trigger) del ADC.
2.  **Precisión**: Due to que los timers usan divisores enteros (`PSC` y `ARR`), la frecuencia real (efectiva) puede variar ligeramente de la solicitada.
3.  **Retroalimentación**: El sistema calcula y devuelve la frecuencia **efectiva** real calculada directamente de los registros del hardware.

---

<a id="sec-3"></a>
## **[3. Formato de Respuesta](#indice-3)**

El firmware responde con el tag `[SET_SAMPLING]` detallando la frecuencia solicitada y la realmente obtenida por el hardware:

*   **Éxito**: `[SET_SAMPLING] requested:44100 Hz effective:44101.25 Hz`
*   **Error**:
    *   `[SET_SAMPLING] missing args`: No se proporcionó frecuencia.
    *   `[SET_SAMPLING] invalid arg`: El valor no es un número válido.
    *   `[SET_SAMPLING] out-of-range`: El valor está fuera del límite (100–150,000 Hz).

---

<a id="sec-4"></a>
## **[4. Evolución de Parámetros](#indice-4)**

| Fecha          | Frecuencia Benchmark | Notas                                                                            |
| :------------- | :------------------- | :------------------------------------------------------------------------------- |
| **07/04/2026** | **96,000 Hz**        | Configuración actual. Mejora la precisión del lag para TDOA (10.4 µs/muestra).   |
| Previo         | 48,000 Hz            | Límite anterior del sistema y valor base de muchos algoritmos (20.8 µs/muestra). |
| Inicial        | 40,000 Hz            | Pruebas de concepto de audio básico.                                             |

---

<a id="sec-5"></a>
## **[5. Archivos Involucrados](#indice-5)**

*   **Firmware**:
    *   [`set_sampling_frequency_command.c`](../../Sensor13/Commands/Src/set_sampling_frequency_command.c): Lógica de parseo y cálculo de frecuencia efectiva.
    *   [`tim.c`](../../Sensor13/Core/Src/tim.c): Función `TIM3_Init(uint32_t freq)` que aplica los cambios en los registros.
*   **Dashboard**:
    *   Se configura generalmente desde los ajustes globales o pestañas de adquisición (ADC/FFT).

---

<a id="sec-6"></a>
## **[6. Notas Técnicas](#indice-6)**

*   **Seguridad**: El comando bloquea frecuencias por debajo de 100 Hz o por encima de 50 kHz para evitar configuraciones inestables o que saturen el bus USB-CDC con demasiados datos.
*   **Sincronización**: Cambiar la frecuencia de muestreo durante una adquisición activa puede causar artefactos en los datos hasta que el buffer se limpie.

---
*Nota: Este comando es fundamental para que los cálculos de la FFT (eje de frecuencias) y el DOA (tiempos de llegada) sean correctos.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología