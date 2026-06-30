<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [00 - Sistema STM32F103 Indicator](./00_indicator.md)

Este documento actúa como la **Única Fuente de Verdad (SSOT)** inicial para entender la arquitectura actual del sistema STM32F103 Indicator. Sirve de puente entre el firmware C, la aplicación Python `PyIndicator`, el hardware de la placa Indicator y la documentación técnica asociada.

El documento está pensado como punto de entrada y se irá completando progresivamente. Las secciones o documentos que todavía no existan se dejan como referencia de trabajo futura.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estructura del Ecosistema](#sec-1)

### <a id="indice-2"></a> [2. Descripción Técnica](#sec-2)
<a id="indice-2-1"></a> [2.1 Firmware](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Hardware y Documentación Técnica](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Aplicación PyIndicator](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Documentación Externa y Datasheets](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Estado Actual y Líneas de Trabajo](#sec-2-5)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Estructura del Ecosistema](#indice-1)**

El proyecto se divide, por ahora, en cuatro grandes bloques:

1.  **Firmware Indicator**: familia de proyectos STM32F103 que evolucionan por versiones (`Indicator01`, `Indicator02`, `Indicator03`, `Indicator04`).
2.  **Aplicación Python (`PyIndicator`)**: interfaz Qt5 para pruebas, control de LEDs, consola serie y visualización del magnetómetro.
3.  **Hardware Indicator**: documentación de PCB, netlists, esquemático, modificaciones manuales y revisión del bloque IMU/magnetómetro.
4.  **Documentación técnica**: datasheets, revisiones y notas de implementación relacionadas con la placa y el módulo magnetómetro.

---

<a id="sec-2"></a>
## **[2. Descripción Técnica](#indice-2)**

Las hojas siguientes describen, de forma estructurada, las distintas partes del proyecto y su funcionamiento técnico. Esta lista es inicial y se ampliará a medida que se consoliden las versiones de firmware, la GUI y la documentación de hardware.

<a id="sec-2-1"></a>
### **[2.1 Firmware](#indice-2-1)**

Versiones actuales del firmware:

*   **Indicator01**: versión base funcional con menú UART/RS485, control de LEDs, parpadeo no bloqueante de `LED_STATUS` y protección contra exceso de LEDs encendidos.
*   **Indicator02**: evolución de `Indicator01` con inicialización I2C y pruebas de detección/escaneo del magnetómetro.
*   **Indicator03**: integración del driver HMC5883L siguiendo una estructura componente/BSP/aplicación, con lectura de ID y datos `XYZ` raw.
*   **Indicator04**: interfaz por comandos ASCII, sin menú numérico ni salida UART espontánea, con comandos de LED, magnetómetro y reset.

Documentos previstos:

*   [01 - Progresion Firmware Indicator](./01_Firmware_Progression.md): progresion de funcionalidades entre `Indicator01` y `Indicator10`.
*   `02_Protocolo_Comunicacion.md`: formato de comandos y respuestas serie de `Indicator04`.
*   `03_Comando_LED.md`: comando `led:ID,ACTION` y protección de LEDs.
*   `04_Comandos_Magnetometro.md`: comandos `MagInit`, `ReadMagID` y `ReadMag`.
*   `05_Driver_HMC5883L.md`: estructura del driver componente/BSP/aplicación.
*   [06 - Capacidades IMU / Magnetómetro Indicator](./06_IMU_Magnetometro_Capacidades.md): estado actual, comparación con STM32G473-SENSOR y roadmap HMC5883L.

<a id="sec-2-2"></a>
### **[2.2 Hardware y Documentación Técnica](#indice-2-2)**

Documentación y revisiones disponibles:

*   [Revisión de Hardware - Netlists](../../Indicator_hw/bin_pcb/21_Netlist/netlist_review.md): revisión progresiva de netlists, mapeo de pines, bloque IMU y observaciones de hardware.
*   [Datasheet HMC5883L transcrito](../../Indicator_hw/pdfs/HMC5883L.md): transcripción parcial y estructurada del datasheet del magnetómetro HMC5883L.
*   [Datasheet QMC5883P transcrito](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.md): transcripción estructurada del datasheet del magnetómetro QMC5883P usado en una variante discreta de la tarjeta Indicator.

Puntos relevantes ya identificados:

*   `PB6` se usa como `I2C.SCL`.
*   `PB7` se usa como `I2C.SDA`.
*   `PB5` queda asociado a `MAG_INT` / `DRDY`, pero actualmente el firmware lee el magnetómetro por polling.
*   Existen dos variantes reales de tarjeta Indicator en pruebas:
    *   una tarjeta con módulo externo tipo GY-273/HMC5883L o similar;
    *   una tarjeta con chip discreto `QMC5883P` montado como `U13`.
*   Algunos módulos GY-273 vendidos como HMC5883L pueden montar realmente otro chip; la identificación fiable se hace por escaneo I2C.
*   Para la tarjeta con `QMC5883P`, la dirección I2C esperada es `0x2C` y el registro `CHIPID` (`0x00`) debe devolver `0x80`.

Documentos previstos:

*   [10 - Pruebas y Problemas](./10_Pruebas_y_problemas.md) (alemán: [10_Tests_und_Probleme.md](../../doc_de/indicator/10_Tests_und_Probleme.md)): registro de pruebas con batería integrada, problemas de ensamblaje (rutado de bus USB) y soluciones físicas.
*   `11_IMU_Magnetometro_Hardware.md`: conexión real del módulo magnetómetro y diferencias frente al diseño original.
*   `12_Mapeo_Pines.md`: mapeo consolidado MCU/firmware/hardware.

#### **Imágenes de las tarjetas físicas:**

<p align="center">
  <img src="../../fotos/Indicator_board.jpg" alt="Tarjeta Indicator física" width="48%">
  <img src="../../fotos/Sensor_and_Indicator_board.jpg" alt="Tarjetas Sensor e Indicator físicas" width="48%">
</p>
<p class="figure-caption" align="center">Izquierda: Tarjeta Indicator montada en su caja. Derecha: Tarjetas de pruebas Sensor e Indicator juntas.</p>

<a id="sec-2-3"></a>
### **[2.3 Aplicación PyIndicator](#indice-2-3)**

`PyIndicator` es la aplicación Qt5/Python usada para interactuar con `Indicator04` desde el PC.

Estado actual:

*   Ventana principal adaptada desde `PySensor2`.
*   Pestaña de consola serie.
*   Pestaña de pruebas de LEDs, compatible con el comando `led`.
*   Pestaña Acc/Mag heredada de `PySensor2`, pendiente de adaptación completa a la placa Indicator.

Observaciones actuales:

*   La pestaña de LEDs ya usa IDs `1..14` y filtra respuestas tipo `[LED,...]`.
*   El firmware limita de forma segura el número de LEDs simultáneamente encendidos entre `LED1..LED12`.
*   La pestaña de magnetómetro debe conservar una estructura parecida a la de `PySensor2`, pero adaptada al hecho de que Indicator solo tiene magnetómetro, no acelerómetro.
*   El heading será necesario más adelante, aunque no se implemente de forma inmediata.

Documentos previstos:

*   `20_PyIndicator_Architecture.md`: estructura general de la aplicación.
*   `21_PyIndicator_Serial_Manager.md`: gestión de puerto serie y señales Qt.
*   `22_PyIndicator_LED_Tab.md`: pestaña de control/pruebas de LEDs.
*   `23_PyIndicator_Magnetometer_Tab.md`: pestaña de magnetómetro y heading.

<a id="sec-2-4"></a>
### **[2.4 Documentación Externa y Datasheets](#indice-2-4)**

Material técnico local:

*   [HMC5883L.pdf](../../Indicator_hw/pdfs/HMC5883L.pdf): datasheet original usado como referencia.
*   [HMC5883L.md](../../Indicator_hw/pdfs/HMC5883L.md): transcripción Markdown siguiendo la metodología del proyecto.
*   [qmc5883P.pdf](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.pdf): datasheet original usado para la variante discreta QMC5883P.
*   [qmc5883P.md](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.md): transcripción Markdown siguiendo la metodología del proyecto.

Referencias externas de contexto:

*   Módulo comercial tipo GY-273/HMC5883L o similar. En algunos casos, estos módulos pueden montar otro chip aunque se vendan bajo nombres relacionados con HMC5883L.

<a id="sec-2-5"></a>
### **[2.5 Estado Actual y Líneas de Trabajo](#indice-2-5)**

Estado actual resumido:

*   `Indicator01`, `Indicator02`, `Indicator03` e `Indicator04` compilan por CMake.
*   `Indicator01`, `Indicator02` e `Indicator03` mantienen interfaz de menú UART.
*   `Indicator04` usa interfaz de comandos y es la versión objetivo para la GUI `PyIndicator`.
*   La capa segura `IND_LED_On`, `IND_LED_Off` e `IND_LED_Toggle` limita el uso simultáneo de `LED1..LED12`.
*   El driver HMC5883L está integrado en firmware y funciona si el módulo responde en dirección I2C `0x1E`.
*   La tarjeta con `QMC5883P` discreto está en fase de bring-up: antes de crear driver se probará detección I2C mínima desde `Indicator02`.
*   La hoja [06 - Capacidades IMU / Magnetómetro Indicator](./06_IMU_Magnetometro_Capacidades.md) resume las capacidades actuales y las funciones HMC5883L pendientes más útiles.

Líneas de trabajo próximas:

*   Adaptar la pestaña de magnetómetro de `PyIndicator`.
*   Confirmar por firmware que el `QMC5883P` responde en `0x2C` y devuelve `CHIPID=0x80`.
*   Mantener capacidad futura de heading.
*   Documentar el protocolo de comandos de `Indicator04`.
*   Consolidar la documentación del hardware real frente al diseño original de la hoja IMU.
*   Decidir si se mantiene soporte separado HMC5883L/QMC5883P o si se añade detección multi-chip común.

---

**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 30/06/2026
*   **Estado:** Documento índice actualizado con variantes HMC5883L/GY-273, QMC5883P y pruebas de hardware
*   **Ámbito:** STM32F103 Indicator, firmware, PyIndicator, hardware y documentación técnica
