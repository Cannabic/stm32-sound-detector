<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [00 - Sistema de Detección Acústica por TDOA](./00_sound_detector.md)

Este documento actúa como la **Única Fuente de Verdad (SSOT)** para entender la arquitectura actual del sistema. Sirve de puente entre el firmware (C), la interfaz de usuario (Python) y los requisitos técnicos.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estructura del Ecosistema](#sec-1)

### <a id="indice-2"></a> [2. Especificaciones Técnicas (specs)](#sec-2)

### <a id="indice-3"></a> [3. Matriz de Funcionalidades (Realidad Actual)](#sec-3)

### <a id="indice-4"></a> [4. Documentación del Código (Microcontrolador - C)](#sec-4)
<a id="indice-4-1"></a> [4.1 Arquitectura del Sistema](#sec-4-1)<br>
<a id="indice-4-2"></a> [4.2 Algoritmos y Procesamiento](#sec-4-2)<br>
<a id="indice-4-3"></a> [4.3 Hardware y Periféricos](#sec-4-3)<br>

### <a id="indice-5"></a> [5. Documentación del Código (Dashboard - Python)](#sec-5)
<a id="indice-5-1"></a> [5.1 Core e Infraestructura Base](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 Módulos Funcionales (Pestañas / Tabs)](#sec-5-2)<br>
<a id="indice-5-3"></a> [5.3 Servicios y Utilidades](#sec-5-3)<br>

### <a id="indice-6"></a> [6. Próximos Pasos (Hoja de Roadmap)](#sec-6)

</div>

---

<a id="sec-1"></a>
## **[1. Estructura del Ecosistema](#indice-1)**

El proyecto se divide en tres grandes bloques:

1.  **Firmware (Sensor13)**: Microcontrolador STM32G473. Procesa señales, ejecuta algoritmos DSP y responde a comandos por USB-CDC.
2.  **Dashboard (PySensor2)**: Aplicación Qt5 en Python para visualizar datos, controlar el sensor y realizar análisis estadísticos avanzados.
3.  **Memoria Técnica (doc)**: Historial de desarrollo, especificaciones y manuales.

---

<a id="sec-2"></a>
## **[2. Especificaciones Técnicas (specs)](#indice-2)**

He formalizado el funcionamiento de los bloques actuales en los siguientes documentos:

*   [01 - Protocolo de Comunicación](./01_Protocolo_Comunicacion.md): Reglas de intercambio ASCII y USB-CDC.
*   [02 - Comando LED](./02_Comando_LED.md): Control de indicadores visuales.
*   [03 - Generación de Señal](./03_Comandos_Generacion_Señal.md): Funciones DAC (SetSignal, AddSignal, Offset).
*   [04 - Frecuencia de Muestreo](./04_Comando_Frecuencia_Muestreo.md): Configuración de tiempos y Timers.
*   [05 - Adquisición ADC](./05_Comandos_Adquisicion_ADC.md): Captura de audio raw de los 4 micrófono.
*   [06 - Procesamiento FFT](./06_Comandos_Procesamiento_FFT.md): Transformada de Fourier y espectros.
*   [07 - Navegación/Inerciales](./07_Comandos_Navegacion_Inerciales.md): Lecturas de Acelerómetro y Magnetómetro.
*   [08 - Correlación Cruzada](./08_Comandos_Correlacion_Cruzada.md): Cálculo de retardos TDOA (Lags).
*   [09 - Modo Terminal](./09_Modo_Terminal_Consola.md): Menú interactivo tipo consola.
*   [10 - Respuesta Frecuencial](./10_Analisis_Respuesta_Frecuencial.md): Barrido DAC + Medición RMS (Filtros).
*   [11 - Revisión Filtro DOA](./11_Revision_Filtro_Analogico_DOA.md): Análisis y ajuste del ancho de banda y ganancia para TDOA.
*   [12 - Command Manager Interno](./12_Command_Manager_Internal.md): Despacho de comandos, parseo y arquitectura interna del núcleo de control.
*   [13 - Arquitectura de Adquisición ADC](./13_Arquitectura_Adquisicion_ADC.md): DMA, buffers, sincronización y flujo de captura en tiempo real.
*   [14 - Algoritmos DSP Internos](./14_Algoritmos_DSP_Internos.md): Implementación de FFT, RMS y procesamiento digital en firmware.
*   [15 - Localización Sonora DOA/TDOA](./15_Localizacion_Sonora_DOA_TDOA.md): Fundamentos y lógica de estimación angular basada en retardos.
*   [16 - Simulación Filtro Analógico](./16_Simulacion_Filtro_Analogico.md): Análisis de respuesta en frecuencia, polos/ceros y optimización de componentes (LTspice).
*   [20 - Arquitectura de la App Python](./20_Python_App_Architecture.md): Estructura global del dashboard y organización de módulos.
*   [21 - Serial Manager Python](./21_Python_Serial_Manager.md): Motor de comunicaciones, hilos y protocolo host-device.
*   [22 - Pestaña Consola](./22_Python_Console_Tab.md): Terminal serie, conexión y control manual desde la GUI.
*   [23 - Pestaña LEDs](./23_Python_LED_Control_Tab.md): Automatización de pruebas visuales y control de LEDs.
*   [24 - Pestaña Signal Generator](./24_Python_Signal_Generator_Tab.md): Generación de tonos y configuración de señales DAC desde Python.
*   [25 - Pestaña ADC/FFT](./25_Python_ADC_FFT_Tab.md): Visualización temporal y espectral de los 4 canales.
*   [26 - Pestaña Acc/Mag](./26_Python_Acc_Mag_Tab.md): Monitorización de acelerómetro y magnetómetro en la interfaz.
*   [27 - Pestaña X-Corr](./27_Python_XCorr_Tab.md): Visualización de correlaciones y retardos entre micrófono.
*   [28 - Algoritmo DOA (variante 1)](./28_Python_DOA_Tab.md): Evolución funcional e histórica de la pestaña DOA y sus variantes.
*   [29 - Algoritmo DOA (variante 2)](./29_Python_DOA2_Tab.md): Diagnóstico estadístico del cálculo de correlación en el microcontrolador.
*   [30 - Algoritmo DOA (DOA v9)](./30_Python_DOA-DOA9_Tab.md): Estimación y representación de dirección de llegada.
*   [31 - Pestaña Transfer Function](./31_Python_Transfer_Function_Tab.md): Herramienta Python para caracterización automática de filtros.
*   [32 - MCU Monitor (DE)](./32_Python_MCU_Monitor_Tab_DE.md): Versión en alemán del monitor estadístico DOA2.

---

<a id="sec-3"></a>
## **[3. Matriz de Funcionalidades (Realidad Actual)](#indice-3)**

| Pestaña en Python | Módulo Firmware (C) | Especificación | Estado |
| :--- | :--- | :--- | :--- |
| **1. Console** | `command_manager.c` | [Protocolo](./01_Protocolo_Comunicacion.md) | Operativo |
| **2. Random LEDs** | `led_command.c` | [LEDs](./02_Comando_LED.md) | Operativo |
| **3. Signal Gen** | `signal_commands.c` | [DAC Gen](./03_Comandos_Generacion_Senal.md) | Operativo |
| **N/A** (Global) | `set_sampling_frequency_command.c` | [Sampling](./04_Comando_Frecuencia_Muestreo.md) | Operativo |
| **4. ADC/FFT** | `read_adc_fft_command.c` | [ADC/FFT](./06_Comandos_Procesamiento_FFT.md) | Operativo |
| **5. Acc/Mag** | `accelerometer.c` / `magnetometer.c` | [Inerciales](./07_Comandos_Navegacion_Inerciales.md) | Operativo |
| **6. FFTs stat** | `fft_stats_command.c` | [FFT Stats](./06_Comandos_Procesamiento_FFT.md) | Operativo |
| **7. X-Corr** | `read_adc_xcorr_command.c` | [X-Correlation](./08_Comandos_Correlacion_Cruzada.md) | Operativo |
| **8. Transfer Func** | N/A (Orquestado Python) | [Response](./10_Analisis_Respuesta_Frecuencial.md) | Operativo |
| **9. DOA** | `sound_detection_command.c` | [Filtro DOA](./11_Revision_Filtro_Analogico_DOA.md) | Desarrollo |
| **10. MCU Monitor** | N/A (Consolidado Stats) | [Monitor MCU](./29_Python_DOA2_Tab.md) | Operativo |

---

<a id="sec-4"></a>
## **[4. Documentación del Código (Microcontrolador - C)](#indice-4)**

Esta sección detalla la **arquitectura interna** y la lógica de implementación en el firmware (`Sensor13/`). Es la guía para desarrolladores que necesiten modificar o ampliar el comportamiento del microcontrolador.

<a id="sec-4-1"></a>
### **[4.1 Arquitectura del Sistema](#indice-4-1)**

*   [**Gestión de Comandos (Command Manager)**](./12_Command_Manager_Internal.md): Filosofía de despacho modular, parseo de argumentos y delegación de responsabilidades.
*   [**Sistemas de Adquisición (ADC/DMA)**](./13_Arquitectura_Adquisicion_ADC.md): Mecanismos de disparo por hardware, gestión de buffers circulares y sincronización por interrupciones.
*   **Generación de Señales (DAC)**: Control de periféricos DAC, buffers de LUT (Look-Up Table) y mezcla de señales en tiempo real.

<a id="sec-4-2"></a>
### **[4.2 Algoritmos y Procesamiento](#indice-4-2)**

*   [**Procesamiento Digital de Señal (DSP)**](./14_Algoritmos_DSP_Internos.md): Implementación de FFT (CMSIS-DSP), cálculos de potencia RMS y tratamiento de señales en el dominio de la frecuencia.
*   [**Localización Sonora (DOA/TDOA)**](./15_Localizacion_Sonora_DOA_TDOA.md): Lógica de correlación cruzada, estimación de retardos temporales (Lags) y filtrado de eventos por energía.

<a id="sec-4-3"></a>
### **[4.3 Hardware y Periféricos](#indice-4-3)**

*   **Sensores e Interfaces**: Drivers de bajo nivel para acelerómetro/magnetómetro (I2C), configuración de UART de alta velocidad y control de indicadores GPIO.
*   [**Simulación de Acondicionamiento (LTspice)**](./16_Simulacion_Filtro_Analogico.md): Verificación teórica de la etapa analógica de audio y respuesta en frecuencia.

---

<a id="sec-5"></a>
## **[5. Documentación del Código (Dashboard - Python)](#indice-5)**

<a id="sec-5-1"></a>
### **[5.1 Core e Infraestructura Base](#indice-5-1)**

*   [**Arquitectura Global (PyQt5)**](./20_Python_App_Architecture.md): Ciclo de vida, hilos y estructura de la App.
*   [**Motor de Comunicaciones (Serial Manager)**](./21_Python_Serial_Manager.md): Protocolo bi-direccional y gestión de hilos.
*   **Sistema de Visualización (PyQtGraph)**: Cómo gestionamos gráficas de alta velocidad y buffers circulares.

<a id="sec-5-2"></a>
### **[5.2 Módulos Funcionales (Pestañas / Tabs)](#indice-5-2)**

*   [**Consola y Terminal**](./22_Python_Console_Tab.md): Interfaz de comandos raw y debug.
*   [**Control de LEDs**](./23_Python_LED_Control_Tab.md): Lógica de los tests visuales.
*   [**Generador de Funciones (DAC)**](./24_Python_Signal_Generator_Tab.md): Control de amplitud, frecuencia y mezcla de señales.
*   [**Analizador de Espectro (ADC/FFT)**](./25_Python_ADC_FFT_Tab.md): Visualización en tiempo real de los 4 canales y sus magnitudes.
*   [**Instrumentación Inercial (Acc/Mag)**](./26_Python_Acc_Mag_Tab.md): Representación de datos de sensores I2C.
*   **Estadísticas e Históricos (FFT Stats)**: Procesamiento de grandes bloques de datos espectrales.
*   [**Correlación Cruzada (X-Corr)**](./27_Python_XCorr_Tab.md): Visualización de retardos (lags) entre micrófono.
*   [**Algoritmo DOA (variante 1)**](./28_Python_DOA_Tab.md): Historial, evolución funcional y variantes de la pestaña DOA.
*   [**Monitor de Estadísticas MCU (DOA2)**](./29_Python_DOA2_Tab.md): Diagnóstico de consistencia interna, lags y ángulos 2D en bruto. ([Versión en Alemán](./32_Python_MCU_Monitor_Tab_DE.md))
*   [**Caracterización de Filtros (Transfer Function)**](./31_Python_Transfer_Function_Tab.md): Automatización de barridos de frecuencia.

<a id="sec-5-3"></a>
### **[5.3 Servicios y Utilidades](#indice-5-3)**

*   **Exportación de Datos**: Generación de reportes SVG, CSV y JSON.
*   **Herramientas de Automatización**: Scripts de calibración y verificación automática.

---

<a id="sec-6"></a>
## **[6. Próximos Pasos (Hoja de Roadmap)](#indice-6)**

1.  **Refactor DOA**: Revisar si podemos integrar la lógica de `Algorithm/Src/sound_detection.c` en el flujo actual.
2.  **Limpieza**: Identificar funciones obsoletas en `read_adc_command.c` y moverlas a un "deprecated" o eliminarlas.
3.  **Visualización**: Sincronizar los campos de los documentos técnicos con los parsers de Python en `PySensor2/tabs/`.
4.  **Documentación de Código**: Empezar a generar los archivos base para cada uno de los puntos listados arriba.

---
*Nota: Este mapa se actualiza dinámicamente según evoluciona el código (Última actualización: 31/01/2026).*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología