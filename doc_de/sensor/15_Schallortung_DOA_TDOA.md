<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [15 - Schallortung (DOA/TDOA)](./00_sound_detector.md)

Dieses Dokument beschreibt im Detail die Implementierung der Algorithmen zur Schallortung basierend auf der Laufzeitverzögerung (**TDOA** - Time Difference of Arrival) und der Einfallsrichtung (**DOA** - Direction of Arrival).

## Inhaltsverzeichnis

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Einführung in TDOA](#sec-1)

### <a id="indice-2"></a> [2. Schätzprozess](#sec-2)
<a id="indice-2-1"></a> [2.1 Kreuzkorrelation (Lag-Berechnung)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Geometrie des Arrays](#sec-2-2)<br>

### <a id="indice-3"></a> [3. Analyse des Befehls READ_DOA_2D](#sec-3)
<a id="indice-3-1"></a> [3.1 Funktionsweise und Trigger-Logik](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Format des Daten-Frames](#sec-3-2)<br>
<a id="indice-3-3"></a> [3.3 Bedeutung im System](#sec-3-3)<br>

### <a id="indice-4"></a> [4. Quelldateien](#sec-4)

### <a id="indice-5"></a> [5. PySensor2 — Formeln in `tab_DOA_v1` / `v2` / `v3`](#sec-5)
<a id="indice-5-1"></a> [5.1 Konvertierung von ADC-Werten in Volt](#sec-5-1)<br>
<a id="indice-5-2"></a> [5.2 DC-Offset-Entfernung / Signalzentrierung](#sec-5-2)<br>
<a id="indice-5-3"></a> [5.3 Kreuzkorrelation](#sec-5-3)<br>
<a id="indice-5-4"></a> [5.4 Sub-Sample-Refinement und physikalische Konvertierung](#sec-5-4)<br>
<a id="indice-5-5"></a> [5.5 Physikalische Grenze des Lags, 1D-Arcsin und 2D-Fusion (atan2)](#sec-5-5)<br>
<a id="indice-5-6"></a> [5.6 Physikalische Verzögerung, samplebasierter Lag und sinusförmige Phasenverschiebung](#sec-5-6)<br>
<a id="indice-5-7"></a> [5.7 Projektionen s_x, s_y und atan2 (keine zwei 1D-Winkel)](#sec-5-7)<br>
<a id="indice-5-8"></a> [5.8 Ganzzahliger Lag, physikalische Grenze und Arcsin (Excel / ASENO)](#sec-5-8)<br>
<a id="indice-5-9"></a> [5.9 Nichtlineares θ(k), Empfindlichkeit dθ/dk und 2D-Kreuz](#sec-5-9)<br>
<a id="indice-5-10"></a> [5.10 Zusammenfassung der Geometrie, praktische Ursachen und schichtenweise Validierung](#sec-5-10)<br>
<a id="indice-5-11"></a> [5.11 50 kHz vs. 100 kHz: Lag und Winkelauflösung (10 cm)](#sec-5-11)<br>
<a id="indice-5-12"></a> [5.12 Hauptachsen (1–3, 2–4) und optionale diagonale Paare](#sec-5-12)<br>
<a id="indice-5-13"></a> [5.13 Drei Quellen: Blatt 28, TDOA 1D und 2D-Kreuz-Array](#sec-5-13)<br>
<a id="indice-5-14"></a> [5.14 Referenztabelle: k, x und Winkel (10 cm, 50 kHz, 1 kHz)](#sec-5-14)<br>
<a id="indice-5-15"></a> [5.15 2D-Tabelle: Realer Winkel → ganzzahlige Lags → rekonstruierter Winkel](#sec-5-15)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Einführung in TDOA](#indice-1)**

Die Schallortung in diesem System basiert auf einem Array aus 4 Mikrofonen. Durch Messung der geringen Zeitverzögerung (Lag), mit der dasselbe akustische Signal an verschiedenen Mikrofonen eintrifft, kann die Position oder Richtung der Schallquelle triaguliert werden.

---

<a id="sec-2"></a>
## **[2. Schätzprozess](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Kreuzkorrelation (Lag-Berechnung)](#indice-2-1)**
Um die Verzögerung zwischen zwei Kanälen zu ermitteln, wird eine Kreuzkorrelation im Zeitbereich oder über die FFT (GCC-PHAT) durchgeführt. Das Maximum der Korrelationsfunktion gibt den "Lag" bzw. die Phasenverschiebung in Samples an.

<a id="sec-2-2"></a>
### **[2.2 Geometrie des Arrays](#indice-2-2)**
Das System nutzt die physikalische Anordnung der 4 Mikrofone, um die Lags (in Samples) in Distanzen (basierend auf der Schallgeschwindigkeit) und schließlich in Elevations- und Azimutwinkel umzurechnen.

---

<a id="sec-3"></a>
## **[3. Analyse des Befehls `READ_DOA_2D`](#indice-3)**

Der Befehl `READ_DOA_2D` ist eine der kritischsten Komponenten für die Schallortung, da er eine **ereignisgesteuerte Erfassung (Triggered Capture)** implementiert.

<a id="sec-3-1"></a>
### **[3.1 Funktionsweise und Trigger-Logik](#indice-3-1)**

Im Gegensatz zu Direktlesebefehlen (wie `ReadADC`) sendet `READ_DOA_2D` die Daten nicht sofort, sondern wechselt in eine Überwachungsschleife:

1.  **Energieüberwachung**: Der Mikrocontroller überwacht kontinuierlich den Signalpegel auf den 4 Kanälen. Er berechnet die Energie als Summe der Absolutwerte der Samples (nach Abzug des Offsets von 2048).
2.  **Triggerschwelle**: Es gibt eine vordefinierte Schwelle (`DOA_ENERGY_TH = 150000UL`). Wenn die Energiesumme eines Signalstoßes diesen Wert überschreitet, wird dies als "akustisches Ereignis" gewertet.
3.  **Timeout**: Um permanente Blockaden bei totaler Stille zu vermeiden, verfügt der Befehl über ein Zeitlimit von **2 Sekunden**. Wenn in dieser Zeit kein Ton erkannt wird, sendet er die Nachricht `[DOA_2D,status=TIMEOUT]`.

<a id="sec-3-2"></a>
### **[3.2 Format des Daten-Frames](#indice-3-2)**

Sobald das Ereignis erkannt wird, sendet das System einen einheitlichen Daten-Frame, der mit dem Befehls-Ökosystem des Projekts kompatibel ist:
`[DOA_2D,status=EVENT,size=N,fs=Fs,energy=E,ADC1,...,ADC2,...,ADC3,...,ADC4,...,END]`

*   **Identifikator und Status**: Das Feld `status=EVENT` ermöglicht es, eine erfolgreiche Erfassung von einem `TIMEOUT` zu unterscheiden.
*   **Metadaten**: Enthält die Puffergröße (`size`), die Abtastrate (`fs`) und die insgesamt erfasste Energie (`energy`).
*   **Rohdaten (ADCx)**: Die Daten der 4 Kanäle werden in markierten Blöcken (`ADC1,`, `ADC2,` usw.) kommagetrennt gesendet, was das synchrone Parsing in Python erleichtert.

<a id="sec-3-3"></a>
### **[3.3 Bedeutung im System](#indice-3-3)**
Diese Implementierung ermöglicht es dem System, Hintergrundgeräusche zu ignorieren und sich ausschließlich auf transiente Signale (wie ein Klatschen oder Klopfen) zu konzentrieren. Dadurch wird sichergestellt, dass die analysierten Daten das Nutzsignal enthalten, das für eine präzise Ortung erforderlich ist.

---

<a id="sec-4"></a>
## **[4. Quelldateien](#sec-4)**
- [`read_adc_xcorr_command.c`](../../Sensor13/Commands/Src/read_adc_xcorr_command.c): Implementierung der Kreuzkorrelation zur Schätzung der Lags.
- [`read_doa_2d_command.c`](../../Sensor13/Commands/Src/read_doa_2d_command.c): Trigger-Logik und Erfassung von `DOA_2D`.
- [`sound_detection_command.c`](../../Sensor13/Commands/Src/sound_detection_command.c): Erkennungsalgorithmen und Alarme basierend auf Frequenzbändern.

---

<a id="sec-5"></a>
## **[5. PySensor2 — Formeln in `tab_DOA_v1` / `v2` / `v3`](#sec-5)**

Ja. Auf Blatt 28 sind für die ersten Versionen von `tab_DOA_v1.py` / `v2` / `v3` die ersten wichtigen Formeln des Algorithmus wie folgt definiert:

<a id="sec-5-1"></a>
### **[5.1 Konvertierung von ADC-Werten in Volt](#sec-5-1)**

Zuerst wird jeder Rohwert des ADC in eine Spannung umgerechnet:

$$V[n] = ADC[n] \cdot \frac{3.3}{4095}$$

Dies ist noch kein TDOA, sondern der erste Schritt zur Signalaufbereitung in Python.

---

<a id="sec-5-2"></a>
### **[5.2 DC-Offset-Entfernung / Signalzentrierung](#sec-5-2)**

Vor der Korrelation wird der Mittelwert jedes Kanals abgezogen:

$$x_1[n] = s_1[n] - \mu_1$$

$$x_2[n] = s_2[n] - \mu_2$$

Das Ziel ist es, den Gleichspannungsanteil (DC-Offset) des ADC zu eliminieren, damit die Korrelation von der akustischen Variation und nicht vom Mittelwert abhängt.

---

<a id="sec-5-3"></a>
### **[5.3 Kreuzkorrelation](#sec-5-3)**

Danach wird die Korrelation zwischen den beiden Kanälen berechnet:

$$R_{12}[k] = \sum_n x_1[n] \cdot x_2[n-k]$$

Das Maximum dieser Funktion gibt die relative Verzögerung zwischen den beiden Mikrofonen an:

$$k_{\max} = \arg\max_k R_{12}[k]$$

Dieser Wert $k_{\max}$ ist der **ganzzahlige Lag** in Samples.

---

<a id="sec-5-4"></a>
### **[5.4 Sub-Sample-Refinement und physikalische Konvertierung](#sec-5-4)**

Anschließend folgen die nächsten Formeln des Algorithmus:

$$\Delta = \frac{1}{2} \frac{R[k-1]-R[k+1]}{R[k-1]-2R[k]+R[k+1]}$$

$$k_{\mathrm{ref}} = k_{\max} + \Delta$$

und die physikalische Umrechnung:

$$\mathrm{TDOA} = \frac{k_{\mathrm{ref}}}{f_s}$$

$$x = \frac{c \cdot k_{\mathrm{ref}}}{d \cdot f_s}$$

$$\theta = \arcsin(x)$$

Zusammenfassend sind die drei ersten "echten" Formeln des Algorithmus: **Signalzentrierung**, **Kreuzkorrelation** und **Suche nach dem Maximum**. Die ADC-zu-Volt-Konvertierung ist ein vorgeschalteter, operativer Schritt in der Dokumentation.

---

<a id="sec-5-5"></a>
### **[5.5 Physikalische Grenze des Lags, 1D-Arcsin und 2D-Fusion (`atan2`)](#sec-5-5)**

Ja. Für ein **Mikrofonpaar** mit Abstand ($d = 10\,\mathrm{cm} = 0{,}1\,\mathrm{m}$) und ($f_s = 50\,\mathrm{kHz}$) ist die physikalische Grenze des Lags gegeben durch:

$$k_{\max} = \frac{d}{c}\, f_s$$

*(In diesem Abschnitt stellt $k_{\max}$ die **maximal zulässige Verzögerung in Samples** dar, die sich aus der Geometrie des Paares ergibt; sie darf nicht mit dem Index des Korrelationsmaximums $k_{\max} = \arg\max_k R_{12}[k]$ aus §5.3 verwechselt werden.)*

Unter Annahme von ($c \approx 343\,\mathrm{m/s}$):

$$k_{\max} = \frac{0.1}{343} \cdot 50000$$

$$k_{\max} \approx 14{,}58\ \text{Samples}$$

Somit liegt der physikalische Bereich des Lags bei etwa:

$$-14{,}58 \le k \le +14{,}58$$

Für ganzzahlige Lags verwendet man normalerweise:

$$k_{\text{max, int}} = 14$$

oder, um etwas Toleranz einzubauen:

$$k_{\text{max, int}} = 15$$

---

Für die auf Blatt 28 beschriebene physikalische Konvertierung gilt:

$$x = \frac{c \cdot k}{d \cdot f_s}$$

$$\theta = \arcsin(x)$$

Das Argument des Arkussinus muss folgende Bedingung erfüllen:

$$-1 \le x \le +1$$

Dies entspricht genau:

$$-\frac{d\, f_s}{c} \le k \le +\frac{d\, f_s}{c}$$

das heißt:

$$-14{,}58 \le k \le +14{,}58$$

Mit dieser 1D-Formel deckt der Winkel nicht den Bereich von $0^\circ$ bis $360^\circ$ ab, sondern liegt nur bei:

$$-90^\circ \le \theta \le +90^\circ$$

da `arcsin()` nur Werte in diesem Bereich zurückgibt.

Beispiele:

| Lag ($k$) | $x = \dfrac{c\,k}{d\,f_s}$ | 1D-Winkel |
| ----------: | -------------------------: | ----------: |
| $-14{,}58$ | $-1$ | $-90^\circ$ |
| $-7{,}29$ | $-0{,}5$ | $-30^\circ$ |
| $0$ | $0$ | $0^\circ$ |
| $+7{,}29$ | $+0{,}5$ | $+30^\circ$ |
| $+14{,}58$ | $+1$ | $+90^\circ$ |

Der entscheidende Punkt ist: **Ein einzelnes Mikrofonpaar kann $0^\circ$–$360^\circ$ nicht auflösen**. Es misst lediglich die Projektion der Wellenfront auf die Achse dieses Paares.

Um $0^\circ$–$360^\circ$ abzubilden, werden zwei Achsen benötigt, wie beim Kreuz-Array:

* X-Achse: `ADC1 - ADC3`
* Y-Achse: `ADC2 - ADC4`

Daraus berechnet man:

$$s_x = \frac{c \cdot k_x}{d \cdot f_s}$$

$$s_y = \frac{c \cdot k_y}{d \cdot f_s}$$

und anschließend:

$$\theta = \operatorname{atan2}(s_y, s_x)$$

Damit erhält man einen vollständigen Winkelbereich von:

$$0^\circ \ldots 360^\circ$$

oder, je nach Normalisierung:

$$-180^\circ \ldots +180^\circ$$

Für ($d = 10\,\mathrm{cm}$) und ($f_s = 50\,\mathrm{kHz}$) liegen die physikalischen Grenzen bei:

$$k_x,\, k_y \in [-14{,}58,\, +14{,}58]$$

Allerdings ist im idealen Fernfeld nicht jede extreme Kombination physikalisch plausibel, wenn man $(s_x, s_y)$ als Komponenten einer ebenen Richtung interpretiert. Es sollte annähernd gelten:

$$s_x^2 + s_y^2 \le 1$$

Das bedeutet:

* ($k_x = +14{,}58$, $k_y = 0$) entspricht der Richtung +X.
* ($k_x = 0$, $k_y = +14{,}58$) entspricht der Richtung +Y.
* ($k_x = +10{,}31$, $k_y = +10{,}31$) entspricht etwa $45^\circ$.
* ($k_x = +14{,}58$, $k_y = +14{,}58$) ist physikalisch unplausibel, da die resultierende Norm größer als 1 wäre.

Zusammenfassend: Für dieses Setup beträgt der maximale physikalische Lag pro Achse ca. **±14,6 Samples**. Für 1D entspricht dies **±90°**. Für eine vollständige $360^\circ$-Abdeckung müssen zwei orthogonale Paare mittels `atan2` fusioniert werden.

---

<a id="sec-5-6"></a>
### **[5.6 Physikalische Verzögerung, samplebasierter Lag und sinusförmige Phasenverschiebung](#sec-5-6)**

Ja, dies ist oft fehleranfällig, da hier **drei verschiedene Welten** vermischt werden:

1. **Reale physikalische Verzögerung** durch den Abstand der Mikrofone.
2. **Lag in Samples**, den die Kreuzkorrelation liefert.
3. **Phasenverschiebung einer Sinusschwingung**, die zudem periodisch und mehrdeutig sein kann.

Die vereinfachte Betrachtung für diese Tests sieht wie folgt aus:

Mit:

$$d = 10\,\mathrm{cm}$$

$$f_s = 50\,\mathrm{kHz}$$

kann das System physikalisch nur Verzögerungen messen zwischen:

$$-14{,}6\ \text{Samples} \quad \text{und} \quad +14{,}6\ \text{Samples}$$

Dies ist der entscheidende Wert.

Wenn eine Sinusschwingung der Frequenz ($f$) verwendet wird, übersetzt sich dieser maximale Lag in folgende Phasenverschiebung:

$$\phi_{\text{max}} = 360^\circ \cdot \frac{14{,}6}{N_{\text{periode}}}$$

wobei:

$$N_{\text{periode}} = \frac{f_s}{f}$$

Beispiel:

### Bei Verwendung von 1 kHz

$$N_{\text{periode}} = \frac{50000}{1000} = 50\ \text{Samples}$$

Daraus folgt:

$$\phi_{\text{max}} = 360^\circ \cdot \frac{14{,}6}{50}$$

$$\phi_{\text{max}} \approx 105^\circ$$

Somit entspricht der gesamte physikalische Bereich des Arrays bei einem Testsignal von **1 kHz** näherungsweise:

$$-105^\circ \ldots +105^\circ$$

Dies ist ein gut handhabbarer Bereich.

Praktische Empfehlung:

| Testfrequenz | Max. physik. Phasenverschiebung (ca.) |
| -------------------: | ---------------------------: |
| 500 Hz | $\pm 52^\circ$ |
| 1 kHz | $\pm 105^\circ$ |
| 1.5 kHz | $\pm 157^\circ$ |
| 2 kHz | $\pm 210^\circ$ |

Zur Vereinfachung wird empfohlen, mit **1 kHz** zu arbeiten und folgende Werte zu prüfen:

| Phasenverschiebung | Äquivalenter Lag (ca.) | Äquivalenter 1D-Winkel (ca.) |
| ---------------: | ---------------------: | ---------------: |
| $0^\circ$ | $0$ Samples | $0^\circ$ |
| $\pm 30^\circ$ | $\pm 4{,}17$ Samples | $\pm 16{,}6^\circ$ |
| $\pm 60^\circ$ | $\pm 8{,}33$ Samples | $\pm 34{,}8^\circ$ |
| $\pm 90^\circ$ | $\pm 12{,}5$ Samples | $\pm 59^\circ$ |
| $\pm 105^\circ$ | $\pm 14{,}6$ Samples | $\pm 90^\circ$ |

Als Faustformel gilt:

**Bei 1 kHz Frequenz und 50 kHz Abtastrate entspricht jedes Sample einer elektrischen Phasenverschiebung von 7,2°.**

$$1\ \text{Sample} = 7{,}2^\circ$$

Die physikalische Grenze von 10 cm entspricht rund **14,6 Samples**, was bei 1 kHz einer Phasenverschiebung von etwa **105°** entspricht.

---

<a id="sec-5-7"></a>
### **[5.7 Projektionen $s_x$, $s_y$ und `atan2` (keine zwei 1D-Winkel)](#sec-5-7)**

Ja, mit einer wichtigen Korrektur: **Es ist nicht ratsam anzunehmen, dass man zwei Winkel berechnet und diese kombiniert**. Korrekt ist es, anzunehmen, dass man **zwei Komponenten/Projektionen** der Richtung ermittelt.

Bei einem Kreuz-Array gilt:

* X-Paar: Mikrofone links-rechts, z. B. `ADC1 - ADC3`
* Y-Paar: Mikrofone unten-oben, z. B. `ADC2 - ADC4`

Jedes Paar liefert einen Lag:

$$k_x$$

$$k_y$$

Diese werden auf das physikalische Maximum normalisiert:

$$s_x = \frac{c \cdot k_x}{d \cdot f_s}$$

$$s_y = \frac{c \cdot k_y}{d \cdot f_s}$$

Diese Werte $s_x$ und $s_y$ sind die Projektionen (Schatten) der Einfallsrichtung auf die jeweilige Achse.

Danach wird der reale 2D-Winkel berechnet über:

$$\theta = \operatorname{atan2}(s_y, s_x)$$

Dies liefert den vollständigen Winkelbereich:

$$0^\circ \ldots 360^\circ$$

oder alternativ:

$$-180^\circ \ldots +180^\circ$$

---

Einfaches Beispiel mit ($d = 10\,\mathrm{cm}$), ($f_s = 50\,\mathrm{kHz}$):

Wie zuvor gezeigt:

$$k_{\text{max}} \approx 14{,}58$$

*(Hierbei ist $k_{\text{max}}$ die Grenzwertschranke in Samples aus §5.5.)*

Daraus ergibt sich:

### Quelle aus Richtung +X

$$k_x = +14{,}58$$

$$k_y = 0$$

$$s_x = 1$$

$$s_y = 0$$

$$\theta = \operatorname{atan2}(0,\,1) = 0^\circ$$

---

### Quelle aus Richtung +Y

$$k_x = 0$$

$$k_y = +14{,}58$$

$$s_x = 0$$

$$s_y = 1$$

$$\theta = \operatorname{atan2}(1,\,0) = 90^\circ$$

---

### Quelle unter 45°

$$s_x = \cos(45^\circ) = 0{,}707$$

$$s_y = \sin(45^\circ) = 0{,}707$$

Daraus folgt:

$$k_x = 14{,}58 \cdot 0{,}707 \approx 10{,}31$$

$$k_y = 14{,}58 \cdot 0{,}707 \approx 10{,}31$$

$$\theta = \operatorname{atan2}(0{,}707,\, 0{,}707) = 45^\circ$$

---

### Quelle unter 180°

$$k_x = -14{,}58$$

$$k_y = 0$$

$$s_x = -1$$

$$s_y = 0$$

$$\theta = \operatorname{atan2}(0,\,-1) = 180^\circ$$

---

Die Kernbeziehungen lauten:

$$k_x = k_{\text{max}}\cos(\theta)$$

$$k_y = k_{\text{max}}\sin(\theta)$$

Und umgekehrt:

$$\theta = \operatorname{atan2}(k_y,\, k_x)$$

sofern beide Paare denselben Abstand ($d$) und dieselbe Abtastrate aufweisen.

Das bedeutet: Das Verfahren wird für das andere Paar wiederholt, jedoch **nicht zur Bestimmung zweier 1D-Winkel**, sondern zur Ermittlung zweier Lags/Projektionen, aus denen per `atan2` der finale 2D-Winkel berechnet wird.

---

<a id="sec-5-8"></a>
### **[5.8 Ganzzahliger Lag, physikalische Grenze und Arcsin (Excel / ASENO)](#sec-5-8)**

Die Berechnungen sind korrekt. Der ganzzählige Lag erreicht jedoch **nicht exakt ±90°**, da die physikalische Grenze keine ganze Zahl ist.

Mit den Werten:

$$d = 0{,}10\,\mathrm{m}$$

$$f_s = 50000\,\mathrm{Hz}$$

$$c = 343\,\mathrm{m/s}$$

ergibt sich der maximale physikalische Lag zu:

$$k_{\text{max}} = \frac{d\, f_s}{c}$$

$$k_{\text{max}} = \frac{0{,}10 \cdot 50000}{343} = 14{,}577$$

Das bedeutet:

$$k_{\text{max}} \approx 14{,}58$$

Daher gilt:

* Mit ($k = 14$) ist der Wert ($+90^\circ$) noch nicht ganz erreicht.
* Mit ($k = 15$) wird die physikalische Grenze überschritten, und Excel liefert die Fehlermeldung `#NUM!`.

Die Auswertung zeigt genau dieses Verhalten:

$$x = \frac{c\, k}{d\, f_s}$$

Für ($k = 14$):

$$x = \frac{343 \cdot 14}{0{,}1 \cdot 50000} = 0{,}9604$$

$$\theta = \arcsin(0{,}9604) = 73{,}82^\circ$$

Korrekt.

Für ($k = 15$):

$$x = \frac{343 \cdot 15}{0{,}1 \cdot 50000} = 1{,}029$$

Da ($x > 1$) ist, kann der Arkussinus nicht berechnet werden, was zu `#NUM!` führt.

Der Wert, der exakt ($+90^\circ$) liefern würde, ist:

$$k = 14{,}577$$

Und für ($-90^\circ$):

$$k = -14{,}577$$

Daher enthält die Tabelle bei Verwendung rein ganzzahliger Lags keine exakten $\pm 90^\circ$-Werte:

| Lag (k) | Winkel (°) |
| --: | -----: |
| $-14$ | $-73{,}82^\circ$ |
| $-14{,}577$ | $-90^\circ$ |
| $0$ | $0^\circ$ |
| $+14$ | $+73{,}82^\circ$ |
| $+14{,}577$ | $+90^\circ$ |

Dies verdeutlicht, warum das **Sub-Sample-Refinement** so wichtig ist. Liefert die verfeinerte Korrelation:

$$k_{\mathrm{ref}} = 14{,}58$$

dann ergibt sich:

$$\theta \approx 90^\circ$$

Werden nur ganzzahlige Werte akzeptiert, ist der letzte gültige Wert vor der Sättigung ($k = 14$), was etwa ($73{,}8^\circ$) entspricht.

In Excel kann der Wert ($x$) vor der Anwendung von `ASENO` begrenzt werden, um den Fehler `#NUM!` zu vermeiden:

```excel
=GRAD(ASENO(MAX(-1;MIN(1;E2))))
```

wobei `E2` die Spalte für `x` ist.

Hinweis: Dies kaschiert jedoch, dass ein Lag von ($k = 15$) physikalisch unplausibel ist. Für eine technische Analyse empfiehlt sich eine zusätzliche Validierungsspalte:

```excel
=WENN(ABS(E2)>1;"UNGÜLTIG";GRAD(ASENO(E2)))
```

Fazit: Die Tabelle ist korrekt. Die reale Grenze liegt bei ca. $\pm 14{,}58$ Samples. Bei ganzzahligen Lags springt der berechnete Winkel von $\pm 73{,}8^\circ$ direkt in den ungültigen Bereich.

---

<a id="sec-5-9"></a>
### **[5.9 Nichtlineares θ(k), Empfindlichkeit dθ/dk und 2D-Kreuz](#sec-5-9)**

Korrekt. **Der Winkel verhält sich nicht linear zum Lag ($k$)**, da die Umrechnung den Arkussinus nutzt:

$$\theta = \arcsin\left(\frac{c\,k}{d\, f_s}\right)$$

Mit der Definition:

$$k_{\text{max}} = \frac{d\, f_s}{c}$$

folgt:

$$\theta = \arcsin\left(\frac{k}{k_{\text{max}}}\right)$$

In diesem Fall:

$$k_{\text{max}} = 14{,}577$$

Daraus ergibt sich:

$$\theta = \arcsin\left(\frac{k}{14{,}577}\right)$$

Daraus resultiert, dass **ein Sample nicht immer demselben Winkelschritt entspricht**.

Nahe ($k = 0$) ist das Verhalten nahezu linear:

| Lag-Schritt | Ungefähre Winkeländerung |
| ----------: | --------------------: |
| $0 \to 1$ | $3{,}93^\circ$ |
| $1 \to 2$ | $3{,}96^\circ$ |
| $2 \to 3$ | $3{,}99^\circ$ |
| $3 \to 4$ | $4{,}05^\circ$ |

Nahe der physikalischen Grenze steigt die Kurve jedoch steil an:

| Lag-Schritt | Ungefähre Winkeländerung |
| ----------: | --------------------: |
| $10 \to 11$ | $5{,}68^\circ$ |
| $11 \to 12$ | $6{,}42^\circ$ |
| $12 \to 13$ | $7{,}69^\circ$ |
| $13 \to 14$ | $10{,}72^\circ$ |
| $14 \to 14{,}58$ | $16{,}18^\circ$ |

Die **Winkelauflösung verschlechtert sich somit nahe $\pm 90^\circ$**, wenn die Auflösung des Lags konstant bleibt.

Ein kleiner Fehler im Lag hat nahe $0^\circ$ kaum Auswirkungen auf den Winkel, führt aber nahe der physikalischen Grenzen zu großen Winkelfehlern.

Die Empfindlichkeit ergibt sich aus der Ableitung:

$$\frac{\mathrm{d}\theta}{\mathrm{d}k} = \frac{1}{k_{\text{max}}\,\sqrt{1 - \left(\frac{k}{k_{\text{max}}}\right)^2}}$$

Nähert sich ($k$) dem Wert ($k_{\text{max}}$), wird der Nenner sehr klein, und die Empfindlichkeit strebt gegen unendlich.

Praktische Schlussfolgerungen für das System:

* Nahe $0^\circ$ (Schalleinfall senkrecht zur Achse) ist die Winkelauflösung optimal.
* Nahe $\pm 90^\circ$ ist die Winkelschätzung sehr empfindlich gegenüber Fehlern.
* Das Sub-Sample-Refinement bringt hier einen signifikanten Gewinn.
* Für 2D-Schätzungen sollten stets beide Achsen mittels `atan2` kombiniert werden, anstatt sich auf ein einzelnes Paar nahe der Sättigungsgrenze zu verlassen.

Wenn im Kreuz-Array eine Achse nahe der Sättigung liegt, befindet sich die andere Achse nahe Null. Die 2D-Kombination stabilisiert somit die berechnete Richtung.

---

<a id="sec-5-10"></a>
### **[5.10 Zusammenfassung der Geometrie, praktische Ursachen und schichtenweise Validierung](#sec-5-10)**

Genau das ist der Vorteil der eigenen Herleitung: Es trennt die mathematischen Zusammenhänge von den reinen Code-Details.

Es ist kein "Wunder" nötig, um präzise Ergebnisse zu erzielen, sondern eine **präzise Kontrolle der Testbedingungen**.

Folgende Aspekte sind nun mathematisch definiert:

$$k_{\text{max}} = \frac{d\, f_s}{c}$$

$$x = \frac{k}{k_{\text{max}}}$$

$$\theta = \arcsin(x)$$

und für 2D:

$$s_x = \frac{k_x}{k_{\text{max}}}$$

$$s_y = \frac{k_y}{k_{\text{max}}}$$

$$\theta = \operatorname{atan2}(s_y,\, s_x)$$

Dies bildet das geometrische Fundament des Systems.

Mögliche Fehlerquellen in der Praxis sind meist physikalischer Natur:

* Vorzeichenfehler bei den Mikrofonpaaren.
* Falsche Zuordnung der ADC-Kanäle zu den physikalischen Mikrofonen.
* Ausrichtung des Gehäuses.
* Phasenverschiebung im analogen Signalpfad.
* Reflexionen (Tische, Wände, Gehäuse).
* Flache Korrelationsmaxima bei ungünstigen Signalen.
* Zu niedrige Signalpegel oder Übersteuerungen.
* Unterschiedlicher Phasengang der analogen Filter.

Dass beispielsweise ($k = 14$) nicht $90^\circ$ entspricht, sondern $73{,}8^\circ$, zeigt eine typische Unstimmigkeit auf, die das System fälschlicherweise als "defekt" erscheinen lassen kann.

Für eine strukturierte Inbetriebnahme empfiehlt sich eine schichtenweise Validierung:

1.  **Reine mathematische Validierung**: Manuelle Vorgabe bekannter Lags und Überprüfung der Winkelausgabe.
2.  **Validierung mit synthetischen Signalen**: Generierung zweier phasenverschobener Sinussignale in Python und Überprüfung der Lag-Schätzung.
3.  **Elektrische Validierung**: Ausgabe phasenverschobener Signale über den DAC direkt in die ADC-Eingänge (ohne Akustik).
4.  **Akustische Validierung**: Reale Tests mit Lautsprecher, Mikrofonen und Gehäuse im Raum.

---

<a id="sec-5-11"></a>
### **[5.11 50 kHz vs. 100 kHz: Lag und Winkelauflösung (10 cm)](#sec-5-11)**

Ja, das ist korrekt. Durch Erhöhung der Abtastrate von **50 kHz auf 100 kHz** verdoppelt sich die Anzahl der Samples, die zur Darstellung desselben physikalischen Laufzeitunterschieds zur Verfügung stehen.

Mit ($d = 0{,}1\,\mathrm{m}$) und ($c = 343\,\mathrm{m/s}$):

$$\mathrm{TDOA}_{\max} = \frac{d}{c}$$

$$\mathrm{TDOA}_{\max} = \frac{0{,}1}{343} = 291{,}5\,\mu\mathrm{s}$$

Diese physikalische Verzögerung ist konstant. Es ändert sich jedoch die Anzahl der Samples in diesem Fenster.

Bei **50 kHz**:

$$k_{\text{max}} = 291{,}5\,\mu\mathrm{s} \cdot 50000 = 14{,}58$$

Bei **100 kHz**:

$$k_{\text{max}} = 291{,}5\,\mu\mathrm{s} \cdot 100000 = 29{,}15$$

Der physikalische Bereich des Lags verdoppelt sich somit von:

$$-14{,}58 \ldots +14{,}58$$

auf:

$$-29{,}15 \ldots +29{,}15$$

Jedes Sample repräsentiert weniger Zeit, was die Auflösung verbessert:

$$T_s = \frac{1}{f_s}$$

Bei 50 kHz:

$$T_s = 20\,\mu\mathrm{s}$$

Bei 100 kHz:

$$T_s = 10\,\mu\mathrm{s}$$

Damit entspricht ein Fehler von einem Sample bei 100 kHz nur noch der halben zeitlichen Abweichung.

Nahe $0^\circ$ beträgt die ungefähre Winkelauflösung pro Sample:

$$\Delta\theta \approx \arcsin\left(\frac{1}{k_{\text{max}}}\right)$$

Bei 50 kHz:

$$\Delta\theta \approx \arcsin\left(\frac{1}{14{,}58}\right) \approx 3{,}93^\circ$$

Bei 100 kHz:

$$\Delta\theta \approx \arcsin\left(\frac{1}{29{,}15}\right) \approx 1{,}97^\circ$$

**Eine Verdopplung von ($f_s$) verdoppelt nahezu die Winkelauflösung im Zentrum.**

Die physikalische Präzision des Systems hängt jedoch zusätzlich ab von:

* Güte des Korrelationsmaximums,
* SNR (Signal-Rausch-Verhältnis),
* Signalbandbreite,
* Phasengleichheit der analogen Filter,
* ADC-Synchronisation,
* Raumakustik (Reflexionen),
* Art des Lags (ganzzahlig vs. Sub-Sample-Refinement).

Dennoch ist die mathematische Schlussfolgerung richtig: **100 kHz bietet eine deutlich bessere Ausgangsbasis für TDOA mit 10 cm Abstand als 50 kHz.**

---

<a id="sec-5-12"></a>
### **[5.12 Hauptachsen (1–3, 2–4) und optionale diagonale Paare](#sec-5-12)**

Ja: **Für die 2D-Schätzung mittels TDOA werden standardmäßig die beiden Hauptachsen verwendet**.

Bei der Kreuzgeometrie bietet sich folgende Zuordnung an:

$$X = \text{ADC1} - \text{ADC3}$$

$$Y = \text{ADC2} - \text{ADC4}$$

Das bedeutet:

* X-Achse: Mikrofon bei $0^\circ$ im Vergleich zu $180^\circ$.
* Y-Achse: Mikrofon bei $90^\circ$ im Vergleich zu $270^\circ$.

Daraus ergeben sich die Lags:

$$k_x$$

$$k_y$$

Diese werden auf das physikalische Maximum normalisiert:

$$k_{\text{max}} = \frac{d\, f_s}{c}$$

$$s_x = \frac{k_x}{k_{\text{max}}}$$

$$s_y = \frac{k_y}{k_{\text{max}}}$$

Und der 2D-Winkel berechnet sich zu:

$$\theta = \operatorname{atan2}(s_y,\, s_x)$$

Diagonale Paare (z. B. `ADC1-ADC2`, `ADC1-ADC4`, `ADC2-ADC3`, `ADC3-ADC4`) werden für die 2D-Basisschätzung **nicht zwingend benötigt**, eignen sich jedoch für:

* Plausibilitätsprüfungen,
* Fehlererkennung,
* Verbesserung der Robustheit (z. B. Kleinste-Quadrate-Schätzung über alle Paare),
* Verwerfen ungültiger Messungen bei geometrischen Widersprüchen.

Für den Einstieg empfiehlt sich die direkte Umsetzung:

$$\text{ADC1} - \text{ADC3} \;\Rightarrow\; k_x$$

$$\text{ADC2} - \text{ADC4} \;\Rightarrow\; k_y$$

$$\theta = \operatorname{atan2}(k_y,\, k_x)$$

Dabei muss auf das Vorzeichen geachtet werden. Je nach Definition der Subtraktionsreihenfolge bei der Kreuzkorrelation müssen ($k_x$) bzw. ($k_y$) eventuell invertiert oder der finale Winkel um einen festen Offset rotiert werden.

---

<a id="sec-5-13"></a>
### **[5.13 Drei Quellen: Blatt 28, TDOA 1D und 2D-Kreuz-Array](#sec-5-13)**

Die mathematischen Grundlagen stammen aus drei Bereichen:

1.  **Aus Blatt 28 (Dokumentation der DOA-Reiter)** ([28_Python_DOA_Tab.md](../../doc/sensor/28_Python_DOA_Tab.md)):
    Dort ist die Pipeline von `tab_DOA_v1.py` bis `tab_DOA_v4.py` dokumentiert: Kreuzkorrelation, ganzzahliger Lag, parabolisches Refinement, Konvertierung in TDOA und physikalische Winkelberechnung mittels:
    
    $$\mathrm{TDOA} = \frac{\tau_{\mathrm{ref}}}{f_s}$$
    
    $$x = \frac{c \cdot \tau_{\mathrm{ref}}}{d \cdot f_s}$$
    
    $$\theta = \arcsin(x)$$
    
    Sowie die physikalische Grenze:
    
    $$k_{\text{max}} = \left\lfloor \frac{d}{c}\, f_s \right\rfloor$$
    
    *(In der Praxis wird diese Grenze für ganzzahlige Berechnungen durch den kontinuierlichen physikalischen Grenzwert $k_{\text{max}} = d\,f_s/c$ ergänzt.)*

2.  **Aus der geometrischen Definition von TDOA**:
    Bei einem Mikrofonpaar tritt die maximale Verzögerung auf, wenn der Schall parallel zur Achse des Paares einfällt:
    
    $$\mathrm{TDOA}_{\max} = \frac{d}{c}$$
    
    In Samples ausgedrückt:
    
    $$k_{\text{max}} = \frac{d\, f_s}{c}$$
    
    Die 1D-Beziehung ergibt sich aus:
    
    $$\Delta t = \frac{d}{c}\sin(\theta)$$
    
    In Samples umgerechnet:
    
    $$k = f_s\,\Delta t$$
    
    Daraus folgt:
    
    $$k = \frac{d\, f_s}{c}\sin(\theta)$$
    
    Und nach Umstellung:
    
    $$\theta = \arcsin\left(\frac{c\, k}{d\, f_s}\right)$$

3.  **Aus der 2D-Geometrie des Kreuz-Arrays**:
    Für eine vollständige Richtungsschätzung in der Ebene werden zwei orthogonale Projektionen benötigt:
    
    $$X = \text{ADC1} - \text{ADC3}$$
    
    $$Y = \text{ADC2} - \text{ADC4}$$
    
    Die Lags werden normalisiert:
    
    $$s_x = \frac{k_x}{k_{\text{max}}}$$
    
    $$s_y = \frac{k_y}{k_{\text{max}}}$$
    
    Der 2D-Winkel berechnet sich zu:
    
    $$\theta = \operatorname{atan2}(s_y,\, s_x)$$
    
    Dieses 2D-Verfahren war in den 1D-Dokumenten auf Blatt 28 nicht im Detail ausgeführt. Es leitet sich aus der Geometrie des Mikrofon-Arrays ab, basierend auf der Definition: `ADC1=0°`, `ADC2=90°`, `ADC3=180°`, `ADC4=270°`.

Vereinfacht ausgedrückt:
**Blatt 28 liefert die 1D-Konvertierung von Lag zu Winkel; die Geometrie des Kreuz-Arrays kombiniert zwei 1D-Lags mittels `atan2` zu einem 2D-Winkel.**

---

<a id="sec-5-14"></a>
### **[5.14 Referenztabelle: k, x und Winkel (10 cm, 50 kHz, 1 kHz)](#sec-5-14)**

Tabelle zur Validierung der Berechnungen: $c = 343\,\mathrm{m/s}$, $d = 0{,}1\,\mathrm{m}$, $f_s = 50\,\mathrm{kHz}$, Testfrequenz $1\,\mathrm{kHz}$ ($360^\circ$ Phasenwinkel pro Periode $\Rightarrow$ $7{,}2^\circ$ pro Sample).

$$k_{\text{max}} = \frac{d\, f_s}{c} \approx 14{,}577\ \text{Samples}$$

Spalte **Phasenwinkel (1 kHz)**: Ungefährer elektrischer Phasenwinkel in Grad für diesen Lag ($k \cdot 7{,}2^\circ \pm 3{,}6^\circ$, gerundet).

$$x = \frac{c\, k}{d\, f_s}, \qquad \theta = \arcsin(x)\ \text{(in Grad)}$$

| Phasenwinkel ca. (1 kHz) | $k$ | $x$ | $\theta$ (°) |
| ---------------------- | --: | ----: | -----------: |
| (−108) bis (−101) | $-14{,}5$ | $-0{,}995$ | $-84{,}10$ |
| (−104) bis (−97) | $-14$ | $-0{,}960$ | $-73{,}82$ |
| (−97) bis (−90) | $-13$ | $-0{,}892$ | $-63{,}10$ |
| (−90) bis (−83) | $-12$ | $-0{,}823$ | $-55{,}41$ |
| (−83) bis (−76) | $-11$ | $-0{,}755$ | $-48{,}99$ |
| (−76) bis (−68) | $-10$ | $-0{,}686$ | $-43{,}31$ |
| (−68) bis (−61) | $-9$ | $-0{,}617$ | $-38{,}13$ |
| (−61) bis (−54) | $-8$ | $-0{,}549$ | $-33{,}28$ |
| (−54) bis (−47) | $-7$ | $-0{,}480$ | $-28{,}70$ |
| (−47) bis (−40) | $-6$ | $-0{,}412$ | $-24{,}31$ |
| (−40) bis (−32) | $-5$ | $-0{,}343$ | $-20{,}06$ |
| (−32) bis (−25) | $-4$ | $-0{,}274$ | $-15{,}93$ |
| (−25) bis (−18) | $-3$ | $-0{,}206$ | $-11{,}88$ |
| (−18) bis (−11) | $-2$ | $-0{,}137$ | $-7{,}89$ |
| (−11) bis (−4) | $-1$ | $-0{,}069$ | $-3{,}93$ |
| (−4) bis (4) | $0$ | $0{,}000$ | $0{,}00$ |
| (4) bis (11) | $1$ | $0{,}069$ | $3{,}93$ |
| (11) bis (18) | $2$ | $0{,}137$ | $7{,}89$ |
| (18) bis (25) | $3$ | $0{,}206$ | $11{,}88$ |
| (25) bis (32) | $4$ | $0{,}274$ | $15{,}93$ |
| (32) bis (40) | $5$ | $0{,}343$ | $20{,}06$ |
| (40) bis (47) | $6$ | $0{,}412$ | $24{,}31$ |
| (47) bis (54) | $7$ | $0{,}480$ | $28{,}70$ |
| (54) bis (61) | $8$ | $0{,}549$ | $33{,}28$ |
| (61) bis (68) | $9$ | $0{,}617$ | $38{,}13$ |
| (68) bis (76) | $10$ | $0{,}686$ | $43{,}31$ |
| (76) bis (83) | $11$ | $0{,}755$ | $48{,}99$ |
| (83) bis (90) | $12$ | $0{,}823$ | $55{,}41$ |
| (90) bis (97) | $13$ | $0{,}892$ | $63{,}10$ |
| (97) bis (104) | $14$ | $0{,}960$ | $73{,}82$ |
| (101) bis (108) | $14{,}5$ | $0{,}995$ | $84{,}10$ |

Die Extremwerte von $\pm 14{,}5$ markieren die Grenze des physikalischen Bereichs; der ganzzahlige Lag erreicht nicht exakt $\pm 90^\circ$, da $k_{\text{max}}$ keine ganze Zahl ist (siehe §5.8).

---

<a id="sec-5-15"></a>
### **[5.15 2D-Tabelle: Realer Winkel → ganzzahlige Lags → rekonstruierter Winkel](#sec-5-15)**

Referenz für ein Kreuz-Array mit Abstand $d = 0{,}1\,\mathrm{m}$, $f_s = 50\,\mathrm{kHz}$, $c = 343\,\mathrm{m/s}$ und

$$k_{\text{max}} = \frac{d\, f_s}{c} \approx 14{,}577\ \text{Samples}.$$

Für jeden realen Winkel $\theta$ (Schrittweite $5^\circ$) werden die theoretischen Komponenten $s_x = \cos\theta$ und $s_y = \sin\theta$ sowie die theoretischen Lags $k_x = k_{\text{max}}\, s_x$ und $k_y = k_{\text{max}}\, s_y$ berechnet. Durch Rundung auf die nächste ganze Zahl ergeben sich die ganzzahligen Lags (`ROUND` / runden). Die Rekonstruktion erfolgt über:

$$\theta_{\mathrm{rec}} = \operatorname{atan2}(k_y^{\mathrm{int}},\, k_x^{\mathrm{int}})$$

in Grad. Die Spalte **θ rec 0…360** zeigt dieselbe Richtung im Intervall $[0^\circ,\,360^\circ)$. Der **Fehler** ist die minimale Winkeldifferenz zwischen $\theta_{\mathrm{rec}}$ und dem realen $\theta$ im Intervall $(-180^\circ,\,180^\circ]$, sodass z. B. $270^\circ \equiv -90^\circ$ einem Fehler von Null entspricht.

In Vielfachen von $45^\circ$ beträgt der Fehler exakt **0**. Der maximale absolute Winkelfehler in dieser Tabelle beträgt aufgrund der Lag-Diskretisierung **ca. 2,09°**.

| θ real (°) | s_x=cos θ | s_y=sin θ | k_x | k_y | k_x int | k_y int | θ rec (−180…180) | θ rec 0…360 | Fehler (°) |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 1,0000 | 0,0000 | 14,58 | 0,00 | 15 | 0 | 0,00 | 0,00 | 0,00 |
| 5 | 0,9962 | 0,0872 | 14,52 | 1,27 | 15 | 1 | 3,81 | 3,81 | -1,19 |
| 10 | 0,9848 | 0,1736 | 14,36 | 2,53 | 14 | 3 | 12,09 | 12,09 | 2,09 |
| 15 | 0,9659 | 0,2588 | 14,08 | 3,77 | 14 | 4 | 15,95 | 15,95 | 0,95 |
| 20 | 0,9397 | 0,3420 | 13,70 | 4,99 | 14 | 5 | 19,65 | 19,65 | -0,35 |
| 25 | 0,9063 | 0,4226 | 13,21 | 6,16 | 13 | 6 | 24,78 | 24,78 | -0,22 |
| 30 | 0,8660 | 0,5000 | 12,62 | 7,29 | 13 | 7 | 28,30 | 28,30 | -1,70 |
| 35 | 0,8192 | 0,5736 | 11,94 | 8,36 | 12 | 8 | 33,69 | 33,69 | -1,31 |
| 40 | 0,7660 | 0,6428 | 11,17 | 9,37 | 11 | 9 | 39,29 | 39,29 | -0,71 |
| 45 | 0,7071 | 0,7071 | 10,31 | 10,31 | 10 | 10 | 45,00 | 45,00 | 0,00 |
| 50 | 0,6428 | 0,7660 | 9,37 | 11,17 | 9 | 11 | 50,71 | 50,71 | 0,71 |
| 55 | 0,5736 | 0,8192 | 8,36 | 11,94 | 8 | 12 | 56,31 | 56,31 | 1,31 |
| 60 | 0,5000 | 0,8660 | 7,29 | 12,62 | 7 | 13 | 61,70 | 61,70 | 1,70 |
| 65 | 0,4226 | 0,9063 | 6,16 | 13,21 | 6 | 13 | 65,22 | 65,22 | 0,22 |
| 70 | 0,3420 | 0,9397 | 4,99 | 13,70 | 5 | 14 | 70,35 | 70,35 | 0,35 |
| 75 | 0,2588 | 0,9659 | 3,77 | 14,08 | 4 | 14 | 74,05 | 74,05 | -0,95 |
| 80 | 0,1736 | 0,9848 | 2,53 | 14,36 | 3 | 14 | 77,91 | 77,91 | -2,09 |
| 85 | 0,0872 | 0,9962 | 1,27 | 14,52 | 1 | 15 | 86,19 | 86,19 | 1,19 |
| 90 | 0,0000 | 1,0000 | 0,00 | 14,58 | 0 | 15 | 90,00 | 90,00 | 0,00 |
| 95 | -0,0872 | 0,9962 | -1,27 | 14,52 | -1 | 15 | 93,81 | 93,81 | -1,19 |
| 100 | -0,1736 | 0,9848 | -2,53 | 14,36 | -3 | 14 | 102,09 | 102,09 | 2,09 |
| 105 | -0,2588 | 0,9659 | -3,77 | 14,08 | -4 | 14 | 105,95 | 105,95 | 0,95 |
| 110 | -0,3420 | 0,9397 | -4,99 | 13,70 | -5 | 14 | 109,65 | 109,65 | -0,35 |
| 115 | -0,4226 | 0,9063 | -6,16 | 13,21 | -6 | 13 | 114,78 | 114,78 | -0,22 |
| 120 | -0,5000 | 0,8660 | -7,29 | 12,62 | -7 | 13 | 118,30 | 118,30 | -1,70 |
| 125 | -0,5736 | 0,8192 | -8,36 | 11,94 | -8 | 12 | 123,69 | 123,69 | -1,31 |
| 130 | -0,6428 | 0,7660 | -9,37 | 11,17 | -9 | 11 | 129,29 | 129,29 | -0,71 |
| 135 | -0,7071 | 0,7071 | -10,31 | 10,31 | -10 | 10 | 135,00 | 135,00 | 0,00 |
| 140 | -0,7660 | 0,6428 | -11,17 | 9,37 | -11 | 9 | 140,71 | 140,71 | 0,71 |
| 145 | -0,8192 | 0,5736 | -11,94 | 8,36 | -12 | 8 | 146,31 | 146,31 | 1,31 |
| 150 | -0,8660 | 0,5000 | -12,62 | 7,29 | -13 | 7 | 151,70 | 151,70 | 1,70 |
| 155 | -0,9063 | 0,4226 | -13,21 | 6,16 | -13 | 6 | 155,22 | 155,22 | 0,22 |
| 160 | -0,9397 | 0,3420 | -13,70 | 4,99 | -14 | 5 | 160,35 | 160,35 | 0,35 |
| 165 | -0,9659 | 0,2588 | -14,08 | 3,77 | -14 | 4 | 164,05 | 164,05 | -0,95 |
| 170 | -0,9848 | 0,1736 | -14,36 | 2,53 | -14 | 3 | 167,91 | 167,91 | -2,09 |
| 175 | -0,9962 | 0,0872 | -14,52 | 1,27 | -15 | 1 | 176,19 | 176,19 | 1,19 |
| 180 | -1,0000 | 0,0000 | -14,58 | 0,00 | -15 | 0 | 180,00 | 180,00 | 0,00 |
| 185 | -0,9962 | -0,0872 | -14,52 | -1,27 | -15 | -1 | -176,19 | 183,81 | -1,19 |
| 190 | -0,9848 | -0,1736 | -14,36 | -2,53 | -14 | -3 | -167,91 | 192,09 | 2,09 |
| 195 | -0,9659 | -0,2588 | -14,08 | -3,77 | -14 | -4 | -164,05 | 195,95 | 0,95 |
| 200 | -0,9397 | -0,3420 | -13,70 | -4,99 | -14 | -5 | -160,35 | 199,65 | -0,35 |
| 205 | -0,9063 | -0,4226 | -13,21 | -6,16 | -13 | -6 | -155,22 | 204,78 | -0,22 |
| 210 | -0,8660 | -0,5000 | -12,62 | -7,29 | -13 | -7 | -151,70 | 208,30 | -1,70 |
| 215 | -0,8192 | -0,5736 | -11,94 | -8,36 | -12 | -8 | -146,31 | 213,69 | -1,31 |
| 220 | -0,7660 | -0,6428 | -11,17 | -9,37 | -11 | -9 | -140,71 | 219,29 | -0,71 |
| 225 | -0,7071 | -0,7071 | -10,31 | -10,31 | -10 | -10 | -135,00 | 225,00 | 0,00 |
| 230 | -0,6428 | -0,7660 | -9,37 | -11,17 | -9 | -11 | -129,29 | 230,71 | 0,71 |
| 235 | -0,5736 | -0,8192 | -8,36 | -11,94 | -8 | -12 | -123,69 | 236,31 | 1,31 |
| 240 | -0,5000 | -0,8660 | -7,29 | -12,62 | -7 | -13 | -118,30 | 241,70 | 1,70 |
| 245 | -0,4226 | -0,9063 | -6,16 | -13,21 | -6 | -13 | -114,78 | 245,22 | 0,22 |
| 250 | -0,3420 | -0,9397 | -4,99 | -13,70 | -5 | -14 | -109,65 | 250,35 | 0,35 |
| 255 | -0,2588 | -0,9659 | -3,77 | -14,08 | -4 | -14 | -105,95 | 254,05 | -0,95 |
| 260 | -0,1736 | -0,9848 | -2,53 | -14,36 | -3 | -14 | -102,09 | 257,91 | -2,09 |
| 265 | -0,0872 | -0,9962 | -1,27 | -14,52 | -1 | -15 | -93,81 | 266,19 | 1,19 |
| 270 | -0,0000 | -1,0000 | -0,00 | -14,58 | 0 | -15 | -90,00 | 270,00 | 0,00 |
| 275 | 0,0872 | -0,9962 | 1,27 | -14,52 | 1 | -15 | -86,19 | 273,81 | -1,19 |
| 280 | 0,1736 | -0,9848 | 2,53 | -14,36 | 3 | -14 | -77,91 | 282,09 | 2,09 |
| 285 | 0,2588 | -0,9659 | 3,77 | -14,08 | 4 | -14 | -74,05 | 285,95 | 0,95 |
| 290 | 0,3420 | -0,9397 | 4,99 | -13,70 | 5 | -14 | -70,35 | 289,65 | -0,35 |
| 295 | 0,4226 | -0,9063 | 6,16 | -13,21 | 6 | -13 | -65,22 | 294,78 | -0,22 |
| 300 | 0,5000 | -0,8660 | 7,29 | -12,62 | 7 | -13 | -61,70 | 298,30 | -1,70 |
| 305 | 0,5736 | -0,8192 | 8,36 | -11,94 | 8 | -12 | -56,31 | 303,69 | -1,31 |
| 310 | 0,6428 | -0,7660 | 9,37 | -11,17 | 9 | -11 | -50,71 | 309,29 | -0,71 |
| 315 | 0,7071 | -0,7071 | 10,31 | -10,31 | 10 | -10 | -45,00 | 315,00 | 0,00 |
| 320 | 0,7660 | -0,6428 | 11,17 | -9,37 | 11 | -9 | -39,29 | 320,71 | 0,71 |
| 325 | 0,8192 | -0,5736 | 11,94 | -8,36 | 12 | -8 | -33,69 | 326,31 | 1,31 |
| 330 | 0,8660 | -0,5000 | 12,62 | -7,29 | 13 | -7 | -28,30 | 331,70 | 1,70 |
| 335 | 0,9063 | -0,4226 | 13,21 | -6,16 | 13 | -6 | -24,78 | 335,22 | 0,22 |
| 340 | 0,9397 | -0,3420 | 13,70 | -4,99 | 14 | -5 | -19,65 | 340,35 | 0,35 |
| 345 | 0,9659 | -0,2588 | 14,08 | -3,77 | 14 | -4 | -15,95 | 344,05 | -0,95 |
| 350 | 0,9848 | -0,1736 | 14,36 | -2,53 | 14 | -3 | -12,09 | 347,91 | -2,09 |
| 355 | 0,9962 | -0,0872 | 14,52 | -1,27 | 15 | -1 | -3,81 | 356,19 | 1,19 |

---

**DOKUMENT-METADATEN**
*   **Letzte Aktualisierung:** 30.06.2026
*   **Muster:** Schallortung und Winkelauflösung
*   **Status:** Deutsche Version vollständig übersetzt
