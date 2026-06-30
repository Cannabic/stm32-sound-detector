<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [20 - Arquitectura de la Aplicación Dashboard (PySensor2)](./00_sound_detector.md)

La aplicación **Dashboard** está desarrollada en Python utilizando el framework **PyQt5**. Su función principal es actuar como interfaz de control, visualización y análisis para el sensor basado en el microcontrolador STM32G473.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia del Núcleo](#sec-1)

### <a id="indice-2"></a> [2. Estructura de la Arquitectura](#sec-2)
<a id="indice-2-1"></a> [2.1 Modelo de Concurrencia (Multi-threading)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Modularidad Basada en Pestañas (Tabs)](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Sistema de Comunicación Interna (Qt Signals)](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Flujo de Datos Típico](#sec-3)

### <a id="indice-4"></a> [4. Tecnologías Utilizadas](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia del Núcleo](#indice-1)**
*   **Punto de Entrada**: [`main.py`](../../PySensor2/main.py)
*   **Ventana Principal**: [`main_window.py`](../../PySensor2/main_window.py)
*   **Gestión Serie**: [`serial_manager.py`](../../PySensor2/serial_manager.py)

---

<a id="sec-2"></a>
## **[2. Estructura de la Arquitectura](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Modelo de Concurrencia (Multi-threading)](#indice-2-1)**
Para evitar que la interfaz se bloquee, la aplicación utiliza:
*   **GUI Thread**: Gestión de la interfaz y gráficas.
*   **SerialManagerThread**: Monitoriza el puerto serie y emite señales asíncronas.

<a id="sec-2-2"></a>
### **[2.2 Modularidad Basada en Pestañas (Tabs)](#indice-2-2)**
Cada funcionalidad (FFT, DOA, etc.) reside en su propia pestaña heredada de `QWidget`. Se encuentran en `PySensor2/tabs/`.

<a id="sec-2-3"></a>
### **[2.3 Sistema de Comunicación Interna (Qt Signals)](#indice-2-3)**
El `SerialManagerThread` emite `data_received(str)`. Cada pestaña filtra y procesa los mensajes que le competen mediante un parser interno.

---

<a id="sec-3"></a>
## **[3. Flujo de Datos Típico](#indice-3)**
1. El usuario pulsa un botón.
2. La pestaña envía un comando ASCII (ej: `ADC_FFT\n`).
3. El micro devuelve ráfagas de datos.
4. El hilo serie las captura y emite una señal.
5. La pestaña dibuja los datos en `PyQtGraph`.

---

<a id="sec-4"></a>
## **[4. Tecnologías Utilizadas](#indice-4)**
* **PyQt5**: Interfaz de usuario.
* **PyQtGraph**: Gráficas de alto rendimiento.
* **pySerial**: Comunicación de bajo nivel.
* **NumPy**: Procesamiento de datos.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
*   **Módulo:** Software Core
*   **Framework:** PyQt5 + PyQtGraph
