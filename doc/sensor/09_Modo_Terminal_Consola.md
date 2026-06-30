<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [09 - Modo Terminal / Consola](./00_sound_detector.md)

El sistema cuenta con un modo de operación secundario diseñado para la interacción humana directa a través de un software de terminal (como PuTTY, Tera Term o el Monitor Serie de Arduino), sin necesidad de usar el Dashboard de Python.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. El Comando `term`](#sec-1)

### <a id="indice-2"></a> [2. Modo Menú Interactivo (`menu_usb`)](#sec-2)
<a id="indice-2-1"></a> [2.1 Características del Menú](#sec-2-1)<br>

### <a id="indice-3"></a> [3. Cómo Volver al Modo de Comandos (Python)](#sec-3)

### <a id="indice-4"></a> [4. Detalles de Implementación (FreeRTOS)](#sec-4)

### <a id="indice-5"></a> [5. Archivos Involucrados](#sec-5)

</div>

---

<a id="sec-1"></a>
## **[1. El Comando `term`](#indice-1)**

Este comando actúa como un "puente" entre el modo de comandos automáticos (Python) y el modo de menú interactivo (Terminal).

**Sintaxis:** `term` (sin argumentos)

*   **Efecto**: Cambia la variable de estado `mode` en el firmware.
*   **Respuesta**: `[MODE] switched to terminal`

---

<a id="sec-2"></a>
## **[2. Modo Menú Interactivo (`menu_usb`)](#indice-2)**

Una vez activado el modo terminal, el STM32 enviará por el puerto USB un menú de opciones visual. A diferencia del modo Python (que espera comandos ASCII específicos), el modo Terminal espera que el usuario pulse un número y la tecla `ENTER`.

<a id="sec-2-1"></a>
### **[2.1 Características del Menú](#indice-2-1)**

*   **Interactividad**: Permite probar periféricos (LEDs, DAC, Sensores) de forma rápida sin programar scripts.
*   **Depuración**: Muestra logs de texto legibles por humanos y tiempos de ejecución.
*   **Visualización**: Incluye opciones para "limpiar pantalla" (`\f`) y formatear la salida tipo tabla.

---

<a id="sec-3"></a>
## **[3. Cómo Volver al Modo de Comandos (Python)](#indice-3)**

Para que el Dashboard de Python pueda volver a tomar el control del sensor, es necesario salir del modo terminal.

**Procedimiento:**
1.  En el menú de la terminal, seleccionar la opción correspondiente (típicamente la **opción 15**).
2.  El firmware pondrá la variable `mode = 0`.
3.  El sistema dejará de enviar el menú y volverá a esperar comandos en formato `Comando:Paremetros`.

---

<a id="sec-4"></a>
## **[4. Detalles de Implementación (FreeRTOS)](#indice-4)**

La tarea `Task_CommandManager` gestiona este cambio de contexto:

```c
while (1) {
  if (mode == 1) {
    mode = menu_usb();        // Modo humano
  } else {
    mode = command_manager();  // Modo máquina (Python)
  }
  osDelay(1);
}
```

---

<a id="sec-5"></a>
## **[5. Archivos Involucrados](#indice-5)**

*   [`command_manager.c`](../../Sensor13/Commands/Src/command_manager.c): Detecta el comando `term`.
*   [`menu.c`](../../Sensor13/Core/Src/menu.c): Contiene el dibujo del menú y la lógica de las opciones.
*   [`app_freertos.c`](../../Sensor13/Core/Src/app_freertos.c): Gestiona la alternancia entre ambos mundos.

---
*Nota: Este modo fue la base inicial del proyecto y sigue siendo la herramienta más útil para el "bring-up" de hardware nuevo antes de integrarlo en el Dashboard.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
