<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [43 - Pestaña Signal Generator From Profile](./00_sound_detector.md)

## Índice

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)
### <a id="indice-2"></a> [2. Funciones Principales](#sec-2)
### <a id="indice-3"></a> [3. Estado y Evolución Prevista](#sec-3)

---

## **[1. Archivos de Referencia](#indice-1)**

*   `PySensor3/main_window.py`
*   `PySensor3/tabs/tab_signal_generator_profile.py`
*   `PySensor3/tabs/profiles/`
*   `PySensor3/status/estado_proyecto.md`

---

## **[2. Funciones Principales](#indice-2)**

*   Carga de perfiles de texto por canal.
*   Interpretación de líneas `SET` y `ADD`.
*   Traducción de perfiles a comandos serie para ejecución secuencial.
*   Visualización local del contenido del perfil y del eco de comandos enviados.

---

## **[3. Estado y Evolución Prevista](#indice-3)**

*   La pestaña ya permite ejecutar secuencias simples por canal.
*   Se perfila como base para ensayos reproducibles y escenarios más complejos.
*   Queda abierta la posible incorporación de generación o simulación de ruido.

---
**METADATOS DEL DOCUMENTO**
*   **Estado:** Hoja base creada
