<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [23 - Pestaña: Control de LEDs (Random LEDs)](./00_sound_detector.md)

La pestaña **Random LEDs** permite realizar pruebas de funcionamiento básico y estrés sobre los indicadores visuales (LEDs) de la placa STM32G473. Es ideal para verificar que la cadena de comunicación (Python -> USB -> Firmware -> GPIO) está operativa.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)

### <a id="indice-2"></a> [2. Funcionamiento de la Prueba](#sec-2)
<a id="indice-2-1"></a> [2.1 Generación de Eventos (Python)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Protocolo de Comunicación](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Filtrado y Log](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Detalles Técnicos Claros](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**

*   **Interfaz Python**: [`tab_leds_random.py`](../../PySensor2/tabs/tab_leds_random.py)
*   **Comando Firmware (C)**: [`led_command.c`](../../Sensor13/Commands/Src/led_command.c)

---

<a id="sec-2"></a>
## **[2. Funcionamiento de la Prueba](#indice-2)**

El sistema no se limita a un encendido/apagado manual, sino que implementa un generador de eventos aleatorios para estresar el sistema de comandos.

<a id="sec-2-1"></a>
### **[2.1 Generación de Eventos (Python)](#indice-2-1)**

Para no bloquear la interfaz de usuario, se utiliza un hilo dedicado (`RandomLEDsThread`):
*   **Parámetros**: El usuario define la duración del test, el retardo mínimo y el retardo máximo entre conmutaciones.
*   **Lógica**: El hilo elige aleatoriamente un LED y un estado (ON/OFF) y envía el comando correspondiente por el puerto serie.

<a id="sec-2-2"></a>
### **[2.2 Protocolo de Comunicación](#indice-2-2)**

*   **Comando TX**: `led:ID,ACTION` (ej: `led:0,1` para encender el LED 0).
*   **Valores de Acción**:
    *   `0`: Apagar (OFF)
    *   `1`: Encender (ON)
*   **Respuesta RX**: El firmware responde con confirmaciones tipo `[LED] LED0 on`.

<a id="sec-2-3"></a>
### **[2.3 Filtrado y Log](#indice-2-3)**

Esta pestaña implementa un filtro inteligente en su consola interna:
*   **Filtro**: Solo muestra las líneas que comienzan por el prefijo `[LED]`.
*   Esto permite ver el historial de ejecuciones de los LEDs sin que el ruido de otros sensores o procesos ensucie el log.

---

<a id="sec-3"></a>
## **[3. Detalles Técnicos Claros](#indice-3)**

*   **Multihilo**: El uso de `QThread` en Python permite que el usuario pueda pulsar "Stop" en cualquier momento, deteniendo el envío de comandos de forma inmediata.
*   **Seguridad en el Firmware**: El archivo `led_command.c` valida que los parámetros recibidos estén dentro de los rangos permitidos antes de actuar sobre los periféricos de hardware (BSP_LED).

---
*Nota: Aunque parece una función simple, este módulo es fundamental para validar la estabilidad de la comunicación serie en condiciones de ráfaga.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
