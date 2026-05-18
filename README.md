# Zufalls-Analysator: Cyber-Terminal Edition

Ein hochpräzises Web-Tool zur Analyse der stochastischen Qualität von Binärsequenzen. Der **Zufalls-Analysator** nutzt statistische Heuristiken, um zu bestimmen, ob eine Eingabe wahrscheinlich von einem Menschen generiert wurde oder aus einer echten Zufallsquelle (Maschine) stammt.

![Projekt-Vorschau](screen.png)

## Zweck des Projekts

Menschen sind notorisch schlecht darin, echten Zufall zu simulieren. Wir neigen dazu, Muster zu vermeiden (z. B. zu häufiges Alternieren zwischen 0 und 1) oder statistisch wahrscheinliche Serien (Runs) zu unterdrücken. Dieses Tool macht diese unbewussten Muster sichtbar.

## Funktionen

- **Markov-Ketten-Analyse:** Berechnung der Übergangswahrscheinlichkeiten (P(0|0), P(1|0), etc.), um übermäßige Alternierung aufzudecken.
- **Run-Längen-Analyse:** Identifikation der längsten ununterbrochenen Folge gleicher Zeichen.
- **Echtzeit-Visualisierung:**
    - **Zustandsmodell:** Dynamisches Diagramm der Bit-Übergänge.
    - **Tank-Metapher-Analyse:** Pegelbasierte Darstellung der Verteilung.
- **Cyber-Terminal UI:** Ein konsistentes Design im Stil des **Industrial Cyber-Brutalismus** (Ferrari Red auf technischem Blueprint-Gitter).
- **Integrierter Zufallsgenerator:** Vergleichsmöglichkeit durch Generierung von kryptographisch sicherem Maschinenzufall (`window.crypto`).

## 🛠 Technologie-Stack

- **Frontend:** HTML5, CSS3 (Vanilla CSS mit Grid & Flexbox)
- **Typografie:** Manrope (Struktur) & Work Sans (Metadaten)
- **Logik:** Pure JavaScript (ES6+)
- **Design-Philosophie:** Industrial Cyber-Brutalism (Scharfe Kanten, hoher Kontrast, technische Metadaten).

## Installation & Nutzung

Da es sich um eine reine Client-Side-Anwendung handelt, ist keine Installation erforderlich:

1. Repository klonen oder ZIP herunterladen.
2. `index.html` in einem modernen Webbrowser öffnen.
3. Binärsequenz (0en und 1en) eingeben oder auf "Zufall Generieren" klicken.
4. "Start Analyse" drücken.