# 02 – Anforderungen, Akzeptanz und Regelprüfung

## Ausfüllhilfe

Wiederhole den Anforderungsblock für 3–5 Anforderungen und den AK-Block für jedes Pflichtkriterium. Priorität heisst Pflicht im vereinbarten MVP, optional freiwillig oder Zukunft ausserhalb dieser Woche. R1 bleibt aktiv, bis ein abgestimmter Nachfolger in `00` steht. Fülle zuerst die Randwert-Erwartungen selbst aus und vergleiche dann mit der [Regelseite](../regeln.md).

```text
Anforderungen und Regeln – Stand <Datum, Bearbeitende>
Aktive Regelreferenz: <R1 oder bestätigter Nachfolger; Pfad aus 00>

ANFORDERUNG A-01
Bezug: <E-xx / Projektauftrag, Herkunft nennen>
Für <Rolle> soll die Lösung <beobachtbare Leistung>, damit <Nutzen>.
Priorität: <Pflicht / optional / Zukunft>
Begründung Nutzen UND Machbarkeit: <...>
Im vereinbarten MVP: <ja/nein; keine neue AE-Pflicht ableiten>
Offene Frage/Empfänger: <...>
Eigener Beitrag/Gegenprüfung: <Personen>

AKZEPTANZKRITERIUM AK-01 zu <A-xx>
Gegeben: <Ausgangssituation, gültiger Stand, Datenquelle>
Wenn: <konkrete Eingabe oder Handlung>
Dann: <beobachtbares Ergebnis mit Wert/Einheit/Regelbezug>
Nicht damit behauptet: <z.B. keine gesamte Luftqualitätsbewertung>
Vorgesehener Test: <TF-xx, ab Tag 3>

REGELBLATT
Version und Status: <R1 aktiv / Vorschlag separat benennen>
Geltungsbereich: gültige numerische Temperatur in °C, ungerundet vergleichen.
Feuchtigkeit: anzeigen, nicht in Temperaturstatus einrechnen.
Bereiche in eigenen Worten mit inklusiven Grenzen:
gut: <...>
kritisch: <...>
schlecht: <...>

RANDWERTE – Wert °C | Soll nach aktiver Regel | Begründung | AK/TF
17,9 | <...> | <...> | <...>
18,0 | <...> | <...> | <...>
19,9 | <...> | <...> | <...>
20,0 | <...> | <...> | <...>
23,4 | <...> | <...> | <...>
26,0 | <...> | <...> | <...>
26,1 | <...> | <...> | <...>
27,0 | <...> | <...> | <...>
28,0 | <...> | <...> | <...>
28,1 | <...> | <...> | <...>
23,4 bei 35 % / bei 70 % Feuchte | <...> | <Modellgrenze> | <...>
Fehlend/null/Text | <fachlich keine gültige Bewertung> | <keine 0 annehmen> | <Analysefall>
Alter gültiger Wert | <Status des Werts, Alter separat> | <...> | <Analysefall>
Gegenprüfung Randwerte: <Person, Datum, offene Abweichung>

QUELLENEINTRAG Q-01 (je Quelle wiederholen)
Recherchefrage: <...>
Herausgeber/Titel: <...>
URL oder bereitgestellter Auszug mit Stand: <...>
Abrufdatum und Fundstelle/Abschnitt: <...>
Tatsächlich gestützte Aussage in eigenen Worten: <...>
Kontext/Grenze der Quelle: <...>
Unsere Schlussfolgerung, getrennt vom Beleg: <...>
Stützt NICHT die exakten didaktischen R1-Grenzen, sofern nicht belegt.

BEGRÜNDUNG DES REGELMODELLS (kurzer eigener Absatz)
Wofür ist R1 im Bootcamp nützlich? <...>
Was erlaubt das Modell nicht zu behaupten? <...>
Was lernen wir zu Feuchte/CO2/Gas und zum Interviewbedarf? <Q-/E-Bezug>
Änderungsbedarf: <keiner oder RM-xx in 04; NICHT still aktiv setzen>

U1 an AE-Trainer: <Pfad/Version; drei Beispiele; Empfang in 00>
```

## Qualitätsprüfung

Lass ein AK von einer anderen Person in einen Testschritt übersetzen. Wenn sie raten muss, präzisiere Eingabe oder Erwartung. Keine Anforderung darf nur durch einen unverknüpften Wunsch begründet sein. Recherche darf eine Grenze sichtbar machen, statt eine Regeländerung erzwingen zu müssen.
