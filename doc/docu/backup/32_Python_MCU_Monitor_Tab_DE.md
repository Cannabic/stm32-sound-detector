<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# MCU Korrelationsstatistik-Monitor (DOA2)

Diese Registerkarte (`tab_DOA2.py`) ist ein erweitertes Diagnosetool zur Beobachtung und Validierung der Kreuzkorrelationsstatistiken, die direkt von der Firmware des Mikrocontrollers (MCU) berechnet werden.

Im Gegensatz zur Haupt-DOA-Registerkarte konzentriert sich dieser Monitor auf die "Rohdaten" und mathematischen Qualitätsmetriken, um sicherzustellen, dass die erkannten Verzögerungen (Lags) physikalisch konsistent sind, bevor sie von komplexen Algorithmen verarbeitet werden.

## Hauptfunktionen

### 1. MCU-Statistik-Überwachung
Zeigt in Echtzeit die Antwort des Befehls `ADC_XCORR_STATS` an. Dieser Befehl liefert:
*   **Lags**: Die erkannte Verzögerung zwischen den 6 möglichen Mikrofonpaaren (CH1-2, CH1-3, CH1-4, CH2-3, CH2-4, CH3-4).
*   **Timings**: Exakte Ausführungszeiten in der MCU für jede Korrelationsberechnung (`t_xcorr`) und die Gesamtverarbeitungszeit (`TOT`).
*   **Metadaten**: Abtastfrequenz (`fs`), Fenstergröße (`N`) und gesuchte maximale Verzögerung (`maxlag`).

### 2. Konsistenzmetriken (Closure Error)
Das System berechnet automatisch den **Schließungsfehler** zwischen Mikrofontrios. Bei einer perfekten Geometrie sollte die Summe der Verzögerungen in einer geschlossenen Schleife Null sein (z.B. `Lag(1,2) + Lag(2,3) - Lag(1,3) = 0`).
*   **Fehlerberechnung**: Die Fehler `e13`, `e14a` und `e24` werden überwacht.
*   **Closure RMS**: Ein globaler Qualitätswert.
    *   **RMS < 1.0**: Optimale Qualität.
    *   **RMS > 2.0**: Das System ignoriert die Winkelschätzung aufgrund mangelnder Konsistenz (mögliches Rauschen, Echos oder schwaches Signal).

### 3. 2D-Winkelschätzung und Fehler
Basierend auf dem Fernfeldmodell berechnet der Monitor:
*   **Komponenten θx, θy**: 1D-Winkel, projiziert auf die Hauptachsen (CH1-CH3 und CH2-CH4).
*   **Geschätzter Winkel (θ_est)**: Fusion der Achsen, um die absolute Einfallsrichtung (0° bis 360°) zu erhalten.
*   **Referenzwinkel (ref)**: Ermöglicht die manuelle Eingabe der tatsächlichen Position der Schallquelle, um den **Schätzfehler (err)** in Echtzeit zu berechnen.

## Anzeigemodi

Diese Registerkarte bietet über den Selektor **"Trama avanzada"** (Erweiterter Frame) zwei Detailstufen:

### Einfache Anzeige (Überwachungszwecke)
Konzentriert sich auf die schnelle Lesbarkeit der Endergebnisse.
> `10:25:01, ref=+0.0°, CH1-2:-1, CH1-3:-6, ..., θx=+25.4°, θy=+8.2°, rms=0.71, θ_est=+18.4°, err=+18.4°`

### Erweiterte Anzeige (Debugging-Zwecke)
Enthält interne MCU-Metriken und die Aufschlüsselung der Schließungsfehler.
> `10:25:01, ref=+0.0°, fs=48000Hz, N=512, maxlag=70, CH1-2:-1(340us), ..., TOT:2500us, θx=+25.4°, θy=+8.2°, e13=0, e14a=-1, e24=0, rms=0.71, θ_est=+18.4°, err=+18.4°`

## Protokollierungssystem (Logging)
Beinhaltet ein System zum Speichern von Protokollen, das:
1.  Die Auswahl einer `.log` oder `.txt` Datei ermöglicht.
2.  Sofort den gesamten in der Konsole angesammelten Verlauf speichert.
3.  Jeden neu empfangenen Frame in Echtzeit schreibt, was Langzeitaufnahmen für spätere statistische Analysen erleichtert.

---

## Aufzeichnung realer Tests

Nachfolgend ein Auszug aus den Tests, die nach der Vorzeichenumkehr des Sensors durchgeführt wurden. Er zeigt eine hohe Konsistenz beim Schließungsfehler (`rms`) und eine Winkelschätzung, die mit der physischen Position der Schallquelle übereinstimmt (Mobiltelefon ca. 20° von der Mittelachse versetzt).

```text
10:20:38, ref=+0.0°, CH1-2:-1, CH1-3:-5, CH1-4:-4, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+20.9°, θy=+12.4°, rms=0.71, θ_est=+31.0°, err=+31.0°
10:20:39, ref=+0.0°, CH1-2:-1, CH1-3:-6, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+25.4°, θy=+12.4°, rms=1.00, θ_est=+26.6°, err=+26.6°
10:20:40, ref=+0.0°, CH1-2:-2, CH1-3:-7, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+2, θx=+30.0°, θy=+12.4°, rms=0.71, θ_est=+23.2°, err=+23.2°
10:20:41, ref=+0.0°, CH1-2:-2, CH1-3:-7, CH1-4:-5, CH2-3:-5, CH2-4:-3, CH3-4:+2, θx=+30.0°, θy=+12.4°, rms=0.00, θ_est=+23.2°, err=+23.2°
10:20:42, ref=+0.0°, CH1-2:-1, CH1-3:-6, CH1-4:-5, CH2-3:-4, CH2-4:-3, CH3-4:+0, θx=+25.4°, θy=+12.4°, rms=1.00, θ_est=+26.6°, err=+26.6°
```

---

## Kalibrierungs- und Korrelationsaufnahmen

Zur Systemvalidierung wurden die folgenden Kreuzkorrelationsdiagramme zwischen den verschiedenen Mikrofonpaaren sowie eine allgemeine Ansicht des Monitors während der Tests aufgenommen.

### Allgemeine Korrelationsübersicht
![Allgemeine Übersicht](./pictures/20260209/Test_correlation.png)

### Details nach Paaren (SVG)

Nachfolgend sind die Korrelationsfunktionen für jedes Mikrofonpaar dargestellt. Der zentrale Peak zeigt die erkannte Verzögerung (Lag) an.

| Paar | Korrelationsdiagramm |
| :--- | :--- |
| **CH1-CH2** | ![Paar 1-2](./pictures/20260209/Corr(CH1,CH2)_–_Cross-correlation_20260209_124738.svg) |
| **CH1-CH3** | ![Paar 1-3](./pictures/20260209/Corr(CH1,CH3)_–_Cross-correlation_20260209_124754.svg) |
| **CH1-CH4** | ![Paar 1-4](./pictures/20260209/Corr(CH1,CH4)_–_Cross-correlation_20260209_124801.svg) |
| **CH2-CH3** | ![Paar 2-3](./pictures/20260209/Corr(CH2,CH3)_–_Cross-correlation_20260209_124807.svg) |
| **CH2-CH4** | ![Paar 2-4](./pictures/20260209/Corr(CH2,CH4)_–_Cross-correlation_20260209_124814.svg) |
| **CH3-CH4** | ![Paar 3-4](./pictures/20260209/Corr(CH3,CH4)_–_Cross-correlation_20260209_124821.svg) |
