<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [00 - Sistema de Detección Acústica por TDOA](./00_sound_detector.md)

Este documento actúa como la **Única Fuente de Verdad (SSOT)** para entender la arquitectura actual del sistema. Sirve de puente entre el firmware (C), la interfaz de usuario (Python) y los requisitos técnicos.

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Estructura del Ecosistema](#sec-1)

### <a id="indice-2"></a> [2. Descripción Técnica](#sec-2)
<a id="indice-2-1"></a> [2.1 Firmware](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Hardware y Etapa Analógica](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Aplicación PySensor2](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Aplicación PySensor3](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Aplicación PySensor4](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Memoria Técnica Externa](#sec-2-6)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Estructura del Ecosistema](#indice-1)**

El proyecto se divide en cuatro grandes bloques:

1.  **Firmware (Sensor13)**: Microcontrolador STM32G473. Procesa señales, ejecuta algoritmos DSP y responde a comandos por USB-CDC.
2.  **Dashboard (PySensor2)**: Aplicación Qt5 en Python para visualizar datos, controlar el sensor y realizar análisis estadísticos avanzados.
3.  **Stimulus / Dual-Board Dashboard (PySensor3)**: Aplicación Qt5 en Python orientada al control simultáneo de dos placas STM32 para generación coordinada de señales DAC, validación experimental y preparación de ensayos TDOA/DOA.
4.  **Memoria Técnica (doc)**: Historial de desarrollo, especificaciones y manuales.

---

<a id="sec-2"></a>
## **[2. Descripción Técnica](#indice-2)**

Las hojas siguientes describen, de forma estructurada, las distintas partes del proyecto y su funcionamiento técnico:

<a id="sec-2-1"></a>
### **[2.1 Firmware](#indice-2-1)**

*   [01 - Protocolo de Comunicación](./01_Protocolo_Comunicacion.md): Reglas de intercambio ASCII y USB-CDC.
*   [02 - Comando LED](./02_Comando_LED.md): Control de indicadores visuales.
*   [03 - Generación de Señal](./03_Comandos_Generacion_Señal.md): Funciones DAC (SetSignal, AddSignal, Offset).
*   [04 - Frecuencia de Muestreo](./04_Comando_Frecuencia_Muestreo.md): Configuración de tiempos y Timers.
*   [05 - Adquisición ADC](./05_Comandos_Adquisicion_ADC.md): Captura de audio raw de los 4 micrófonos.
*   [06 - Procesamiento FFT](./06_Comandos_Procesamiento_FFT.md): Transformada de Fourier y espectros.
*   [07 - Navegación/Inerciales](./07_Comandos_Navegacion_Inerciales.md): Lecturas de Acelerómetro y Magnetómetro.
*   [08 - Correlación Cruzada](./08_Comandos_Correlacion_Cruzada.md): Cálculo de retardos TDOA (lags).
*   [09 - Modo Terminal](./09_Modo_Terminal_Consola.md): Menú interactivo tipo consola.
*   [10 - Respuesta Frecuencial](./10_Analisis_Respuesta_Frecuencial.md): Barrido DAC + Medición RMS (filtros).
*   [11 - Revisión Filtro DOA](./11_Revision_Filtro_Analogico_DOA.md): Análisis y ajuste del ancho de banda y ganancia para TDOA.
*   [12 - Command Manager Interno](./12_Command_Manager_Internal.md): Despacho de comandos, parseo y arquitectura interna del núcleo de control.
*   [13 - Arquitectura de Adquisición ADC](./13_Arquitectura_Adquisicion_ADC.md): DMA, buffers, sincronización y flujo de captura en tiempo real.
*   [14 - Algoritmos DSP Internos](./14_Algoritmos_DSP_Internos.md): Implementamiento de FFT, RMS y procesamiento digital en firmware.
*   [15 - Localización Sonora DOA/TDOA](./15_Localizacion_Sonora_DOA_TDOA.md) (alemán: [15_Schallortung_DOA_TDOA.md](../../doc_de/sensor/15_Schallortung_DOA_TDOA.md)): Fundamentos y lógica de estimación angular basada en retardos.
*   [32 - Driver RS485](./32_rs485_driver.md): Arquitectura y control de bajo nivel del transceptor RS485.
*   [33 - Diferencias de Drivers RS485](./33_rs485_driver_diffs.md): Comparativa detallada entre los drivers de la tarjeta indicador y sensor.
*   [34 - Aplicación RS485](./34_rs485_app.md): Tarea cíclica y lógica de procesamiento de tramas RS485 en la tarjeta sensor.
*   [35 - Lista Completa de Comandos](./35_Lista_de_comandos.md): Referencia unificada de sintaxis, tramas TX/RX y respuestas del firmware.
*   [36 - Progresión de Firmware y Plan de Portabilidad](./36_Progression_Firmware_Sensor.md): Plan de portabilidad de la librería AcousticSL a la tarjeta Sensor y correspondencia detallada de versiones (Sensor01 a Sensor54).
*   [99 - Tabla Comparativa Temporal de Comandos](./99_temp_tabla_comparativa_comandos.md): Compilación temporal de las tablas resumen de comandos USB y RS485 (Master y Responder).

<a id="sec-2-2"></a>
### **[2.2 Hardware y Etapa Analógica](#indice-2-2)**

*   [16 - Simulación Filtro Analógico](./16_Simulacion_Filtro_Analogico.md): Análisis de respuesta en frecuencia, polos/ceros y optimización de componentes (LTspice).
*   [17 - Revisión de Hardware (Netlists)](./17_Revision_Hardware_Netlists.md): Revisión progresiva de esquemas, netlists, BOM y estructura funcional del PCB.

<a id="sec-2-3"></a>
### **[2.3 Aplicación PySensor2](#indice-2-3)**

*   [20 - Arquitectura de la App Python](./20_Python_App_Architecture.md): Estructura global del dashboard y organización de módulos.
*   [21 - Serial Manager Python](./21_Python_Serial_Manager.md): Motor de comunicaciones, hilos y protocolo host-device.
*   [22 - Pestaña Consola](./22_Python_Console_Tab.md): Terminal serie, conexión y control manual desde la GUI.
*   [23 - Pestaña LEDs](./23_Python_LED_Control_Tab.md): Automatización de pruebas visuales y control de LEDs.
*   [24 - Pestaña Signal Generator](./24_Python_Signal_Generator_Tab.md): Generación de tonos y configuración de señales DAC desde Python.
*   [25 - Pestaña ADC/FFT](./25_Python_ADC_FFT_Tab.md): Visualización temporal y espectral de los 4 canales.
*   [26 - Pestaña Acc/Mag](./26_Python_Acc_Mag_Tab.md): Monitorización de acelerómetro y magnetómetro en la interfaz.
*   [27 - Pestaña X-Corr](./27_Python_XCorr_Tab.md): Visualización de correlaciones y retardos entre micrófonos.
*   [28 - Algoritmo DOA (variante 1)](./28_Python_DOA_Tab.md): Evolución funcional e histórica de la pestaña DOA y sus variantes.
*   [29 - Algoritmo DOA (variante 2)](./29_Python_DOA2_Tab.md): Diagnóstico estadístico del cálculo de correlación en el microcontrolador.
*   [30 - Algoritmo DOA (DOA v9)](./30_Python_DOA-DOA9_Tab.md): Estimación y representación de dirección de llegada.
*   [31 - Pestaña Transfer Function](./31_Python_Transfer_Function_Tab.md): Herramienta Python para caracterización automática de filtros.
*   [32 - MCU Monitor (DE)](./32_Python_MCU_Monitor_Tab_DE.md): Versión en alemán del monitor estadístico DOA2.

<a id="sec-2-4"></a>
### **[2.4 Aplicación PySensor3](#indice-2-4)**

*   [40 - Pestaña Consola Dual](./40_Python_Dual_Console_Tab.md): Gestión de dos conexiones serie independientes para monitorización y envío manual de comandos a dos placas STM32.
*   [41 - Pestaña Signal Generator Dual](./41_Python_Dual_Signal_Generator_Tab.md): Generación dual de señales DAC y control independiente por placa dentro de PySensor3.
*   [42 - Pestaña 4-Channel Signal Generator](./42_Python_Quad_Signal_Generator_Tab.md): Coordinación de cuatro canales DAC usando dos placas y comandos `Set2Signals`.
*   [43 - Pestaña Signal Generator From Profile](./43_Python_Profile_Signal_Generator_Tab.md): Carga de perfiles, interpretación de secuencias y ejecución guiada de escenarios de señal.

<a id="sec-2-5"></a>
### **[2.5 Aplicación PySensor4](#indice-2-5)**

*   [50 - Arquitectura de PySensor4](../../PySensor4/doc/50_PySensor4_Architecture.md): Arquitectura CLI, alcance y roadmap.
*   [51 - Comando LED](../../PySensor4/doc/51_PySensor4_LED_Command.md): Documentación del comando `led`.
*   [52 - Comando raw](../../PySensor4/doc/52_PySensor4_Raw_Command.md): Documentación del comando `raw`.
*   [53 - Comando fft](../../PySensor4/doc/53_PySensor4_FFT_Command.md): Documentación del comando `fft`.
*   [54 - Comando xcorr](../../PySensor4/doc/54_PySensor4_XCORR_Command.md): Documentación del comando `xcorr`.
*   [55 - Comando adc](../../PySensor4/doc/55_PySensor4_ADC_Command.md): Documentación del comando `adc`.
*   [56 - Comando doa](../../PySensor4/doc/56_PySensor4_DOA_Command.md): Documentación del comando `doa` (TDOA v1).
*   [60 - Test LED](../../PySensor4/doc/60_PySensor4_LED_Test.md): Documentación del test del comando `led`.
*   [61 - Test FFT](../../PySensor4/doc/61_PySensor4_FFT_Test.md): Documentación del test del comando `fft`.
*   [62 - Test XCORR](../../PySensor4/doc/62_PySensor4_XCORR_Test.md): Documentación del test del comando `xcorr`.
*   [63 - Test ADC](../../PySensor4/doc/63_PySensor4_ADC_Test.md): Documentación del test del comando `adc`.
*   [64 - Test de generacion de senal](../../PySensor4/doc/64_PySensor4_Signal_Test.md): Documentación del test de generación de señal.
*   [65 - Test verificacion Fase 1](../../PySensor4/doc/65_PySensor4_Phase1_Verify.md): Documentación del test integral de Fase 1.
*   [66 - Validacion XCORR pre-TDOA](../../PySensor4/doc/66_PySensor4_XCORR_PreTDOA_Validation.md): Hoja de validación de correlación y estabilidad previa a TDOA.
*   [67 - Test DOA v1](../../PySensor4/doc/67_PySensor4_DOA_Test.md): Documentación del test básico de la primera versión del algoritmo TDOA.
*   [68 - Plan de test incremental TDOA](../../PySensor4/doc/68_PySensor4_TDOA_Incremental_Test_Plan.md): Guion incremental y ampliable para evolución y validación del algoritmo TDOA.

<a id="sec-2-6"></a>
### **[2.6 Memoria Técnica Externa](#indice-2-6)**

*   [80 - Resumen Artículo TDOA](./80_Resumen_Articulo_TDOA.md): Síntesis del artículo de investigación original sobre TDOA en entornos reverberantes (T. Dvorkind & S. Gannot) y su impacto en nuestro diseño.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 06/05/2026
*   **Estado:** Formateado según metodología
