<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [00 - Akustisches Ortungssystem über TDOA](./00_sound_detector.md)

Dieses Dokument dient als erste **Single Source of Truth (SSOT)**, um die aktuelle Architektur des Systems zu verstehen. Es schlägt eine Brücke zwischen der Firmware (C), der Benutzeroberfläche (Python) und den technischen Anforderungen.

## Inhaltsverzeichnis

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Struktur des Ökosystems](#sec-1)

### <a id="indice-2"></a> [2. Technische Beschreibung](#sec-2)
<a id="indice-2-1"></a> [2.1 Firmware](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Hardware und Analogstufe](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 PySensor2-Anwendung](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 PySensor3-Anwendung](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 PySensor4-Anwendung](#sec-2-5)<br>
<a id="indice-2-6"></a> [2.6 Externe technische Dokumentation](#sec-2-6)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Struktur des Ökosystems](#indice-1)**

Das Projekt gliedert sich in vier Hauptbereiche:

1.  **Firmware (Sensor13)**: STM32G473-Mikrocontroller. Verarbeitet Signale, führt DSP-Algorithmen aus und reagiert auf Befehle über USB-CDC.
2.  **Dashboard (PySensor2)**: Python-Qt5-Anwendung zur Visualisierung von Daten, zur Sensorsteuerung und für fortgeschrittene statistische Analysen.
3.  **Stimulus / Dual-Board Dashboard (PySensor3)**: Python-Qt5-Anwendung zur gleichzeitigen Steuerung von zwei STM32-Boards für die koordinierte DAC-Signalgenerierung, experimentelle Validierung und Vorbereitung von TDOA/DOA-Tests.
4.  **Technische Dokumentation (doc)**: Entwicklungsverlauf, Spezifikationen und Handbücher.

---

<a id="sec-2"></a>
## **[2. Technische Beschreibung](#indice-2)**

Die folgenden Dokumente beschreiben strukturiert die verschiedenen Teile des Projekts und ihre technische Funktionsweise:

<a id="sec-2-1"></a>
### **[2.1 Firmware](#indice-2-1)**

*   [01 - Kommunikationsprotokoll](../../doc/sensor/01_Protocolo_Comunicacion.md) (auf Spanisch): Regeln für den ASCII- und USB-CDC-Austausch.
*   [02 - LED-Befehl](../../doc/sensor/02_Comando_LED.md) (auf Spanisch): Steuerung der visuellen Anzeigen.
*   [03 - Signalgenerierung](../../doc/sensor/03_Comandos_Generacion_Señal.md) (auf Spanisch): DAC-Funktionen (SetSignal, AddSignal, Offset).
*   [04 - Abtastrate](../../doc/sensor/04_Comando_Frecuencia_Muestreo.md) (auf Spanisch): Konfiguration von Timings und Timern.
*   [05 - ADC-Erfassung](../../doc/sensor/05_Comandos_Adquisicion_ADC.md) (auf Spanisch): Erfassung von Raw-Audio der 4 Mikrofone.
*   [06 - FFT-Verarbeitung](../../doc/sensor/06_Comandos_Procesamiento_FFT.md) (auf Spanisch): Fourier-Transformation und Spektren.
*   [07 - Navigation/Inertialsensoren](../../doc/sensor/07_Comandos_Navegacion_Inerciales.md) (auf Spanisch): Auslesen von Beschleunigungssensor und Magnetometer.
*   [08 - Kreuzkorrelation](../../doc/sensor/08_Comandos_Correlacion_Cruzada.md) (auf Spanisch): Berechnung von TDOA-Verzögerungen (Lags).
*   [09 - Terminalmodus](../../doc/sensor/09_Modo_Terminal_Consola.md) (auf Spanisch): Interaktives Konsolenmenü.
*   [10 - Frequenzgang](../../doc/sensor/10_Analisis_Respuesta_Frecuencial.md) (auf Spanisch): DAC-Sweep + RMS-Messung (Filter).
*   [11 - Review DOA-Filter](../../doc/sensor/11_Revision_Filtro_Analogico_DOA.md) (auf Spanisch): Analyse und Anpassung von Bandbreite und Verstärkung für TDOA.
*   [12 - Interner Command Manager](../../doc/sensor/12_Command_Manager_Internal.md) (auf Spanisch): Befehlsverteilung, Parsing und interne Architektur des Steuerkerns.
*   [13 - ADC-Erfassungsarchitektur](../../doc/sensor/13_Arquitectura_Adquisicion_ADC.md) (auf Spanisch): DMA, Puffer, Synchronisation und Echtzeit-Erfassung.
*   [14 - Interne DSP-Algorithmen](../../doc/sensor/14_Algoritmos_DSP_Internos.md) (auf Spanisch): Implementierung von FFT, RMS und digitaler Verarbeitung in der Firmware.
*   [15 - Schallortung DOA/TDOA](../../doc/sensor/15_Localizacion_Sonora_DOA_TDOA.md) (auf Spanisch): Grundlagen und Logik der Winkelschätzung basierend auf Verzögerungen.
*   [32 - RS485-Treiber](../../doc/sensor/32_rs485_driver.md) (auf Spanisch): Architektur und Low-Level-Steuerung des RS485-Transceivers.
*   [33 - RS485-Treiber-Unterschiede](../../doc/sensor/33_rs485_driver_diffs.md) (auf Spanisch): Detaillierter Vergleich der Treiber von Indicator- und Sensor-Boards.
*   [34 - RS485-Anwendung](../../doc/sensor/34_rs485_app.md) (auf Spanisch): Zyklische Aufgabe und Logik zur Verarbeitung von RS485-Frames.
*   [35 - Vollständige Befehlsliste](../../doc/sensor/35_Lista_de_comandos.md) (auf Spanisch): Einheitliche Referenz der Syntax, Sende- und Empfangsrahmen sowie Firmware-Antworten.
*   [36 - Firmware-Progression und Portierungsplan](../../doc/sensor/36_Progression_Firmware_Sensor.md) (auf Spanisch): Portierungsplan der AcousticSL-Bibliothek auf das Sensor-Board und detaillierte Versionsübersicht (Sensor01 bis Sensor54).
*   [99 - Temporäre Vergleichstabelle der Befehle](../../doc/sensor/99_temp_tabla_comparativa_comandos.md) (auf Spanisch): Temporäre Zusammenstellung der USB- und RS485-Befehlstabellen.

<a id="sec-2-2"></a>
### **[2.2 Hardware und Analogstufe](#indice-2-2)**

*   [16 - Simulation des Analogfilters](../../doc/sensor/16_Simulacion_Filtro_Analogico.md) (auf Spanisch): Frequenzgang-Analyse, Pole/Nullstellen und Bauteiloptimierung (LTspice).
*   [17 - Hardware-Review (Netzlisten)](../../doc/sensor/17_Revision_Hardware_Netlists.md) (auf Spanisch): Fortschreitendes Review von Schaltplänen, Netzlisten, BOM und funktioneller Struktur des PCBs.

<a id="sec-2-3"></a>
### **[2.3 PySensor2-Anwendung](#indice-2-3)**

*   [20 - Architektur der Python-App](../../doc/sensor/20_Python_App_Architecture.md) (auf Spanisch): Allgemeine Struktur des Dashboards und Organisation der Module.
*   [21 - Python Serial Manager](../../doc/sensor/21_Python_Serial_Manager.md) (auf Spanisch): Kommunikations-Engine, Threads und Host-Device-Protokoll.
*   [22 - Konsolen-Reiter](../../doc/sensor/22_Python_Console_Tab.md) (auf Spanisch): Serielles Terminal, Verbindung und manuelle Steuerung aus der GUI.
*   [23 - LED-Reiter](../../doc/sensor/23_Python_LED_Control_Tab.md) (auf Spanisch): Automatisierung von visuellen Tests und LED-Steuerung.
*   [24 - Signalgenerator-Reiter](../../doc/sensor/24_Python_Signal_Generator_Tab.md) (auf Spanisch): Tongenerierung und Konfiguration von DAC-Signalen aus Python.
*   [25 - ADC/FFT-Reiter](../../doc/sensor/25_Python_ADC_FFT_Tab.md) (auf Spanisch): Zeitliche und spektrale Visualisierung der 4 Kanäle.
*   [26 - Acc/Mag-Reiter](../../doc/sensor/26_Python_Acc_Mag_Tab.md) (auf Spanisch): Überwachung von Beschleunigungssensor und Magnetometer.
*   [27 - X-Corr-Reiter](../../doc/sensor/27_Python_XCorr_Tab.md) (auf Spanisch): Visualisierung von Korrelationen und Verzögerungen zwischen Mikrofonen.
*   [28 - DOA-Algorithmus (Variante 1)](../../doc/sensor/28_Python_DOA_Tab.md) (auf Spanisch): Funktionale und historische Entwicklung des DOA-Reiters und seiner Varianten.
*   [29 - DOA-Algorithmus (Variante 2)](../../doc/sensor/29_Python_DOA2_Tab.md) (auf Spanisch): Statistische Diagnose der Korrelationsberechnung im Mikrocontroller.
*   [30 - DOA-Algorithmus (DOA v9)](../../doc/sensor/30_Python_DOA-DOA9_Tab.md) (auf Spanisch): Schätzung und Darstellung der Richtung (DOA).
*   [31 - Transferfunktions-Reiter](../../doc/sensor/31_Python_Transfer_Function_Tab.md) (auf Spanisch): Python-Tool zur automatischen Filtercharakterisierung.
*   [32 - MCU-Monitor (DE)](../../doc/sensor/32_Python_MCU_Monitor_Tab_DE.md): Deutsche Version des statistischen Monitors für den DOA2-Test.

<a id="sec-2-4"></a>
### **[2.4 PySensor3-Anwendung](#indice-2-4)**

*   [40 - Dual-Konsolen-Reiter](../../doc/sensor/40_Python_Dual_Console_Tab.md) (auf Spanisch): Verwaltung von zwei unabhängigen seriellen Verbindungen.
*   [41 - Dual-Signalgenerator-Reiter](../../doc/sensor/41_Python_Dual_Signal_Generator_Tab.md) (auf Spanisch): Duale DAC-Signalgenerierung und unabhängige Board-Steuerung.
*   [42 - 4-Kanal-Signalgenerator-Reiter](../../doc/sensor/42_Python_Quad_Signal_Generator_Tab.md) (auf Spanisch): Koordinierung von 4 DAC-Kanälen über zwei Boards.
*   [43 - Signalgenerator-Profil-Reiter](../../doc/sensor/43_Python_Profile_Signal_Generator_Tab.md) (auf Spanisch): Laden von Profilen und geführte Ausführung von Signalszenarien.

<a id="sec-2-5"></a>
### **[2.5 PySensor4-Anwendung](#indice-2-5)**

*   [50 - Architektur von PySensor4](../../PySensor4/doc/50_PySensor4_Architecture.md) (auf Spanisch): CLI-Architektur, Umfang und Roadmap.
*   [51 - LED-Befehl](../../PySensor4/doc/51_PySensor4_LED_Command.md) (auf Spanisch): Dokumentation des `led`-Befehls.
*   [52 - Raw-Befehl](../../PySensor4/doc/52_PySensor4_Raw_Command.md) (auf Spanisch): Dokumentation des `raw`-Befehls.
*   [53 - FFT-Befehl](../../PySensor4/doc/53_PySensor4_FFT_Command.md) (auf Spanisch): Dokumentation des `fft`-Befehls.
*   [54 - XCORR-Befehl](../../PySensor4/doc/54_PySensor4_XCORR_Command.md) (auf Spanisch): Dokumentation des `xcorr`-Befehls.
*   [55 - ADC-Befehl](../../PySensor4/doc/55_PySensor4_ADC_Command.md) (auf Spanisch): Dokumentation des `adc`-Befehls.
*   [56 - DOA-Befehl](../../PySensor4/doc/56_PySensor4_DOA_Command.md) (auf Spanisch): Dokumentation des `doa`-Befehls.
*   [60 - LED-Test](../../PySensor4/doc/60_PySensor4_LED_Test.md) (auf Spanisch): Testdokumentation für den `led`-Befehl.
*   [61 - FFT-Test](../../PySensor4/doc/61_PySensor4_FFT_Test.md) (auf Spanisch): Testdokumentation für den `fft`-Befehls.
*   [62 - XCORR-Test](../../PySensor4/doc/62_PySensor4_XCORR_Test.md) (auf Spanisch): Testdokumentation für den `xcorr`-Befehl.
*   [63 - ADC-Test](../../PySensor4/doc/63_PySensor4_ADC_Test.md) (auf Spanisch): Testdokumentation für den `adc`-Befehl.
*   [64 - Signalgenerierungstest](../../PySensor4/doc/64_PySensor4_Signal_Test.md) (auf Spanisch): Testdokumentation der DAC-Ausgabe.
*   [65 - Verifikationstest Phase 1](../../PySensor4/doc/65_PySensor4_Phase1_Verify.md) (auf Spanisch): Umfassender Verifikationstest für Phase 1.
*   [66 - XCORR-Validierung vor TDOA](../../PySensor4/doc/66_PySensor4_XCORR_PreTDOA_Validation.md) (auf Spanisch): Validierungsblatt vor TDOA.
*   [67 - DOA-Test v1](../../PySensor4/doc/67_PySensor4_DOA_Test.md) (auf Spanisch): Testdokumentation der ersten Version des TDOA-Algorithmus.
*   [68 - Inkrementeller TDOA-Testplan](../../PySensor4/doc/68_PySensor4_TDOA_Incremental_Test_Plan.md) (auf Spanisch): Testplan zur Validierung und Weiterentwicklung des Algorithmus.

<a id="sec-2-6"></a>
### **[2.6 Externe technische Dokumentation](#indice-2-6)**

*   [80 - Zusammenfassung TDOA-Artikel](../../doc/sensor/80_Resumen_Articulo_TDOA.md) (auf Spanisch): Synthese des ursprünglichen Forschungsartikels über TDOA in verhallten Umgebungen (T. Dvorkind & S. Gannot).

---

**DOKUMENT-METADATEN**
*   **Letzte Aktualisierung:** 30.06.2026
*   **Status:** Indexdokument für deutsche Übersetzung des Sensor-Systems aktualisiert.
*   **Bereich:** STM32G473-SENSOR, Firmware, PySensor, Hardware und technische Dokumentation
