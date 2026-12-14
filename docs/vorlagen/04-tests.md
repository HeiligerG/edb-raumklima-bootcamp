# 04 – Testfall, Ergebnis und Rückmeldung

## Ausfüllhilfe

Schreibe Soll und Schritte **vor** der Ausführung. Wiederhole den Testfallblock je TF und den Laufblock bei jeder Ausführung. Ein Testfall kann vorbereitet sein, ohne schon gelaufen zu sein. Trenne Referenz, Lernenden-App und fachliche Papier-/Dateiprüfung. Das Ist-Feld bleibt bei nicht ausgeführten Fällen ausdrücklich leer bzw. «nicht ausgeführt».

**Illustratives Testbeispiel, kein tatsächlicher Lauf:** TF-02 zu AK-01, R1; Eigentümer lädt kontrolliert 27,0 °C als neuesten Wert. EDB liest Wert, Einheit und Status. Soll: 27,0 °C und kritisch. Ist: **noch nicht ausgeführt**. Dateipfad, App-Stand und Quelle müssen vor einem echten Lauf ergänzt werden.

```text
Tests und Rückmeldungen – Stand <Datum, Bearbeitende>

TESTFALL TF-01 – <kurzer Zweck>
Anforderung/Akzeptanz: <A-xx, AK-xx>
Regelversion und Pfad: <R1 oder bestätigter Stand>
Fallart: <Normal / Randwert / Verlauf / API-Ausfall nach Laden / frischer Start / Analysefall>
Vorbedingung: <erreichbare App, Datei, Einwilligung/Nutzungsfenster>
Prüfobjekt geplant: <Referenz / Lernenden-App mit Eigentümer / Material>
Testdaten: <Pfad/Version, Werte, neuester Eintrag, Quelle, ggf. Seriennummer>
Benötigte vorbereitende Handlung durch Eigentümer/Trainer: <...>
Schritte:
1. <genauer Einstieg/Adresse oder Dokument>
2. <auszuführende Handlung>
3. <beobachtbares Ergebnis vergleichen>
Soll: <Wert, Einheit, Status oder anderer konkreter Vergleich; Quelle R1/AK>
Sicherheits-/Rücksetzschritt: <wer stellt welchen Ausgangszustand wieder her?>
Erstellt/gegengelesen durch: <Personen, Datum>

TESTLAUF L-01 zu <TF-xx>
Ausgeführt von/Gegenprüfung: <Personen>
Zeitpunkt: <Datum/Uhrzeit>
Tatsächliches Prüfobjekt: <Referenz / konkrete Lernenden-App / Material>
App-/Materialstand: <Version, datierte Kopie oder Eigentümerbestätigung>
Regelstand: <...>
Datenquelle und Stand: <API/Datei; Sensor/Simulator/Training; Pfad/Seriennummer>
API erreichbar? <ja/nein/nicht geprüft; kein Sensor-Onlinebeweis>
Datenzeit/Alter soweit bekannt: <...; nicht ungeprüft Geräte-Messzeit>
Ist: <konkrete Beobachtung oder NICHT AUSGEFÜHRT>
Ergebnis: <bestanden / abweichend / blockiert / nicht ausgeführt>
Nachweis: <Pfad/Ausschnitt, ohne Zugangsdaten/unnötige Personendaten>
Grenze der Aussage: <was ist damit nicht geprüft?>
Rückmeldung/Nächster Schritt: <RM-xx, Person, Bedarf>

RÜCKMELDUNG / ÄNDERUNG RM-01
Typ: <fachliche Unklarheit / Daten-Betrieb / Darstellung-Logik / Zukunftsidee / Regelvorschlag>
Bezug: <L-/TF-/AK-/A-xx oder noch kein Lauf>
Beobachtung bzw. vorgeschlagene Änderung: <keine Schuldzuweisung>
Reproduktion: <Vorbedingung, Daten, Schritte, Objekt/Stand>
Soll / tatsächliches Ist: <bei Idee: kein Defekt behauptet>
Auswirkung/Nutzen: <wer ist wobei betroffen?>
Priorität: <Kernfall betroffen / kleine Abweichung / später>
Empfänger über Betreuung: <konkrete Person/Rolle>
Empfang/Verständnis bestätigt: <wer, wann, welcher Fall>
Entscheidung: <offen / angenommen / zurückgestellt / abgelehnt, Begründung>
Entschieden durch/am: <zuständige Rollen, Datum; keine Alleinfreigabe durch EDB>
Bei Regeländerung betroffen: <Code, Tests, Beispiele, Zeitpunkt/Version>
Aktivierung: <erst nach abgestimmter Freigabe in 00; sonst bisheriger Stand>
Nächste Handlung/Verantwortung/Termin: <...>
Wiederholung: <neuer L-xx oder nicht ausgeführt>

KURZÜBERSICHT
TF | AK/Regel | letzter Lauf/Objekt | Ergebnis | offener Punkt/Empfänger
<...> | <...> | <...> | <...> | <...>

Gesamtgrenze: <welche Apps/Quellen/Startfälle wurden NICHT geprüft?>
```

## Ausfallprüfungen ausdrücklich trennen

API-Ausfall nach Laden und frischer Start ohne vorherige Sensorliste erhalten unterschiedliche TF-/Laufkennungen. Die lokale App und `data.json` müssen weiterhin erreichbar sein. Eine vorherige Cache-/Sensorauswahl-Abhängigkeit notieren. Kein Browser-Offline- oder verlustfreies Wiederanlaufversprechen ableiten. Sicherheitsrahmen und Schritte stehen an [Tag 3](../tage/tag-3.md).

## Qualitätsprüfung

Kann der Empfänger aus deiner Rückmeldung denselben Fall herstellen? Weiss er, ob seine App überhaupt geprüft wurde? Ein Screenshot allein ersetzt weder Reproduktion noch Soll/Ist. Ein Referenztest wird nie als Lernenden-Abnahme überschrieben.
