<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [13 - Arquitectura de Adquisición (ADC + DMA)](./00_sound_detector.md)

Este documento detalla la implementación interna de la captura de datos en el STM32G473, centrándose en la sincronización entre Timers, ADC y DMA.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Configuración del Hardware](#sec-1)
<a id="indice-1-1"></a> [1.1 Cadena de Disparo (Trigger Chain)](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Gestión de Buffers](#sec-2)
<a id="indice-2-1"></a> [2.1 Constantes Críticas](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Proceso de Desintercalado](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Mecanismo de Sincronización (Flags)](#sec-3)

### <a id="indice-4"></a> [4. Notas de Mantenimiento](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Configuración del Hardware](#indice-1)**

El sistema está diseñado para capturar **4 canales de audio** (micrófonos) de forma síncrona, garantizando que no haya desfase temporal entre las muestras de los distintos canales.

<a id="sec-1-1"></a>
### **[1.1 Cadena de Disparo (Trigger Chain)](#indice-1-1)**

*   **Timer (TIM3)**: Actúa como el maestro de tiempos. Genera eventos de actualización a la frecuencia de muestreo configurada (`f_sampling`).
*   **ADC1**: Configurado en modo "Multi-channel Scan". Dispara una conversión de sus 4 canales locales cada vez que recibe el trigger de TIM3.
*   **DMA1**: Mueve los datos convertidos desde el registro de salida del ADC directamente a la memoria RAM sin intervención de la CPU.

---

<a id="sec-2"></a>
## **[2. Gestión de Buffers](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Constantes Críticas](#indice-2-1)**

*   **`FFT_SIZE` (512)**: Define el tamaño base para los cálculos espectrales.
*   **`SIGNAL_BUFFER_SIZE` (512)**: Define la longitud de los buffers individuales por canal.
*   **`ADC_BUFFER_SIZE` (2048)**: Tamaño total del buffer de DMA (4 canales * 512 muestras).

<a id="sec-2-2"></a>
### **[2.2 Proceso de Desintercalado](#indice-2-2)**

Dado que el ADC entrega los datos de forma intercalada (`CH1, CH2, CH3, CH4, CH1...`), el firmware realiza un proceso de desintercalado tras cada ráfaga de DMA para separar los datos en 4 arrays independientes: `adc_ch1`, `adc_ch2`, `adc_ch3` y `adc_ch4`.

---

<a id="sec-3"></a>
## **[3. Mecanismo de Sincronización (Flags)](#indice-3)**

Para evitar condiciones de carrera (race conditions) y asegurar que los comandos siempre lean datos frescos, utilizamos un sistema de **Flags de Doble Dirección**:

1.  **Petición**: El comando (ej: `ReadADC`) pone `READ_ADC_BUFFER_FLAG = 1`.
2.  **Espera Bloqueante**: El comando entra en un bucle `while` esperando que la flag vuelva a `0`.
3.  **Interrupción (ISR)**: Cuando el DMA termina de llenar el buffer, se dispara la interrupción `HAL_ADC_ConvCpltCallback`.
4.  **Liberación**: La interrupción realiza el desintercalado y pone `READ_ADC_BUFFER_FLAG = 0`, liberando al comando para enviar los datos.

---

<a id="sec-4"></a>
## **[4. Notas de Mantenimiento](#indice-4)**

*   **Coherencia de Trama**: Todas las funciones que envían datos ADC deben usar el formato `[READ_ADC]data|data|data|data` para mantener la compatibilidad con el Serial Manager de Python.
*   **Modo Circular**: El ADC/DMA está configurado en modo circular, pero los comandos solo actúan bajo demanda para optimizar el consumo de CPU y ancho de banda USB.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
