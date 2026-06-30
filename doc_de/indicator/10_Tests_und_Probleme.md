<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [10 - Tests und Probleme auf dem Indicator-Board](./00_indicator.md)

Dieses Dokument dokumentiert die Historie der Funktionstests, die bei der Montage festgestellten physischen/elektrischen Designprobleme und die auf dem STM32F103 Indicator-Board angewendeten temporären oder dauerhaften Lösungen.

---

## Inhaltsverzeichnis

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Testkontext](#sec-1)

### <a id="indice-2"></a> [2. Physische und mechanische Probleme](#sec-2)
<a id="indice-2-1"></a> [2.1 USB-Bus-Routing-Konflikt im Gehäuse](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Fehlende Abschaltsteuerung der Batterie](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Überhitzung von U14 (TP4056X) und Systemabschaltung](#sec-2-3)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Testkontext](#indice-1)**

Diese Tests werden auf einem **STM32F103 Indicator-Board** durchgeführt, das vollständig in seinem Gehäuse montiert ist und alle seine Komponenten enthält – einschließlich der integrierten Lithium-Batterie, die zum ersten Mal getestet wird.

Ziel es ist, den autonomen Betrieb des Systems in seinem endgültigen Gehäuse zu validieren und die physische sowie elektrische Robustheit des Gesamtsystems zu untersuchen.

---

<a id="sec-2"></a>
## **[2. Physische und mechanische Probleme](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 USB-Bus-Routing-Konflikt im Gehäuse](#sec-2-1)**

*   **Problembeschreibung:**
    Bei der Endmontage im Gehäuse wurde festgestellt, dass mit dem aktuellen physischen Design der Platine und des Gehäuses ein korrekter und sauberer Anschluss des USB-Kabels nicht möglich ist.
    
    Der physische Eingang für das USB-Kabel befindet sich an der **Unterseite** des Gehäuses, während sich die Anschlüsse und Leiterbahnen zum Löten des USB-Busses auf der Platine an der **Oberseite** befinden. Da alle Komponenten installiert sind und der Innenraum (insbesondere durch das Vorhandensein der Batterie) sehr eng ist, gibt es keinen freien Kanal oder physischen Raum, um die Anschlussdrähte sicher von unten nach oben zu führen.

*   **Lösung / Durchgeführte physische Modifikation:**
    Um dieses Platzproblem vorübergehend zu lösen und die Tests des vollständigen Prototyps mit Batterie fortzusetzen, wurde folgende manuelle Änderung vorgenommen:
    1. Es wurde ein Bereich auf der Platine identifiziert, der völlig frei von Bauteilen, Leiterbahnen und internen/externen Kupferschichten ist.
    2. In diesem freien Bereich wurde eine Bohrung mit einer Bohrmaschine vorgenommen.
    3. Die Leiter des USB-Kabels, die vom unteren Eingang kommen, wurden durch diese Bohrung geführt, um sie direkt zur Oberseite der Platine zu leiten, wo sie schließlich an die Anschlüsse des USB-Busses gelötet wurden.

*   **Auswirkungen auf zukünftige Hardware-Revisionen:**
    *   Das Gehäuse so umgestalten, dass der USB-Kabeleingang mit den Lötpads auf der Platine fluchtet, oder die Lötpads bzw. den USB-Anschluss an der Unterseite der Platine platzieren, um den Verbindungsweg zu verkürzen und zu vereinfachen.
    *   Falls das aktuelle Design beibehalten wird, sollte eine entsprechende Durchgangsöffnung (nicht metallisierter *Cutout* oder *Thru-hole*) im PCB-Fertigungsdesign mit angemessener Isolierung in allen Lagen vorgesehen werden.

---

<a id="sec-2-2"></a>
### **[2.2 Fehlende Abschaltsteuerung der Batterie](#sec-2-2)**

*   **Problembeschreibung:**
    Nach dem Einsetzen der Batterie und der Fertigstellung der Montage der Platine im Gehäuse wurde festgestellt, dass die Schaltung ununterbrochen eingeschaltet bleibt und es keine Möglichkeit gibt, sie per Software oder Hardware auszuschalten, ohne dass sich die Batterie vollständig entlädt. Das ursprüngliche Design enthält weder einen physischen Schalter noch eine Steuerleitung, um den Stromfluss von der Batterie zur Schaltung zu unterbrechen, wenn diese sich im Gehäuse befindet.
    
    *Hinweis:* Die Stromversorgung über den USB-Bus stellt dieses Problem nicht dar, da sie durch einfaches Abziehen des entsprechenden Kabels physisch getrennt werden kann.

*   **Lösung / Durchgeführte physische Modifikation:**
    Um das Gerät manuell ausschalten zu können, ohne den Ladevorgang oder den Betrieb zu beeinträchtigen, wurde eine improvisierte Modifikation an der Schaltung vorgenommen, bei der ein am physischen Gehäuse vorhandener mechanischer Schalter genutzt wurde:
    1. Die Leiterbahn an einer Schlüsselstelle des Pfads des Batterieversorgungssignals (`V_batt`) wurde durchtrennt.
    2. Es wurde eine zweite Bohrung in einem Bereich der Platine vorgenommen, der frei von Leiterbahnen und Komponenten ist.
    3. Es wurden Verbindungsdrähte an die Enden der durchtrennten Leiterbahn gelötet und diese Drähte durch die neue Bohrung zur Außenseite/Rückseite der Platine geführt.
    4. Die Drähte wurden mit dem im Gehäuse integrierten Schalter verbunden, sodass beim Öffnen des Schalters die Batterie physisch vom Rest der Stromversorgungsschaltung der Platine getrennt wird, was ein vollständiges Ausschalten des Geräts ermöglicht.

*   **Auswirkungen auf zukünftige Hardware-Revisionen:**
    *   Integration eines Schiebeschalters (*slide switch*) für Ein/Aus oder einer Einschaltsteuerung über einen Taster (*soft latching power switch*) im Schaltplan und PCB-Design.
    *   Vorsehen von dedizierten Leiterbahnen und Pads zum komfortablen Verkabeln eines externen Schalters (falls dieser am Gehäuse beibehalten werden soll), um manuelle Leiterbahnschnitte und improvisierte Bohrungen in der Produktion zu vermeiden.

---

<a id="sec-2-3"></a>
### **[2.3 Überhitzung von U14 (TP4056X) und Systemabschaltung](#sec-2-3)**

*   **Problembeschreibung:**
    Nachdem die vollständig im Gehäuse montierte Platine für etwa 10 Minuten in Betrieb gelassen wurde, stellte das System den Betrieb komplett ein.
    
    Bei den anschließenden Überprüfungen wurde Folgendes festgestellt:
    *   Der integrierte Batterielade-Schaltkreis **U14** (`TP4056X-42-ESOP8`) war extrem heiß.
    *   Die Spannung an der Batterieleitung (`V_batt`) betrug **0V**.
    *   Dies deutet darauf hin, dass entweder der Lade- oder Schutz-Chip dauerhaft beschädigt wurde oder ein interner thermischer Schutzmechanismus aktiviert wurde, der den Ausgang abschaltet, um katastrophale Schäden zu vermeiden.
