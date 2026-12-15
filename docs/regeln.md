# Gültiger Ausgangsstand R1 und Randwerte

## Geltung

**Stand: R1, 2026-12-14, aktiver fachlicher Ausgangsstand dieses EDB-Runbooks.** R1 erhält die einfache Temperaturfunktion der neuen AE-V2. Das Trainerteam trägt vor Kursbeginn R1 und den tatsächlichen Ablageort in `00-stand` ein und gleicht die verwendeten AE-Materialien damit ab. Diese Seite ändert keine anderen Repositories.

Die Werte sind ein **didaktisches Bootcamp-Regelmodell** für eindeutige Anforderungen und Tests, keine wissenschaftlich bestätigten Komfortgrenzen, Norm, medizinische Empfehlung oder Aussage «die Luft ist gesund». EDB recherchiert Kontext und Grenzen, begründet die Verwendung und schlägt bei Bedarf Änderungen vor. Es wird nicht verlangt, mit Quellen exakt diese didaktischen Zahlen zu «beweisen».

## Temperatur bewerten

Die Regel gilt für einen vorhandenen, gültigen numerischen Temperaturwert in °C. Vergleiche den ungerundeten Wert; Darstellung darf davon unabhängig beispielsweise eine Nachkommastelle verwenden. Dezimalkomma im Protokoll und Dezimalpunkt in JSON bezeichnen denselben Wert.

| Temperatur t | Temperaturstatus |
|---|---|
| t < 18 oder t > 28 | schlecht |
| 18 ≤ t < 20 oder 26 < t ≤ 28 | kritisch |
| 20 ≤ t ≤ 26 | gut |

| Testwert in °C | Soll nach R1 | Warum? |
|---:|---|---|
| 17,9 | schlecht | Unter äusserer Grenze |
| 18,0 | kritisch | Untere äussere Grenze gehört dazu |
| 19,9 | kritisch | Knapp unter gut |
| 20,0 | gut | Untere gute Grenze gehört dazu |
| 23,4 | gut | Normalfall |
| 26,0 | gut | Obere gute Grenze gehört dazu |
| 26,1 | kritisch | Knapp über gut |
| 27,0 | kritisch | Zweiter Normalfall |
| 28,0 | kritisch | Obere äussere Grenze gehört dazu |
| 28,1 | schlecht | Über äusserer Grenze |

Feuchtigkeit wird mit Einheit angezeigt, aber **nicht** in diesen Status eingerechnet. Beispielsweise ergeben 23,4 °C bei 35 % und bei 70 % im Temperaturmodell beide «gut». Daraus folgt keine Aussage über die Angemessenheit der Feuchtigkeit. Das ist eine bewusste Grenze des MVP.

## Daten fehlen oder sind alt

Ein fehlender Wert, `null`, eine leere Zeichenfolge oder Text statt Zahl ist **kein schlechter Temperaturzustand** und darf fachlich nicht als 0 °C interpretiert werden. Notiere «keine gültige Bewertung möglich». Prüfe mit dem Trainer, wie die vorhandene App damit umgeht; daraus folgt nicht automatisch ein neues Pflichtfeature oder ein Umbau der AE-Funktion. Die einfache AE-Funktion setzt gültige Zahlen voraus und validiert solche Eingaben nicht selbst.

Unterscheide im Protokoll:

| Aussage | Was sie belegt – und nicht belegt |
|---|---|
| Datenquelle API, Datei oder Simulator | Woher die verwendeten Werte stammen; API kann ebenfalls Simulatordaten liefern |
| API erreichbar | Ein Aufruf hat geantwortet; kein Beweis für einen online messenden Sensor |
| Sensor-/Onlinezustand | Separat belegter Betriebszustand; nicht aus «gut» ableitbar |
| Zeitstempel/Alter | Welcher Datenstand angezeigt wird; Backend-Zeit nicht ungeprüft als Geräte-Messzeit erklären |
| Temperaturstatus | Einordnung genau dieses gültigen Werts nach R1; keine Gesamtluftqualitätsbewertung |

Ein alter Wert von 23,4 °C bleibt im Modell «gut», auch wenn der Sensor inzwischen nicht erreichbar ist. Du protokollierst das Alter getrennt. Zusätzliche automatische Erkennung, Kennzeichnung oder Aktualisierung wird dadurch nicht zur neuen AE-Pflicht.

## Regeln ändern, ohne andere zu überfahren

1. Prüfe Quelle, Bedarf und betroffene Randfälle in [Vorlage 02](vorlagen/02-anforderungen.md).
2. Erfasse einen Änderungsvorschlag mit Nutzen, Aufwand und Auswirkung auf Code, Tests und Unterlagen in [Vorlage 04](vorlagen/04-tests.md).
3. EDB-Trainer stimmt ihn mit AE-Trainer und betroffenen Rollen **vor** einer Übernahme ab. Ohne Bestätigung bleibt R1 gültig. AE wartet nicht auf laufende Recherche.
4. Bei Annahme nennt der gemeinsame Kursstand neue Version, Freigebende, Aktivierungszeitpunkt und Pfad. Alte Stände werden ersetzt markiert; Empfänger bestätigen einen Randfall. Keine rückwirkende Bewertung einer App nach nie übergebenen Regeln.

Quellen und die Grenze zwischen Regelmodell und Fachwissen findest du unter [Recherche](quellen.md).
