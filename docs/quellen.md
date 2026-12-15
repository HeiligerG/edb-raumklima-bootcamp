# Quellen prüfen und Aussagen begrenzen

## Kleine Recherche mit konkretem Ergebnis

Plane an Tag 2 etwa 30 Minuten Recherche und 15 Minuten Auswertung ein. Formuliere zuerst eine Frage, zum Beispiel: «Warum reicht ein Temperaturstatus nicht aus, um die Luftqualität eines Schulzimmers zu beurteilen?» Suche nicht nach möglichst vielen Links.

1. Öffne eine Primärquelle unten und notiere Herausgeber, Titel, URL und Abrufdatum.
2. Lies die relevante Stelle im Zusammenhang. Betrifft sie Schulen, Büros, eine Jahreszeit oder einen speziellen Sensor?
3. Schreibe eine belegte Aussage in eigenen Worten und nenne Abschnitt oder kurze Fundstelle. Trenne sie von deiner Schlussfolgerung.
4. Notiere, was die Quelle **nicht** stützt. Übertrage CO₂-Grenzen nicht auf Temperatur oder Gaswiderstand.
5. Vergleiche mit eurem Interviewbedarf und R1. Ergebnis kann sein: «R1 bleibt als Übungsmodell; eine umfassende Luftqualitätsbewertung ist nicht Gegenstand des MVP.»

## Geeignete Einstiege

Die folgenden Seiten wurden am **2026-12-14 per Webabruf inhaltlich gelesen**. Das ist keine Prüfung der gesamten Website, keine Hardwaremessung und kein wissenschaftlicher Nachweis unserer Temperaturgrenzen.

| Quelle | Wofür du sie verwenden kannst | Wofür nicht |
|---|---|---|
| [BAG-Kampagne: Das Schulzimmer richtig lüften](https://www.schulen-lueften.ch/de) | Kontext Schulraum, Lüftung und mögliche menschliche Massnahmen | Kein Beleg für die exakten R1-Temperaturgrenzen |
| [BAG-Kampagne: Einschätzung von Luftwerten](https://www.schulen-lueften.ch/de/schulen-lehrpersonen/einschtzung-von-luftwerten) | CO₂-Fühler und Simulation als unterschiedliche Hilfsmittel; Grenzen einfacher Einschätzung | Keine Erlaubnis, aus Temperatur/Feuchte CO₂ zu berechnen |
| [Bosch Sensortec: BME680](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors/bme680/) | Herstellerangaben zu Gas-, Druck-, Feuchte- und Temperatursensorik; Datenblatt über die Produktseite | Gaswert nicht als direkt gemessenen CO₂-ppm-Wert ausgeben; zusätzliche Software nicht als installiert annehmen |

Wenn eine Seite nicht erreichbar ist, bitte die Betreuung um einen vorher gesicherten zulässigen Auszug mit Titel und Datum. Dokumentiere «Auszug verwendet» und recherchiere nicht endlos. Ein Suchtreffer oder eine KI-Antwort allein ist kein fachlicher Beleg.

## Quellen der Kursausgestaltung

Für Trainer und spätere Pflege: In benachbarten lokalen Checkouts wurden `ae-raumklima-bootcamp/docs/curriculum-v2.md`, `docs/projekt/projekt-anleitung-template.md` und `docs/tag-2/projekt-statuslogik-verlauf.md` gelesen. Sie begründen den Schutz des AE-Lernwegs und die Temperaturfunktion. Der Datenfeld-Abgleich erfolgte mit `SuvaSense/Backend/internal/domain/types.go`. Das sind **gezielte Dateipfade für die Pflege**, keine im EDB-Webauftritt vorausgesetzten Laufzeitlinks. Das Trainerteam prüft den tatsächlich eingesetzten Stand vor dem Kurs.

Bewusst gibt es keine fragilen Links aus der gebauten Website in fremde lokale Checkouts und keine erfundenen veröffentlichten URLs. Die älteren lokalen AE-Seiten unter `docs/edb` sind **keine neue verbindliche Regelquelle**. EDB verwendet den [hier bezeichneten aktiven Regelstand](regeln.md).

## Historisches Material erhalten

Im Repository-Ordner `informations/` bleiben `IT-Bootcamp_EDB.pdf`, `IT-Bootcamp 06.08-12.08.pdf` und `Retro IT-Bootcamp.csv` unverändert erhalten. Sie dokumentieren frühere Arbeit und Planung, nicht den aktuellen Pflichtumfang. Einige Diagrammdetails waren nicht zuverlässig lesbar. Der Retro-Export enthält reale Einträge **und viele unzugehörige Template-Beispiele**; nur identifizierbare echte Rückmeldungen dürfen als Erfahrung ausgewertet werden.

Illustrative Aussagen in diesem Runbook sind ausdrücklich Beispiele. Ersetze sie nicht still durch den Titel «Interviewresultat». Echte Aussagen erhältst du nur aus einem tatsächlichen Gespräch oder einem klar bezeichneten bereitgestellten Fall.
