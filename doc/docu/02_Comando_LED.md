<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [02 - Comando LED](./00_sound_detector.md)

El comando `led` es el comando de prueba base del sistema. Permite verificar la conectividad bidireccional, el parseo de argumentos CSV y el control de GPIOs básicos.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Formato del Comando](#sec-1)
<a id="indice-1-1"></a> [1.1 Parámetros](#sec-1-1)<br>

### <a id="indice-2"></a> [2. Flujo de Ejecución](#sec-2)

### <a id="indice-3"></a> [3. Formato de Respuesta](#sec-3)

### <a id="indice-4"></a> [4. Implementación en Dashboard](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Formato del Comando](#indice-1)**

**Sintaxis:** `led:<LED_ID>,<ACTION>`

<a id="sec-1-1"></a>
### **[1.1 Parámetros](#indice-1-1)**

*   **`<LED_ID>`** (uint8): Identificador numérico del LED.
    *   En este hardware, el valor principal es `0` (LED de usuario).
*   **`<ACTION>`** (uint8): Acción a realizar:
    *   `0`: Apagar (OFF).
    *   `1`: Encender (ON).
    *   `2`: Alternar (TOGGLE).

---

<a id="sec-2"></a>
## **[2. Flujo de Ejecución](#indice-2)**

1.  **Dashboard (Python)**: Envía la cadena ASCII (ej: `led:0,1\n`) a través del puerto serie.
2.  **Firmware (STM32)**:
    *   `command_manager.c` identifica el prefijo `led:`.
    *   `led_command.c` separa los argumentos por coma.
    *   Valida que el ID y la Acción estén en rango.
    *   Ejecuta la función `BSP_LED_X` correspondiente.
3.  **Respuesta**: El micro envía una confirmación de vuelta para que el Dashboard actualice su log.

---

<a id="sec-3"></a>
## **[3. Formato de Respuesta](#indice-3)**

El firmware responde con un mensaje de texto precedido por el tag de dominio `[LED]`:

*   **Éxito**: `[LED] LED[id] [on|off|toggle]\r\n`
*   **Error**:
    *   `[LED] missing args`: Faltan argumentos.
    *   `[LED] invalid args`: Formato CSV incorrecto.
    *   `[LED] out of range`: ID o Acción no soportados.

---

<a id="sec-4"></a>
## **[4. Implementación en Dashboard](#indice-4)**

En la pestaña **"2. Random LEDs"**, se utiliza una clase `RandomLEDsThread` que genera ráfagas de este comando con retardos aleatorios para testear la robustez de la comunicación.

### Ejemplo de traza en consola:
`>> led:0,1`
`<< [LED] LED0 on`
`>> led:0,0`
`<< [LED] LED0 off`

---
*Nota: Este comando sirve de plantilla para la implementación de comandos más complejos como el de FFT o DOA.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología