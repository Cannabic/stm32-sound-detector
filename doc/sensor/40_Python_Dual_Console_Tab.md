<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [40 - Pestaña Consola Dual](./00_sound_detector.md)

## Índice

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)
### <a id="indice-2"></a> [2. Funciones Principales](#sec-2)
### <a id="indice-3"></a> [3. Detalles de Implementación](#sec-3)

---

## **[1. Archivos de Referencia](#indice-1)**

*   `PySensor3/main_window.py`
*   `PySensor3/tabs/tab_dual_serial_console.py`
*   `PySensor3/serial_manager.py`

---

## **[2. Funciones Principales](#indice-2)**

*   Gestión de dos conexiones serie independientes (`Board A` y `Board B`).
*   Monitorización simultánea de tráfico RX para ambas placas.
*   Envío manual de comandos TX desde la propia interfaz.
*   Refresco de puertos COM disponibles y limpieza de consola por placa.

---

## **[3. Detalles de Implementación](#indice-3)**

*   La pestaña actúa como propietaria del ciclo de vida de ambas conexiones serie.
*   Cada enlace usa un `SerialManagerThread` dedicado para recepción asíncrona.
*   El estado de conexión se propaga al resto de pestañas de `PySensor3` mediante `connect_signals()`.

---
**METADATOS DEL DOCUMENTO**
*   **Estado:** Hoja base creada
