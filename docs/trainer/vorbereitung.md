# Trainer-Vorbereitung vor Kursbeginn

## Zweck und Geltung

Dieses Runbook ist eine ausführbare **Dokumentationsgrundlage**, kein Nachweis einer absolvierten Kurs-Generalprobe. Ein erfolgreicher MkDocs-Build prüft weder Serverbestand noch API, Hardware, Browser-Fallback oder reale Gruppengrösse. Die folgenden Punkte werden vor Ort mit Namen, Orten und Datum in einem kopierten [Kursstand 00](../vorlagen/00-stand.md) bestätigt.

## 1. Organisation und Betreuung konkret bestätigen

- Bestätige 08:00–16:00, Mittag 12:00–13:00, Pausen 09:45–10:00 und 14:15–14:30. Jede Tagesseite nutzt genau 390 Arbeitsminuten. Keine Abendaufgaben. Die historische Begrüssung Tag 1 von 08:00–08:45 ist eine lokal bestätigbare Annahme; ihre Einbettung in AE wird separat vom AE-Trainer geprüft.
- Erfasse Zahl und Vorkenntnisse der EDB-/AE-/PE-Lernenden, Räume und verfügbare Betreuung. Benenne EDB-, AE-, PE-/Technikansprechpersonen und Moderation, inklusive Vertretung. Plane EDB nicht als Disziplinarinstanz oder technischen Ersatzsupport.
- Ordne die [Übergaben U0–U6](../zusammenarbeit.md) den tatsächlichen Bedarfspunkten zu. Die AE-V2-Blöcke füllen den Tagesrahmen bereits aus; kein zusätzliches Daily, Testevent oder zweistündiger gemeinsamer Block wird vorausgesetzt. AE-Einzelarbeit und freier Tag 4 bleiben geschützt.
- Bestimme vor Tag 4 die reale Demo-Dauer. Jede AE-Person behält ihren Beitrag, jede EDB-/PE-Person einen eigenen fachlichen Anteil. Verwende [Formel und Beispiel](../tage/tag-5.md) und verteile bei Bedarf vorbereitete Demo-Runden in den Vormittag. Benenne Moderation ausdrücklich.

## 2. Interview organisieren und echten Rückfall bereithalten

Vereinbare einen erreichbaren Interviewpartner aus dem Nutzungskontext für Tag 1, beispielsweise eine Lehr- oder raumverantwortliche Person. Briefing: über konkrete eigene Erfahrungen berichten, keine gewünschte Musterantwort aufsagen; Wünsche nicht als Aufträge zusagen. Kläre Zeit, Einverständnis für Notizen und datensparsame Rollenbezeichnung.

Bereite einen schriftlichen Fall als Ersatz vor. Der folgende Fall darf direkt kopiert werden, muss aber mit **«Fiktiver schriftlicher Trainingsfall, kein Interviewbefund»** überschrieben sein:

> Eine Lehrperson nutzt denselben Lernraum morgens und nachmittags. Sie hat kein eigenes Messgerät und schaut vor Unterrichtsbeginn auf eine vorhandene Anzeige. Sie möchte Temperatur und Feuchte mit Einheit lesen und den Temperaturwert schnell einordnen. Über mögliche Massnahmen entscheidet sie zusammen mit der Raumverantwortung unter Beachtung örtlicher Regeln. Sie findet automatische Nachrichten interessant, braucht sie für diese erste Übung aber nicht. Über CO₂ oder die Ursache eines auffälligen Werts kann sie ohne passende Messquelle nichts Sicheres sagen. Wann ein Wert zuletzt erfasst wurde, müsste sie bei Unklarheit erfragen.

Der Fall ist bewusst kurz und lässt Rückfragen offen. Lernende üben Erkenntnisse, Annahmen und Zukunftsideen zu trennen. Er ersetzt keine reale Nutzervalidierung. Die Illustrationen im Runbook werden ebenfalls nicht als echte Interviews ausgegeben.

## 3. Gültigen fachlichen Ausgangsstand vorbereiten

1. Übernimm [R1](../regeln.md) als aktiven Ausgangsstand in den Kursstand und prüfe die AE-Materialien, die tatsächlich eingesetzt werden. Die neue AE-V2-Temperaturfunktion passt zu R1; ältere Unterlagen enthalten abweichende Grenzen oder kombinierte Logik. Ältere AE-`docs/edb` nicht als neue Regelquelle einsetzen.
2. Halte die R1-Randwerttabelle und einen kleinen passenden Beispieldatensatz vor Kursbeginn bereit. Feuchte sichtbar lassen, keinen kombinierten Gesamtstatus zur neuen Pflicht machen. Die exakten R1-Grenzen werden nicht als Norm oder Gesundheitswissen verkauft.
3. Lege fest, wo **ein** aktiver Regel-/Verbindungsstand liegt und wer ihn ändern darf. EDB recherchiert und begründet; AE arbeitet währenddessen mit R1. Änderungen brauchen abgestimmte Freigabe und Zeitpunkt, nicht nachträgliche einseitige Neubewertung.
4. Lies die [Recherchequellen](../quellen.md), sichere bei Bedarf zulässige Auszüge mit Herkunft/Datum und prüfe vor dem Kurs die Erreichbarkeit erneut. Eine Quelle zu CO₂ belegt keine Temperaturgrenzen; der BME680-Gaswert ist kein gemessener CO₂-ppm-Wert.

## 4. Ablage ohne neue Dienste

