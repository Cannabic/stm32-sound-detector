<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [42 - Pestaña 4-Channel Signal Generator](./00_sound_detector.md)

## Índice

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)
### <a id="indice-2"></a> [2. Funciones Principales](#sec-2)
### <a id="indice-3"></a> [3. Estado y Limitaciones](#sec-3)

---

## **[1. Archivos de Referencia](#indice-1)**

*   `PySensor3/main_window.py`
*   `PySensor3/tabs/tab_signal_generator_four.py`
*   `PySensor3/status/estado_proyecto.md`

---

## **[2. Funciones Principales](#indice-2)**

*   Control coordinado de cuatro canales DAC repartidos entre dos placas STM32.
*   Uso del comando `Set2Signals` para sincronizar los dos DAC internos de cada placa.
*   Gestión de `Add Signal`, `Reset Signal` y consola de salida por placa.
*   Parámetros compartidos por placa para frecuencia y número de muestras.

---

## **[3. Estado y Limitaciones](#indice-3)**

*   La sincronización interna dentro de una misma placa está validada.
*   La sincronización entre dos placas distintas sigue limitada por la falta de reloj o trigger común.
*   Esta pestaña constituye la línea principal de trabajo actual de `PySensor3`.

---
**METADATOS DEL DOCUMENTO**
*   **Estado:** Hoja base creada
