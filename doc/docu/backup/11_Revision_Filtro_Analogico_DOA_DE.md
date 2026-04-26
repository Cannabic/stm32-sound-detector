<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# Überprüfung und Korrektur des Analogfilters in der DOA-Anwendung

[Volver al Mapa Maestro](./00_sound_detector.md)

## 1. Allgemeiner Kontext

Während der Entwicklung des Schalleinfallsrichtung-Erkennungssystems (DOA - Direction of Arrival), das auf vier analogen Mikrofonen basiert, wurden unbefriedigende Verhaltensweise in den Ergebnissen des Richtungsschätzungsalgorithmus identifiziert.
Da die digitale Verarbeitung und die DOA-Methodik bereits weit fortgeschritten waren, wurde beschlossen, das analoge Front-End zu überprüfen, insbesondere den Filter/Vorverstärker, der jedem Mikrofon zugeordnet ist.

Ziel dieser Überprüfung war es, sicherzustellen, dass der Frequenzgang und die Verstärkung der analogen Schaltung mit den realen Anforderungen einer DOA-Anwendung auf Basis von TDOA (Time Difference of Arrival) übereinstimmen.

## 2. Im ursprünglichen Filter erkannte Probleme

Die Analyse des ursprünglich implementierten Filters ergab zwei Hauptprobleme:

### 2.1 Ungenügende Bandbreite für die DOA-Anwendung

Der ursprüngliche Filter wies einen schmalbandigen Bandpass-Frequenzgang auf, dessen nutzbares Band um einige hundert Hertz zentriert war und eine obere Grenzfrequenz in der Größenordnung von 1–2 kHz hatte.

Obwohl diese Art von Band für sehr spezifische Audioanwendungen (z. B. gefilterte Sprache) gültig sein kann, ist sie für ein Korrelations-basiertes DOA-System nicht geeignet, da:

* Die zeitliche Auflösung direkt von der effektiven Bandbreite abhängt.
* Ein schmales Band breite und mehrdeutige Korrelationsspitzen erzeugt.
* Die Winkelgenauigkeit beeinträchtigt wird, insbesondere bei Mikrofonabständen in der Größenordnung von 10 cm.

### 2.2 Nichteinhaltung des Verstärkungs-Bandbreiten-Produkts (GBW)

Zusätzlich zum Bandbreitenproblem wurde festgestellt, dass der ursprüngliche Filter beabsichtigte, hohe analoge Verstärkungen (≈50–60 dB) unter Verwendung eines MAX4466 Operationsverstärkers zu erzielen, dessen GBW etwa 600 kHz beträgt.

Dies impliziert eine grundlegende Einschränkung:

$$BW \approx \frac{GBW}{G}$$

Daraus folgt:

* Bei 60 dB (G≈1000) → BW ≈ 600 Hz
* Bei 50 dB (G≈316) → BW ≈ 2 kHz

In der Praxis konnte die Schaltung die gewünschte Bandbreite physikalisch nicht erreichen, selbst wenn die RC-Werte dies zu indizieren schienen. Der reale obere Pol wurde durch den Operationsverstärker selbst dominiert.

## 3. Systemanalyse und Neudefinition der Ziele

Nach Analyse des Gesamtsystems (Array-Geometrie, Mikrofone, Fs des ADC und DOA-Algorithmus) wurden folgende Schlüsselergebnisse festgehalten:

* Das System verwendet 4 kreuzförmig angeordnete Mikrofone, die um 90° versetzt sind und einen Abstand von ca. 10 cm zueinander haben.
* Die Abtastung erfolgt mit Fs = 48 kHz.
* Der DOA-Algorithmus basiert auf der Schätzung von Zeitverzögerungen (TDOA) mittels Korrelation.

In diesem Kontext:

* Das Nutzband ist ein kritischer Faktor für die DOA-Präzision.
* Extreme analoge Verstärkung hat keine Priorität, solange der ADC über einen ausreichenden SNR verfügt.
* Es ist vorzuziehen, die Bandbreite gegenüber der Verstärkung innerhalb der Einschränkungen der bestehenden Schaltung zu priorisieren.

## 4. Angewandte Lösung