Richte einen vorhandenen Kursordner oder den lokalen Kopier-/Sicherungsweg ein. Lege eine ausgefüllte `00`-Startkopie mit Namen, aktiven Regeln und verfügbaren Materialien bereit. Lernende kopieren die sechs Vorlagen selbst und pflegen ihre Ergebnisse ohne verpflichtenden Git-Workflow. Stelle sicher, dass Betreuung und Empfänger die Übergaben öffnen können. Kläre Kursregeln zu Hilfsmitteln und Daten; keine neuen EDB-KI-Disqualifikationen aus fremden Lernwegen übernehmen.

## 5. Referenzmaterial und technische Möglichkeiten prüfen

Der tatsächliche Serverbestand ist **nicht bestätigt**. Ein Server mit zugewiesener Debian-VM ist Planungsbasis, keine Behauptung über die vorhandene Installation. Bestätige mit PE-Betreuung Zugriff, Netzwerk, Rechte, Ressourcen, Sensorbestand und Betriebsverantwortung. PE führt eigene Lernschritte aus und kennzeichnet bereits Vorbereitetes. EDB installiert weder Hypervisor noch Backend.

Bereite eine technisch getrennte, geprüfte Trainer-Referenz und Dateien vor. Idealerweise anderer Host, sonst getrennte VM/Zugriffe/Ressourcen; derselbe Host bleibt gemeinsame Ausfallquelle. PE-Störtests dürfen die Referenz nicht beeinträchtigen. Sensor oder Simulator für die Referenz darf nicht unbemerkt auf PE umkonfiguriert werden. Ohne lauffähige Referenz mindestens beschriftete Daten, Screenshots und einen tatsächlichen vorab erzeugten Ablaufnachweis bereithalten. Ein hier erfundenes «bestanden» ist kein Ersatz.

### Minimaler EDB-Referenzdatensatz

Die folgende Tabelle ist **synthetisches Trainingsmaterial**, keine Messreihe. EDB kann damit Erwartungen prüfen, auch wenn noch keine App existiert. Für App-Tests muss der Trainer daraus eine zum konkreten App-Stand passende Datei bereitstellen.

| Kennung/Reihenfolge | Beispielzeit (UTC, historisch) | Temperatur °C | Feuchte % | Soll R1 |
|---|---|---:|---:|---|
| D-01, neuester Eintrag | 2026-01-01T08:30:00Z | 23,4 | 50 | gut |
| D-02 | 2026-01-01T08:25:00Z | 27,0 | 50 | kritisch |
| D-03 | 2026-01-01T08:20:00Z | 17,9 | 50 | schlecht |

Für Randwertläufe jeweils kontrolliert den gewünschten Wert zum neuesten machen; keine einzelne Anzeige mit zufälligem historischem Wert verwechseln. Ergänze die übrigen R1-Grenzwerte nach Bedarf als getrennte Testvarianten.

### Kompatible Datei statt widersprüchlicher Muster

Der gelesene Backend-Typ `ReadingPush` liefert verschachtelte `readings.bme680.temp_c`/`hum_pct` und `recorded_at`. Manche aktuelle AE-Tagesbeispiele verwenden noch flache Felder. Diese Inkonsistenz muss die zuständige AE-/Technikbetreuung **vor dem App-Test** für den verwendeten Stand auflösen. Das EDB-Paket ändert keine AE-Dateien und verlangt keinen neuen Adapter. Übergib eine nachweislich passende `data.json` sowie Feldzuordnung und kennzeichne den Stand. EDB darf zunächst die obige Tabelle fachlich prüfen und App-Läufe als blockiert markieren.

## 6. Generalprobe – ausführen und protokollieren, nicht voraussetzen

| Prüfung durch Trainer/Technik | Konkreter Nachweis vor Ort |
|---|---|
| Ordner und Vorlagen | Lernendenähnlicher Rechner öffnet/bearbeitet/sichert eine Kopie |
| Normalfall/Randwerte | Passende Referenz lädt 23,4 / 26,0 / 26,1 / 28,0 mit erwarteten Ergebnissen |
| Live-Datenweg, falls angeboten | PE/Technik verfolgt bezeichnete Nachricht bis API und Browser; Quelle/Seriennummer dokumentiert |
| API-Ausfall nach Live-Laden | Nur API-Anfragen stören, lokale App und Datei erreichbar lassen; echten Dateiabruf und Anzeige belegen |
| Frischer Start bei API-Ausfall | Separat ohne vorherige Sensorliste/zufälligen Cache prüfen; Startblockade ausdrücklich erfassen |
| Getrennte Umgebungen | PE-Ausfalltest beeinträchtigt Referenz nicht; gemeinsame Host-Risiken benannt |
| Demo-Rückfall | Ersatzmaterial öffnet vom geplanten Präsentationsgerät; Dauer passt zur Personenzahl |

Notiere Datum, System-/App-Stand, prüfende Person und Ergebnis in einem Testlauf. Kein Browser-Offline-Versprechen: Ein lokaler weiterlaufender Server ist etwas anderes als vollständig unterbrochene Erreichbarkeit. Wenn etwas fehlt, kennzeichne die Einschränkung und verwende den dokumentierten Datei-/Papierpfad. Konkrete AE-Code-/Dokukorrekturen bleiben ein separates Paket.

## Freigabe für den ersten Kurstag

EDB ist arbeitsfähig, wenn Auftrag/R1, Interview oder bezeichneter Ersatzfall, bearbeitbare Ablage, Referenzdaten, benannte Betreuung und echte Rückfallwege bereitliegen. Fehlende Live-Umgebung wird offen erfasst. Eine vollständige Generalprobe und die spätere Prüfung anderer Runbooks werden dadurch nicht als erledigt erklärt. Für tägliche Nachweise siehe [Durchführung und Hilfestufen](durchfuehrung.md).
