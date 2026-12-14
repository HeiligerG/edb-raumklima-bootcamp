# Übergaben, ohne andere Lernwege zu blockieren

## So übergibst du ein Ergebnis

Eine Übergabe ist nicht «wir haben es hochgeladen». Benenne Ergebnis, Zweck, verantwortliche Person, Empfänger, spätesten Bedarf, Ablage, Version und Rückfall. Nutze [Vorlage 00](vorlagen/00-stand.md). Der Empfänger öffnet den Stand und erklärt ein Beispiel in eigenen Worten. Ist er gerade im Unterricht, liefert der zuständige Trainer die Information im passenden vorhandenen Lernschritt; du verlangst keine spontane Unterbrechung.

Die Uhrzeiten auf EDB-Tagesseiten sind **EDB-Vorbereitungsfenster**, keine zusätzlichen AE-/PE-Termine. Bedarf im jeweiligen Lernweg geht vor. Die folgenden Übergaben werden vor Kursbeginn von den Trainern eingeordnet.

| ID | Was, von wem → an wen | Spätester Bedarf | Verständnisprüfung und Rückfall |
|---|---|---|---|
| U0 | Projektauftrag, R1 und Beispieldaten, Trainerteam → alle Trainer/Lernwege | Kursbeginn | Eigenen Beitrag nennen; vorbereiteter Stand bleibt nutzbar |
| U1 | Regelbezug, Randwerte und begründete Präzisierungen, EDB → AE-Trainer | Vor produktiver AE-Statuslogik an Tag 2 | Drei Werte gemeinsam einordnen; R1 liegt bereits bereit, Recherche blockiert AE nicht |
| U2 | Eine Broker-/Sensornachricht, PE → EDB und AE-Trainer | Ende Tag 2 | Quelle und Felder erklären; Trainer liefert bezeichnete Beispieldatei, solange PE noch arbeitet |
| U3 | Technisch geprüftes Verbindungspaket, PE/Trainer → AE-Trainer und EDB | Vor AE-Live-Anbindung Tag 3 | Browserzugriff technisch prüfen lassen; getrennte Referenz bzw. lokale Datei verwenden |
| U4 | Testfälle und konkrete Soll/Ist-Rückmeldung, EDB → zuständige AE-/PE-Person über Betreuung | Sobald ein passendes Ergebnis verfügbar ist | Empfänger versteht den Fall; sonst Referenzprüfung klar getrennt dokumentieren |
| U5 | Betriebs-/Wiederanlaufnachweis, PE → PE-Trainer und EDB | Vor Demo | Vorher, Unterbruch, Nachher erklären; offene Schritte sichtbar lassen |
| U6 | Eigener Demo-Beitrag mit Ersatzmaterial, alle Bereiche → benannte Moderation | Ende Tag 4 | Material öffnen und Dauer bestätigen; lokal erreichbarer Auszug/Video |

## PE praktisch einbeziehen

Bitte PE nicht um einen allgemeinen Vortrag. Bitte um **eine Nachricht** mit Quelle und Zeitpunkt an Tag 2 und **einen nachgewiesenen Datenweg bis zur API** an Tag 3. Frage: «Welche Temperatur und Feuchte sind hier enthalten? Ist das Sensor oder Simulation? Wer ist bei Ausfall zuständig?» Jede PE-Person soll eigene praktische Arbeit zeigen können; die PE-Betreuung begleitet dies. EDB bewertet weder Mitarbeit noch Disziplin und ersetzt keine technische Betreuung.

Das Verbindungspaket nennt Umgebung (PE oder Referenz), vollständige API-Basisadresse inklusive `/api/v1`, nachgewiesene Seriennummer, echte oder simulierte Quelle, passende Beispielantwort, Aktualisierungsannahme, Nutzungsfenster und Betriebsansprechperson. Keine Passwörter oder Verwaltungszugänge. EDB prüft Verständlichkeit; technische Freigabe und Plattformwahl liegen bei den Trainern.

Ein bereitgestellter Server mit Debian-VM ist nur Planungsbasis, kein garantierter Bestand. Referenz und PE-Lernumgebung müssen für Störtests getrennt sein. Auch separate VMs auf einem Host teilen eine Ausfallquelle. Ist PE noch nicht bereit, arbeitet PE weiter an den eigenen Schritten; AE übernimmt sie nicht.

## Wenn etwas fehlt

| Hindernis | Dein nächster sinnvoller Schritt |
|---|---|
| Interviewpartner fehlt | Schriftlichen Trainingsfall auswerten, als solchen markieren und offene Interviewfragen behalten |
| Nachricht/API fehlt | Trainer-Beispieldatei verwenden; Quelle «Trainingsdatei», kein Live-Nachweis |
| Lernenden-App nicht verfügbar | Testfälle mit Papier, Datei oder Trainer-Referenz vorbereiten; keine Lernenden-Abnahme behaupten |
| API fällt aus | Nur vereinbarte gezielte Prüfung; lokale App und `data.json` erreichbar lassen |
| Ganzes Netz fällt aus | Lokal gesicherte Arbeitsdokumente nutzen; App-Browserbetrieb nicht pauschal versprechen |
| Regelvorschlag noch nicht entschieden | R1 weiterverwenden und Vorschlag offen lassen |
| AE möchte Tag 4 keinen Test | Respektieren, Referenz oder vorhandene Nachweise prüfen; keine fremden Forks ändern |

Kein unangekündigter Plattformneustart und kein Wechsel der aktiven API mitten im Lernblock. Änderungen stimmen die Trainer ab und tragen den neuen Stand zentral ein.
