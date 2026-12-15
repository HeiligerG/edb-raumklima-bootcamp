# Tag 3 – Aus Erwartungen ausführbare Prüfungen machen

## Ziel und Voraussetzungen

Am Ende kann eine andere Person deine Testfälle mit denselben Daten ausführen. Du hast mindestens fünf kleine Fälle, einen eindeutigen Regelbezug und erste tatsächliche Ergebnisse an einem ausdrücklich bezeichneten Prüfobjekt. Eine fertige Lernenden-App ist **keine Voraussetzung**.

Du brauchst die Pflichtanforderungen/AK aus `02`, R1, [Vorlage 04](../vorlagen/04-tests.md), eine Trainer-Beispieldatei und gegebenenfalls eine geprüfte Referenz-App. Kläre mit der Betreuung, was heute verfügbar ist. Bei rein schriftlichem Material führst du zunächst eine fachliche Erwartungsprüfung aus und markierst die App-Ausführung als «nicht ausgeführt».

## Tagesablauf

| Zeit | Arbeit und Ergebnis |
|---|---|
| 08:00–08:15 | Aktiven Stand, offene Entscheidungen und Prüfobjekt klären |
| 08:15–09:00 | Input und Übung: ein Kriterium in einen Test übersetzen |
| 09:00–09:45 | Normal- und Randwertfälle in `04` formulieren |
| 09:45–10:00 | Pause |
| 10:00–11:00 | Weitere Fälle für Verlauf, Datenquelle und Ausfall vorbereiten |
| 11:00–12:00 | Testdaten zuordnen und Fälle von zweiter Person nachlesen lassen |
| 12:00–13:00 | Mittag |
| 13:00–13:45 | PE-Verbindungspaket U3 sichten oder Referenz-/Dateiersatz dokumentieren |
| 13:45–14:15 | Erste freigegebene Prüfungen an Referenz oder verfügbarer App |
| 14:15–14:30 | Pause |
| 14:30–15:15 | Soll/Ist auswerten, eine konkrete Rückmeldung U4 vorbereiten |
| 15:15–15:40 | Reserve für Wiederholung/Präzisierung, keine erzwungene Live-Abnahme |
| 15:40–16:00 | Ergebnisse sichern und EDB-Trainer übergeben |

## 1. Was ist ein Testfall?

**Mini-Input:** Das Akzeptanzkriterium sagt, **was** gelten soll. Der Testfall beschreibt, **wie** jemand es prüft: Vorbedingung, Eingabe, Schritte, Erwartung. Ein Testlauf ergänzt tatsächliches Ist, Prüfobjekt, Stand, Quelle, Zeit und Ergebnis. Ein ausgefülltes Soll-Feld ist noch kein bestandener Test.

Nimm AK-01 aus eurer eigenen Kette. Formuliere einen Fall in `04`, lass die zweite Person nur die Anleitung lesen und frage: «Welche Datei/Adresse öffnest du? Welcher Wert ist der neueste? Was genau vergleichst du?» Ergänze die fehlenden Angaben, bevor du testest.

## 2. Kleine, gezielte Testsuite erstellen

Erstelle mindestens diese fünf Fallgruppen, bei Bedarf als einzelne Unterfälle:

1. **Normalfall:** Temperatur und Feuchte mit Einheit sowie passender Temperaturstatus, zum Beispiel 23,4 °C und 50 % → gut nach R1.
2. **Randwerte:** Mindestens 20,0, 26,0, 26,1 und 28,0 °C vergleichen; weitere R1-Werte in der Tabelle ergänzen. Teste nicht nur Werte weit weg von den Grenzen.
3. **Verlauf:** Mindestens drei bekannte Einträge mit Wert und Zeitpunkt mit der Anzeige vergleichen. Notiere die vereinbarte Reihenfolge; verwechsle neuesten Wert nicht mit zufälliger Auswahl.
4. **API-Ausfall nach erfolgreichem Laden:** API gezielt nicht erreichbar, lokale App und `data.json` weiterhin erreichbar; Dateidaten werden gemäss vorhandenem Fallback geladen. Quelle nachweisen.
5. **Frischer Start bei API-Ausfall:** Ohne zuvor geladene Sensorliste starten; gleicher erreichbarer lokaler Server und Datei. Diesen Fall separat protokollieren, weil ein funktionierender späterer Fallback noch keinen erfolgreichen Erststart beweist.

Ergänze einen **fachlichen Analysefall** zu fehlenden Werten oder alter Messung. Erwartung: keine gültige Klimaaussage aus fehlenden Daten ableiten, Alter separat beachten. Die Untersuchung ist keine neue Validierungs-/Onlineanzeige-Pflicht für AE. Falls solche Funktionen fehlen, dokumentierst du die Modellgrenze und klärst die Einordnung statt automatisch «MVP nicht erfüllt» zu urteilen.

## 3. Daten kontrollieren, nicht raten

