Anforderungsanalyse: Zufalls-Analysator (Mensch vs. Maschine)

1. Einleitung und Zielsetzung

Projekt: Webbasierte interaktive Applikation (Single-Page).
Ziel: Die Applikation soll analysieren, ob ein eingegebener Binärstring (bestehend aus 0 und 1) eher von einem Menschen ausgedacht oder von einem echten maschinellen Zufallsgenerator generiert wurde.
Methode: Analyse basierend auf Markov-Ketten erster Ordnung (Übergangswahrscheinlichkeiten) und der maximalen Sequenzlänge (Longest Run).

2. Benutzeroberfläche (UI) & Interaktion

Das Layout soll modern, übersichtlich und responsiv (Mobile First) gestaltet sein. Die UI-Sprache ist Deutsch.

2.1. Eingabebereich

Textfeld: Ein Eingabefeld für den Binärstring.

Validierung: Darf nur die Zeichen 0 und 1 akzeptieren.

Empfohlene Länge: Das UI sollte einen Hinweis geben, dass ca. 40 Zeichen optimal sind (ein Zähler für die aktuelle Zeichenanzahl ist zwingend erforderlich).

Button 1: "Analysieren"

Löst die Berechnungslogik aus. Ist nur klickbar, wenn das Textfeld mindestens 10 Zeichen enthält.

Button 2: "Echten Zufall generieren"

Befüllt das Textfeld mit einem echten, kryptographisch sicheren oder per Math.random() generierten 40-Bit-String und löst idealerweise direkt die Analyse aus.

2.2. Ausgabebereich (Ergebnisse)

Urteil (Verdict): Ein prominentes visuelles Element (z. B. ein farbiges Badge), das anzeigt: "🤖 Wahrscheinlich Maschine" oder "👤 Wahrscheinlich Menschlich".

Markov-Matrix: Eine übersichtliche Darstellung (Tabelle oder 2x2 Grid) der berechneten Übergangswahrscheinlichkeiten: $P(0|0)$, $P(1|0)$, $P(0|1)$, $P(1|1)$.

Serien-Analyse: Anzeige des "Längsten Runs" (die längste ununterbrochene Folge gleicher Ziffern).

Erklärungstext: Ein kurzer dynamischer Text, der erklärt, warum diese Entscheidung getroffen wurde (z. B. "Menschen wechseln zu oft zwischen 0 und 1" oder "Ein echter Zufall produziert längere Serien gleicher Zahlen").

3. Funktionale Anforderungen (Logik & Mathematik)

Die Kernlogik muss folgende Schritte bei Klick auf "Analysieren" ausführen:

3.1. Berechnung der Markov-Übergangswahrscheinlichkeiten

Gegeben sei ein String $S$ der Länge $N$.

Zähle alle Übergänge von Index $i$ zu $i+1$:

count_00: Anzahl der '00' Sequenzen.

count_01: Anzahl der '01' Sequenzen.

count_10: Anzahl der '10' Sequenzen.

count_11: Anzahl der '11' Sequenzen.

Berechne die Basis-Summen:

total_from_0 = count_00 + count_01

total_from_1 = count_10 + count_11

Berechne die Wahrscheinlichkeiten (in Prozent, gerundet auf 1 Nachkommastelle):

$P(0|0)$ = (count_00 / total_from_0) * 100

$P(1|0)$ = (count_01 / total_from_0) * 100

$P(0|1)$ = (count_10 / total_from_1) * 100

$P(1|1)$ = (count_11 / total_from_1) * 100
(Achtung: Division durch Null abfangen, falls ein Zeichen im String gar nicht vorkommt).

3.2. Berechnung der Runs (Serien)

Iteriere durch den String und zähle die Länge aufeinanderfolgender gleicher Zeichen.

Speichere den maximalen Wert in der Variable longest_run.

3.3. Bewertungs-Heuristik (Der "Turing-Test")

Die Klassifizierung erfolgt über einfache Schwellenwerte, die menschliche Psychologie (Spielerfehlschluss) modellieren:

Bedingungen für "Menschlich":
Ein String wird als "Menschlich" eingestuft, wenn eine oder beide der folgenden Bedingungen erfüllt sind:

Hohe Wechselrate: $P(1|0) > 65\%$ ODER $P(0|1) > 65\%$ (Menschen glauben fälschlicherweise, nach einer Zahl müsse oft die andere folgen, um "zufällig" zu wirken).

Vermeidung von Runs: Bei einer Stringlänge $\ge 30$ ist der longest_run < 5 (Menschen schreiben extrem selten Serien wie '00000', weil es für sie nicht zufällig aussieht).

Trifft keine der Bedingungen zu, wird das Urteil "Wahrscheinlich Maschine" gefällt.

4. Nicht-funktionale Anforderungen

Technologie-Stack: Die App soll bevorzugt als einzelne Datei (Single-File React/JSX mit TailwindCSS, oder alternativ Single-File HTML/JS/CSS) implementiert werden, um maximale Portabilität zu gewährleisten.

Fehlerbehandlung: Wenn ungültige Zeichen reinkopiert werden, müssen diese sofort per Regex aus dem Inputfeld gefiltert werden (z. B. value.replace(/[^01]/g, '')).

Performance: Die Analyse-Logik muss in $O(N)$ (lineare Zeit) laufen. Bei kurzen Strings (< 10.000 Zeichen) ist das trivial, sollte aber beachtet werden.

5. Testfälle zur Verifizierung (Für den Coding Agenten)

Testfall 1 (Menschlich):

Input: 0101010110100110111000101011010011010100

Erwartung: Hohe Wechselwahrscheinlichkeiten ($P(1|0)$ und $P(0|1)$ signifikant über 50%). Urteil: "Menschlich".

Testfall 2 (Maschinell):

Input: 1100000111010000111110110010110000101110 (Enthält 00000 und 11111)

Erwartung: Längster Run $\ge 5$. Wahrscheinlichkeiten nah bei 50% für alle Übergänge. Urteil: "Maschine".