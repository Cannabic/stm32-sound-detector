<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [00 - STM32F103 Indicator-System](./00_indicator.md)

Dieses Dokument dient als erste **Single Source of Truth (SSOT)**, um die aktuelle Architektur des STM32F103 Indicator-Systems zu verstehen. Es schlägt eine Brücke zwischen der C-Firmware, der Python-Anwendung `PyIndicator`, der Hardware der Indicator-Platine und der zugehörigen technischen Dokumentation.

Dieses Dokument ist als Einstiegspunkt gedacht und wird schrittweise vervollständigt. Noch nicht existierende Abschnitte oder Dokumente verbleiben als Referenz für die zukünftige Arbeit.

## Inhaltsverzeichnis

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Struktur des Ökosystems](#sec-1)

### <a id="indice-2"></a> [2. Technische Beschreibung](#sec-2)
<a id="indice-2-1"></a> [2.1 Firmware](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Hardware und technische Dokumentation](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 PyIndicator-Anwendung](#sec-2-3)<br>
<a id="indice-2-4"></a> [2.4 Externe Dokumente und Datenblätter](#sec-2-4)<br>
<a id="indice-2-5"></a> [2.5 Aktueller Stand und nächste Schritte](#sec-2-5)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Struktur des Ökosystems](#indice-1)**

Das Projekt gliedert sich derzeit in vier Hauptblöcke:

1.  **Indicator-Firmware**: Eine Familie von STM32F103-Projekten, die sich über Versionen entwickeln (`Indicator01`, `Indicator02`, `Indicator03`, `Indicator04`).
2.  **Python-Anwendung (`PyIndicator`)**: Eine Qt5-Schnittstelle für Tests, LED-Steuerung, serielle Konsole und Magnetometer-Visualisierung.
3.  **Indicator-Hardware**: Dokumentation von PCB, Netzlisten, Schaltplänen, manuellen Modifikationen und Überprüfung des IMU-/Magnetometer-Blocks.
4.  **Technische Dokumentation**: Datenblätter, Reviews und Implementierungsnotizen bezüglich des Boards und des Magnetometer-Moduls.

---

<a id="sec-2"></a>
## **[2. Technische Beschreibung](#indice-2)**

Die folgenden Seiten beschreiben strukturiert die verschiedenen Teile des Projekts und ihre technische Funktionsweise. Diese Liste ist vorläufig und wird erweitert, sobald Firmware-Versionen, GUI und Hardware-Dokumentation konsolidiert sind.

<a id="sec-2-1"></a>
### **[2.1 Firmware](#indice-2-1)**

Aktuelle Versionen der Firmware:

*   **Indicator01**: Funktionale Basisversion mit UART-/RS485-Menü, LED-Steuerung, nicht-blockierendem Blinken von `LED_STATUS` und Schutz vor Überlastung durch zu viele gleichzeitig eingeschaltete LEDs.
*   **Indicator02**: Weiterentwicklung von `Indicator01` con I2C-Initialisierung und Tests zur Erkennung/Scan des Magnetometers.
*   **Indicator03**: Integration des HMC5883L-Treibers in einer Struktur aus Komponente/BSP/Anwendung mit Auslesen der ID und Rohdaten (`XYZ`).
*   **Indicator04**: ASCII-Befehlsschnittstelle ohne numerisches Menü oder spontane UART-Ausgabe, mit Befehlen für LEDs, Magnetometer und Reset.

Geplante bzw. verfügbare Dokumente:

*   [01 - Firmware-Progression Indicator](../../doc/indicator/01_Firmware_Progression.md) (auf Spanisch): Progression der Funktionalitäten zwischen `Indicator01` und `Indicator10`.
*   `02_Protocolo_Comunicacion.md`: Format der seriellen Befehle und Antworten von `Indicator04`.
*   `03_Comando_LED.md`: Befehl `led:ID,ACTION` und LED-Schutz.
*   `04_Comandos_Magnetometro.md`: Befehle `MagInit`, `ReadMagID` und `ReadMag`.
*   `05_Driver_HMC5883L.md`: Struktur des Treibers (Komponente/BSP/Anwendung).
*   [06 - IMU-/Magnetometer-Kapazitäten Indicator](../../doc/indicator/06_IMU_Magnetometro_Capacidades.md) (auf Spanisch): Aktueller Stand, Vergleich mit STM32G473-SENSOR und Roadmap HMC5883L.

<a id="sec-2-2"></a>
### **[2.2 Hardware und technische Dokumentation](#indice-2-2)**

Verfügbare Dokumente und Reviews:

*   [Hardware-Review - Netlists](../../Indicator_hw/bin_pcb/21_Netlist/netlist_review.md) (auf Spanisch): Schrittweises Review von Netzlisten, Pin-Mapping, IMU-Block und Hardware-Beobachtungen.
*   [Transkribiertes HMC5883L-Datenblatt](../../Indicator_hw/pdfs/HMC5883L.md): Teilweise und strukturierte Transkription des HMC5883L-Magnetometer-Datenblatts.
*   [Transkribiertes QMC5883P-Datenblatt](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.md): Strukturierte Transkription des QMC5883P-Datenblatts, das in einer diskreten Variante des Indicator-Boards verwendet wird.

Bereits identifizierte relevante Punkte:

*   `PB6` wird als `I2C.SCL` verwendet.
*   `PB7` wird als `I2C.SDA` verwendet.
*   `PB5` ist `MAG_INT` / `DRDY` zugeordnet, aber die Firmware liest das Magnetometer derzeit im Polling-Verfahren aus.
*   Es gibt zwei reale Varianten des Indicator-Boards im Testbetrieb:
    *   Ein Board mit einem externen Modul vom Typ GY-273/HMC5883L o.ä.
    *   Ein Board mit einem diskreten Chip `QMC5883P`, der als `U13` bestückt ist.
*   Einige als HMC5883L verkaufte GY-273-Module enthalten in Wirklichkeit einen anderen Chip; die zuverlässige Identifizierung erfolgt über einen I2C-Scan.
*   Für das Board mit `QMC5883P` ist die erwartete I2C-Adresse `0x2C` und das Register `CHIPID` (`0x00`) muss `0x80` zurückgeben.

Geplante bzw. verfügbare Dokumente:

*   [10 - Tests und Probleme](./10_Tests_und_Probleme.md): Dokumentation der Tests mit integrierter Batterie, Gehäuse-Montageproblemen (USB-Bus-Routing) und physischen Modifikationen.
*   `11_IMU_Magnetometro_Hardware.md`: Physische Anbindung des Magnetometer-Moduls und Unterschiede zum ursprünglichen Design.
*   `12_Mapeo_Pines.md`: Konsolidiertes Pin-Mapping (MCU/Firmware/Hardware).

#### **Bilder der physischen Platinen:**

<p align="center">
  <img src="../../fotos/Indicator_board.jpg" alt="Physisches Indicator-Board" width="48%">
  <img src="../../fotos/Sensor_and_Indicator_board.jpg" alt="Physische Sensor- und Indicator-Boards" width="48%">
</p>
<p class="figure-caption" align="center">Links: Montierte Indicator-Platine in ihrem Gehäuse. Rechts: Sensor- und Indicator-Testplatinen zusammen.</p>

<a id="sec-2-3"></a>
### **[2.3 PyIndicator-Anwendung](#indice-2-3)**

`PyIndicator` ist die Qt5/Python-Anwendung zur Interaktion mit `Indicator04` vom PC aus.

Aktueller Stand:

*   Hauptfenster von `PySensor2` adaptiert.
*   Reiter für serielle Konsole.
*   Reiter für LED-Tests, kompatibel mit dem `led`-Befehl.
*   Reiter Acc/Mag von `PySensor2` übernommen, vollständige Anpassung an das Indicator-Board steht noch aus.

Aktuelle Beobachtungen:

*   Der LED-Reiter verwendet bereits die IDs `1..14` und filtert Antworten des Typs `[LED,...]`.
*   Die Firmware begrenzt die Anzahl der gleichzeitig eingeschalteten LEDs zwischen `LED1..LED12` aus Sicherheitsgründen.
*   Der Magnetometer-Reiter soll eine ähnliche Struktur wie bei `PySensor2` beibehalten, jedoch angepasst an die Tatsache, dass der Indicator nur ein Magnetometer und keinen Beschleunigungssensor besitzt.
*   Die Kursberechnung (Heading) wird später benötigt, auch wenn sie nicht sofort implementiert wird.

Geplante Dokumente:

*   `20_PyIndicator_Architecture.md`: Allgemeine Struktur der Anwendung.
*   `21_PyIndicator_Serial_Manager.md`: Verwaltung der seriellen Schnittstelle und Qt-Signale.
*   `22_PyIndicator_LED_Tab.md`: Reiter für LED-Steuerung/Tests.
*   `23_PyIndicator_Magnetometer_Tab.md`: Reiter für Magnetometer und Kursberechnung.

<a id="sec-2-4"></a>
### **[2.4 Externe Dokumente und Datenblätter](#indice-2-4)**

Lokales technisches Material:

*   [HMC5883L.pdf](../../Indicator_hw/pdfs/HMC5883L.pdf): Originaldatenblatt als Referenz.
*   [HMC5883L.md](../../Indicator_hw/pdfs/HMC5883L.md): Markdown-Transkription gemäß Projekt-Methodik.
*   [qmc5883P.pdf](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.pdf): Originaldatenblatt für die diskrete Variante QMC5883P.
*   [qmc5883P.md](../../Indicator_hw/pdfs/qmc5883P/qmc5883P.md): Markdown-Transkription gemäß Projekt-Methodik.

Externe Kontext-Referenzen:

*   Kommerzielles Modul vom Typ GY-273/HMC5883L o.ä. In einigen Fällen können diese Module einen anderen Chip enthalten, auch wenn sie unter dem Namen HMC5883L vertrieben werden.

<a id="sec-2-5"></a>
### **[2.5 Aktueller Stand und nächste Schritte](#indice-2-5)**

Aktueller Stand im Überblick:

*   `Indicator01`, `Indicator02`, `Indicator03` und `Indicator04` lassen sich mit CMake kompilieren.
*   `Indicator01`, `Indicator02` und `Indicator03` behalten die UART-Menüschnittstelle bei.
*   `Indicator04` verwendet die Befehlsschnittstelle und ist das Ziel-Firmware-Release für die GUI `PyIndicator`.
*   Die sichere Ebene (`IND_LED_On`, `IND_LED_Off` und `IND_LED_Toggle`) schützt das Board, indem sie die Anzahl der gleichzeitig aktiven LEDs (`LED1..LED12`) begrenzt.
*   Der HMC5883L-Treiber ist in der Firmware integriert und funktioniert, wenn das Modul auf der I2C-Adresse `0x1E` antwortet.
*   Das Board mit diskretem `QMC5883P` befindet sich in der Bring-up-Phase: Vor dem Erstellen des Treibers wird die minimale I2C-Erkennung über `Indicator02` getestet.
*   Die Seite [06 - IMU-/Magnetometer-Kapazitäten Indicator](../../doc/indicator/06_IMU_Magnetometro_Capacidades.md) fasst die aktuellen Möglichkeiten und die nützlichsten ausstehenden HMC5883L-Funktionen zusammen.

Nächste Arbeitsschritte:

*   Anpassung des Magnetometer-Reiters in `PyIndicator`.
*   Überprüfung in der Firmware, dass der `QMC5883P` auf `0x2C` antwortet und `CHIPID=0x80` zurückgibt.
*   Vorbereitung für zukünftige Kursberechnung (Heading).
*   Dokumentation des Befehlsprotokolls von `Indicator04`.
*   Konsolidierung der Dokumentation der realen Hardware im Vergleich zum ursprünglichen Design der IMU-Platine.
*   Entscheidung über die Beibehaltung einer separaten Unterstützung für HMC5883L/QMC5883P oder das Hinzufügen einer gemeinsamen Multi-Chip-Erkennung.

---

**DOKUMENT-METADATEN**
*   **Letzte Aktualisierung:** 30.06.2026
*   **Status:** Indexdokument für deutsche Übersetzung aktualisiert mit Varianten HMC5883L/GY-273, QMC5883P und Hardwaretests.
*   **Bereich:** STM32F103 Indicator, Firmware, PyIndicator, Hardware und technische Dokumentation
