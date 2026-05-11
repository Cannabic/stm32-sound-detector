<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [41 - Pestaña Signal Generator Dual](./00_sound_detector.md)

## Índice

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)
### <a id="indice-2"></a> [2. Funciones Principales](#sec-2)
### <a id="indice-3"></a> [3. Detalles de Implementación](#sec-3)

---

## **[1. Archivos de Referencia](#indice-1)**

*   `PySensor3/main_window.py`
*   `PySensor3/tabs/tab_signal_generator_dual.py`
*   `PySensor3/tabs/tab_dual_serial_console.py`

---

## **[2. Funciones Principales](#indice-2)**

*   Generación de señales DAC para dos placas desde una sola aplicación.
*   Control independiente de parámetros por placa.
*   Envío de comandos base como `SetSignal`, `AddSignal` y `SetOffset`.
*   Visualización de la respuesta serie asociada a cada generador.

---

## **[3. Detalles de Implementación](#indice-3)**

*   La pestaña reutiliza las conexiones creadas en la consola dual.
*   El flujo se apoya en la arquitectura serie compartida de `PySensor3`.
*   Se usa como paso intermedio entre la consola manual y la generación coordinada de cuatro canales.

---
**METADATOS DEL DOCUMENTO**
*   **Estado:** Hoja base creada