Da die Hardware bereits gefertigt war und das Hinzufügen neuer Verstärkerstufen nicht realisierbar war, wurde die Lösung an die realen Möglichkeiten der bestehenden Schaltung angepasst.

### 4.1 Neudefinition des Frequenzgangs

Die Werte der RC-Komponenten, die den Bandpassfilter definieren, wurden neu entworfen, um folgende Ziele zu erreichen:

* Ein möglichst breites Nutzband für Audio.
* Eine mit dem GBW des MAX4466 kompatible Verstärkung.
* Vermeidung von Sättigung und Verzerrung unter moderaten SPL-Bedingungen.

Die endgültig gewählten Werte sind wie folgt (pro Kanal):

* **R1** = 8.2 kΩ
* **C1** = 1 µF → unterer Pol ≈ 20–25 Hz
* **R2** = 274 kΩ
* **C2** = 22 pF → idealer oberer RC-Pol ≈ 25–30 kHz

Die Verstärkung im mittleren Frequenzband beträgt ca.:

$$G \approx 1 + \frac{R_2}{R_1} \approx 34 (\approx 30–31 \text{ dB})$$

### 4.2 Reserve im oberen Pol

Wie während der Analyse empfohlen, wurde der obere RC-Pol des Filters über das Zielband hinaus gelegt, so dass:

* Die reale Bandbreitengrenze durch das Verstärkungs-Bandbreiten-Produkt des Verstärkers bestimmt wird.
* Zusätzliche Dämpfungen durch den RC-Filter selbst vermieden werden.
* Ein möglichst flacher Frequenzgang innerhalb des nutzbaren Bandes gewährleistet wird.

Experimentelle Messungen zeigen eine effektive Bandbreite von ca. 20 Hz – 17/18 kHz, was konsistent mit dem GBW des MAX4466 und der gewählten Verstärkung ist.

## 5. Rechtfertigung der Lösung für die DOA-Anwendung

Die gewählte Lösung ist aus folgenden Gründen für die DOA-Anwendung geeignet:

* Sie erhöht die nutzbare Bandbreite signifikant und verbessert die zeitliche Auflösung des TDOA-Algorithmus.
* Sie reduziert die Mehrdeutigkeit und die Verbreiterung der Korrelationsspitzen.
* Sie hält die Verstärkung in einem sicheren Bereich und vermeidet Clipping in realistischen Szenarien.
* Sie nutzt die Abtastung mit 48 kHz korrekt aus.
* Sie priorisiert die Kohärenz zwischen den Kanälen und die Stabilität gegenüber einer übermäßigen Verstärkung.

Diese Entscheidung steht im Einklang mit den üblichen Praktiken bei Korrelations-basierten eingebetteten DOA-Systemen.

## 6. Anpassung an die Einschränkungen der bestehenden Schaltung

Es ist wichtig hervorzuheben, dass:

* Die Lösung keine neuen Stufen oder Topologieänderungen einführt.
* Ausschließlich innerhalb der durch das bestehende Design vorgegebenen Grenzen gearbeitet wurde.
* Der gewählte Kompromiss die DOA-Leistung maximiert, ohne ein Hardware-Redesign zu erfordern.

Das resultierende analoge Front-End gilt als validiert, um mit der Anpassung und Evaluierung des DOA-Algorithmus fortzufahren, wobei die Gesamtleistung hauptsächlich von der digitalen Verarbeitung und der akustischen Umgebung dominiert wird.

## 7. Testergebnisse (Experimentelle Validierung)

Im Folgenden werden die Ergebnisse der Tests präsentiert, die nach der Implementierung der Änderungen an den Filtern für jeden der 4 Kanäle des Systems durchgeführt wurden. Diese Grafiken bestätigen den erzielten Frequenzgang und die Kohärenz zwischen den Kanälen für die DOA-Anwendung.

### Kanal 1 - Test 01
![Frequenzgang Kanal 1](./pictures/frequency_response_ch1_test01.svg)

### Kanal 2 - Test 01
![Frequenzgang Kanal 2](./pictures/frequency_response_ch2_test01.svg)

### Kanal 3 - Test 01
![Frequenzgang Kanal 3](./pictures/frequency_response_ch3_test01.svg)

### Kanal 4 - Test 01
![Frequenzgang Kanal 4](./pictures/frequency_response_ch4_test01.svg)




