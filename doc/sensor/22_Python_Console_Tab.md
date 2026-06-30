<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [22 - Pestaña: Consola y Terminal Serial](./00_sound_detector.md)

La pestaña de **Consola Serial** es la interfaz primaria de interacción con el sistema. Aunque su apariencia es la de una terminal de texto simple, desempeña el papel crítico de **gestor del ciclo de vida de la conexión** para toda la aplicación.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)

### <a id="indice-2"></a> [2. Funciones Principales](#sec-2)
<a id="indice-2-1"></a> [2.1 Gestión de la Conexión](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Monitor de Tráfico (RX)](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Envío de Comandos Manuales (TX)](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Detalles de Implementación](#sec-3)

</div>

---

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**

*   **Interfaz de la Pestaña**: [`tab_serial_console.py`](../../PySensor2/tabs/tab_serial_console.py)

---

<a id="sec-2"></a>
## **[2. Funciones Principales](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Gestión de la Conexión](#indice-2-1)**

A diferencia de otras pestañas que solo consumen datos, esta es la única que tiene permiso para abrir y cerrar el puerto serie:
*   **Enumeración de Puertos**: Identifica dinámicamente los dispositivos COM/tty conectados al PC.
*   **Configuración de Velocidad**: Permite seleccionar el baud-rate (típicamente **921600** para este proyecto).
*   **Orquestación**: Al conectar, instancia el [Serial Manager](./21_Python_Serial_Manager.md) y notifica al resto de las pestañas para que sincronicen sus señales.

<a id="sec-2-2"></a>
### **[2.2 Monitor de Tráfico (RX)](#indice-2-2)**

El cuadro de texto principal (`QPlainTextEdit`) actúa como un monitor "raw":
*   Muestra **cada línea** que llega desde el STM32 sin aplicar ningún filtro.
*   Es la herramienta principal para depurar el protocolo y verificar que los comandos de otros módulos (como FFT o Sensores) están recibiendo respuesta.

<a id="sec-2-3"></a>
### **[2.3 Envío de Comandos Manuales (TX)](#indice-2-3)**

A través de la línea de entrada inferior, el usuario puede enviar comandos ASCII directamente al microcontrolador:
*   Útil para probar comandos nuevos o configuraciones manuales no implementadas en botones.
*   Añade automáticamente el carácter de terminación `\n` requerido por el [Command Manager del microcontrolador](./12_Command_Manager_Internal.md).

---

<a id="sec-3"></a>
## **[3. Detalles de Implementación](#indice-3)**

*   **Hilo Seguro**: Las actualizaciones de la consola se realizan a través de la señal `data_received`, lo que garantiza que la interfaz no se bloquee aunque el flujo de texto sea muy ráfaga.
*   **Auto-Scroll**: La consola mantiene siempre el foco en la última línea recibida para facilitar el seguimiento en tiempo real.
*   **Limpieza**: Incluye un botón para vaciar el buffer visual sin afectar a la conexión serie subyacente.

---
*Nota: Esta pestaña debe ser la primera en utilizarse al abrir la aplicación; sin una conexión activa aquí, el resto de botones de las demás pestañas no tendrán efecto.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
