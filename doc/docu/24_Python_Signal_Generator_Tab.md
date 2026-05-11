<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [24 - Pestaña: Generador de Funciones (DAC)](./00_sound_detector.md)

La pestaña **Signal Generator** permite controlar la generación de señales analógicas en los dos canales del DAC interno del STM32G473. Esta herramienta es fundamental para inyectar señales de prueba en los filtros analógicos y caracterizar su respuesta.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)

### <a id="indice-2"></a> [2. Características y Capacidades](#sec-2)
<a id="indice-2-1"></a> [2.1 Modos de Operación](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Parámetros de Configuración](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Protocolo de Datos Específico](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Arquitectura en el Firmware](#sec-3)

### <a id="indice-4"></a> [4. Depuración](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**

*   **Interfaz Python**: [`tab_signal_generator.py`](../../PySensor2/tabs/tab_signal_generator.py)
*   **Comandos Firmware (C)**: [`signal_commands.c`](../../Sensor13/Commands/Src/signal_commands.c)

---

<a id="sec-2"></a>
## **[2. Características y Capacidades](#indice-2)**

El generador permite definir formas de onda complejas mediante superposición de señales.

<a id="sec-2-1"></a>
### **[2.1 Modos de Operación](#indice-2-1)**

| Acción | Comando ASCII | Descripción |
| :--- | :--- | :--- |
| **Set Signal** | `SetSignal:CH,TYPE,AMP,FREQ,PHASE,RES` | Sobrescribe el buffer del DAC con una nueva señal base. |
| **Add Signal** | `AddSignal:CH,TYPE,AMP,FACTOR,PHASE,RES` | Suma una componente al buffer. `FACTOR` = factor lógico × **1000** en la línea ASCII (ej. ×2 → `2000`). Ver [03](./03_Comandos_Generacion_Señal.md) y §2.3. |
| **Reset Signal** | `SetOffset:CH,RES` | Limpia el buffer devolviendo la salida a un nivel de DC constante (Vref/2). |

<a id="sec-2-2"></a>
### **[2.2 Parámetros de Configuración](#indice-2-2)**

*   **Canal**: Selección entre DAC Canal 1 y Canal 2.
*   **Tipo de Señal**: Senoidal (Sine), Triangular o Cuadrada.
*   **Amplitud**: Definida en cuentas (0–2047). La señal se genera centrada en el punto medio del DAC (2048).
*   **Frecuencia**: Hasta 20 kHz (limitada por la tasa de actualización del DMA y la resolución).
*   **Fase**: Ajustable en grados (resolución de 0.1°).
*   **Resolución (Muestras por ciclo)**: Determina la calidad de la forma de onda reconstruida.

<a id="sec-2-3"></a>
### **[2.3 Protocolo de Datos Específico](#indice-2-3)**

Para evitar errores de redondeo en la transmisión ASCII, ciertos parámetros se envían escalados:
*   **Fase**: Se envía multiplicada por 10 (ej: 90.5° -> `905`).
*   **Factor de Frecuencia**: En el comando `AddSignal`, el factor se envía multiplicado por 1000 (ej: 1.5x -> `1500`).

---

<a id="sec-3"></a>
## **[3. Arquitectura en el Firmware](#indice-3)**

La generación de señales en el microcontrolador utiliza una combinación de:
1.  **Tablas de Búsqueda (Look-up Tables)**: Generadas dinámicamente según el tipo de onda solicitado.
2.  **DMA (Direct Memory Access)**: Transfiere los datos del buffer circular a los registros del DAC sin intervención de la CPU, garantizando una señal jitter-free.
3.  **Timers**: Controlan la cadencia de actualización del DAC según la frecuencia solicitada.

---

<a id="sec-4"></a>
## **[4. Depuración](#indice-4)**

La pestaña incluye un filtro en su consola que solo muestra mensajes con los prefijos `[SET_SIGNAL]`, `[ADD_SIGNAL]` o `[SetOffset]`, permitiendo confirmar si el microcontrolador ha aceptado y configurado correctamente los parámetros.

---
*Nota: Es importante no exceder la amplitud máxima al sumar señales (`AddSignal`), ya que el firmware realiza un truncamiento (clipping) si se sobrepasan los límites del DAC (0-4095).*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