EDB darf Werte auf Papier und in einer eigenen Arbeitskopie vorbereiten. AE ändert die **eigene** `data.json` selbst oder stellt eine ausdrücklich freigegebene Kopie bereit. PE/Trainer bereitet kontrollierte Testquellen vor. Keine fremden Forks bearbeiten und keine Testnachrichten in die gemeinsam genutzte reale Datenquelle schicken.

Beim API-Stand des SuvaSense-Backends liegen die relevanten Felder unter `items[0].recorded_at`, `items[0].readings.bme680.temp_c` und `items[0].readings.bme680.hum_pct`; die Sensorliste enthält `items` mit `serial_number`. Manche vorhandenen AE-Tag-2-Beispiele verwenden noch flache Felder `timestamp`, `temperature`, `humidity`. **Nicht blind gegeneinander austauschen.** Lass den Trainer Datenformat und App-Stand zuordnen; ein Formatwiderspruch ist kein Anlass, selbst einen Adapter zu bauen. Für EDB reicht die eindeutige Zuordnung von Feld, Wert und Quelle im Protokoll.

Schreibe bei jedem Datensatz Namen/Pfad, Stand, Quelle (Datei, Simulator oder Sensor), Seriennummer falls vorhanden und den neuesten erwarteten Eintrag auf. JSON schreibt `23.4`, dein Bericht darf `23,4` schreiben. Alte Beispieldaten sind keine aktuelle Raummessung.

## 4. Übergabe und erste Ausführung

Sichte U3 anhand der [Übergabeanforderungen](../zusammenarbeit.md): API-Basisadresse, Seriennummer, echte/simulierte Quelle, passende Antwort und Betriebsansprechperson. PE zeigt möglichst einen selbst ausgeführten Schritt bis zur API; technische Freigabe und Plattformwahl verantworten die Trainer. Eine reine `/health`-Antwort belegt noch keine verwendbaren Messwerte. Ist U3 noch nicht bereit, wähle mit der Betreuung Referenz oder Datei und protokolliere das.

Führe zunächst einen ungefährlichen Normal- und Randwerttest am vereinbarten Objekt aus. Notiere Ist sofort, ohne Soll nachträglich passend zu ändern. Ergebnis heisst **bestanden**, **abweichend**, **blockiert** oder **nicht ausgeführt**. «Referenz-App geprüft» ist keine Abnahme einer Lernenden-App.

## 5. Ausfallfälle sicher vorbereiten

Nur Eigentümer/Trainer stellt eine falsche API-Adresse ein oder blockiert gezielt API-Anfragen. Der lokale Webserver, die App und `data.json` laufen weiter. **Nicht den gesamten Browser offline schalten**, nicht den gemeinsam verwendeten Stack stoppen. Beobachte Dateiabruf und angezeigte bekannte Werte, bei Bedarf mit technischer Begleitung im Netzwerk-Tab.

Für den frischen Start öffnet der Eigentümer nach Vereinbarung eine neue Sitzung ohne vorher geladene Sensorliste und prüft das Verhalten erneut. Kann dies nicht zuverlässig hergestellt werden, lautet das Ergebnis «blockiert», nicht «bestanden». Cache und eine bereits bekannte Sensorwahl dürfen kein vermeintlicher Beweis sein. Nach dem Test stellt der Eigentümer die ursprüngliche Konfiguration wieder her.

## Ergebnis, Selbstcheck und Übergabe

- [ ] Mindestens fünf Fallgruppen sind mit AK-/R1-Bezug ausführbar beschrieben.
- [ ] Sollwerte stehen vor der Ausführung fest; Ist ist nur bei tatsächlichem Lauf ausgefüllt.
- [ ] Prüfobjekt (Referenz/Lernenden-App/Material), App-Stand, Datenquelle und Zeit sind erkennbar.
- [ ] API-Ausfall nach Live-Laden und frischer Start sind getrennte Fälle, ohne Offline-Versprechen.
- [ ] Eine Rückmeldung nennt konkrete Reproduktion, Soll/Ist und Empfänger, nicht bloss «geht nicht».

**U4:** Übergib über Betreuung einen kleinen Fall mit Quelle und Stand an die zuständige Person. Fachliche Unklarheit geht an EDB-Trainer, Daten/Betrieb an PE-Trainer, Darstellung/Logik an AE über AE-Trainer. Eine Referenzabweichung geht nicht als Fehlerbericht an eine ungetestete Lernenden-App. Bis 16:00 erhält EDB-Trainer den gesicherten Tagesstand. [Tag 4](tag-4.md) vertieft verfügbare Prüfungen und bereitet die Demo vor.

## Hilfe bei Blockaden

Keine App? Schreibe und prüfe die Testanleitung mit Beispieldatei/Papier, dann Referenz nutzen, wenn verfügbar. Unerwarteter Status? Zuerst Regelversion, neuesten Wert und Datenquelle vergleichen. API antwortet ohne neue Messungen? Alter separat notieren und PE-Betreuung fragen. Für Diagnose keine AE-Aufholzeit beanspruchen; notiere einen blockierten Fall und arbeite am nächsten weiter.
