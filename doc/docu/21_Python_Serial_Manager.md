<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [21 - Motor de Comunicaciones (Serial Manager)](./00_sound_detector.md)

El **Serial Manager** es el componente encargado de gestionar la comunicación bidireccional entre el Dashboard (Python) y el Firmware (STM32). Utiliza un modelo asíncrono basado en hilos para garantizar que la interfaz de usuario nunca se bloquee, independientemente del volumen de datos recibido.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)

### <a id="indice-2"></a> [2. Arquitectura del Sistema](#sec-2)
<a id="indice-2-1"></a> [2.1 El Hilo de Lectura (`SerialManagerThread`)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 El Ciclo de Vida de la Conexión](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Flujo de Envío y Recepción](#sec-3)
<a id="indice-3-1"></a> [3.1 Transmisión (TX)](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Recepción (RX) y Filtrado](#sec-3-2)<br>

### <a id="indice-4"></a> [4. Detalles Técnicos Claros](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**

*   **Gestor de Hilo**: [`serial_manager.py`](../../PySensor2/serial_manager.py)
*   **Interfaz de Control**: [`tab_serial_console.py`](../../PySensor2/tabs/tab_serial_console.py)

---

<a id="sec-2"></a>
## **[2. Arquitectura del Sistema](#indice-2)**

La comunicación serie se divide en dos responsabilidades claramente diferenciadas:

<a id="sec-2-1"></a>
### **[2.1 El Hilo de Lectura (`SerialManagerThread`)](#indice-2-1)**

Ubicado en [`serial_manager.py`](../../PySensor2/serial_manager.py), este hilo (`QThread`) se ejecuta en segundo plano desde que se establece la conexión.
*   **Bucle de Recepción**: Realiza una comprobación continua (`while running`) del buffer de entrada del puerto serie.
*   **Lectura No Bloqueante**: Utiliza `readline()` de la librería `pySerial`.
*   **Emisión de Señales**: Cada vez que recibe una línea terminada en `\n`, emite la señal `data_received.emit(line)`. Esto "inyecta" los datos en el hilo principal de la aplicación de forma segura.

<a id="sec-2-2"></a>
### **[2.2 El Ciclo de Vida de la Conexión](#indice-2-2)**

La lógica de conexión se centraliza en la pestaña de consola ([`tab_serial_console.py`](../../PySensor2/tabs/tab_serial_console.py)):
*   **Enumeración**: Utiliza `serial.tools.list_ports` para detectar automáticamente los puertos COM disponibles.
*   **Configuración**: Por defecto, utiliza una velocidad de **921600 baudios** para soportar el flujo masivo de datos de FFT y ADC.
*   **Notificación a Pestañas**: Cuando se conecta un puerto, la consola recorre todas las pestañas abiertas y ejecuta su método `connect_signals()`, asegurando que todos los módulos empiecen a escuchar al `SerialManagerThread`.

---

<a id="sec-3"></a>
## **[3. Flujo de Envío y Recepción](#indice-3)**

<a id="sec-3-1"></a>
### **[3.1 Transmisión (TX)](#indice-3-1)**

El envío de comandos es directo:
1.  Una pestaña llama a `self.parent.serial_port.write()`.
2.  El comando se formatea como ASCII y se añade un salto de línea (`\n`).
3.  Es una operación rápida que no suele requerir hilos adicionales.

<a id="sec-3-2"></a>
### **[3.2 Recepción (RX) y Filtrado](#indice-3-2)**

Dado que todos los datos llegan por el mismo hilo, el filtrado es responsabilidad del destinatario (las pestañas):
*   **Consola**: Muestra todo el tráfico raw para depuración.
*   **Pestaña ADC/FFT**: Ignora mensajes de texto y solo procesa líneas que empiezan por el marcador de datos (ej: `[ADC]`).
*   **Transfer Function**: Filtra los valores RMS devueltos por el firmware.

---

<a id="sec-4"></a>
## **[4. Detalles Técnicos Claros](#indice-4)**

*   **Librería Base**: `pySerial`.
*   **Control de CPU**: El hilo de lectura incluye un `time.sleep(0.05)` para evitar saturar un núcleo de la CPU cuando no hay tráfico de datos.
*   **Robustez**: El parser de lectura utiliza `decode(errors="ignore")` para evitar que caracteres corruptos o ruidos en el arranque del puerto serie tiren abajo la aplicación.

---
*Nota: Este componente es crítico. Si el Serial Manager falla, toda la visibilidad del sensor se pierde.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
