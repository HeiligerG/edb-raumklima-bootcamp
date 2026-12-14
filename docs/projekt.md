# Projektauftrag, Rollen und Mindestumfang

## Die Situation

In einem Lernraum möchten Menschen Messwerte verstehen und bei Bedarf eine passende Handlung mit der verantwortlichen Person abstimmen. Ein Sensor liefert Daten, eine Plattform stellt sie bereit und eine Web-App zeigt sie an. Ihr untersucht, welchen begrenzten Nutzen das tatsächlich bietet. Eine Anzeige ersetzt keine umfassende Beurteilung von Luftqualität, Gesundheit oder Gebäudetechnik.

**Dein Auftrag:** Erhebe einen konkreten Bedarf, priorisiere Anforderungen innerhalb des vorhandenen Produkts, präzisiere prüfbare Erwartungen und vergleiche sie mit verfügbaren Ergebnissen. Begründe auch, was bewusst nicht umgesetzt wird.

## Wer tut was?

| Rolle | Eigener Beitrag | Grenze |
|---|---|---|
| EDB | Interview, Anforderungen, Regelprüfung, Sollprozess, Tests, Nutzen und Einschränkungen | Keine fremden Forks bearbeiten, keine Serverbetreuung übernehmen |
| AE | Jede Person baut und erklärt ihre eigene Web-App | Kein neues gemeinsames Codeprojekt, keine EDB-Zusatzimplementierungspflicht |
| PE | Eigene Plattform aufbauen, Nachrichten und API nachweisen, Betrieb prüfen | Nicht voraussetzen, dass AE offene Plattformaufgaben übernimmt |
| Interviewpartner | Erfahrungen und Bedürfnisse schildern | Wünsche sind noch keine beauftragten Features |
| Trainerteam | Ausgangsstand, Lernbegleitung, technische Rückfallebene und Abstimmung | Benennt echte Verantwortliche, statt «alle» einzutragen |
| Moderation Tag 5 | Ablauf führen und Beiträge aufrufen | Wird ausdrücklich benannt; nicht automatisch EDB |

## MVP: die kleinste sinnvolle Produktversion

MVP bedeutet hier **Minimum Viable Product**: ein begrenzter Kern, mit dem ihr Nutzen zeigen und prüfen könnt. Es ist kein Wunschkatalog.

| Im vorhandenen Produktumfang | Einordnung für EDB |
|---|---|
| Temperatur in °C und relative Feuchtigkeit in % anzeigen | Werte und Einheit nachvollziehbar prüfen |
| Einfacher temperaturbasierter Status gut/kritisch/schlecht | Nach [R1](regeln.md), keine kombinierte Pflichtbewertung |
| Messwertverlauf | Angezeigte Werte mit bereitgestelltem Datensatz vergleichen |
| API-Zugriff mit lokaler `data.json` als Rückfall | Quelle und tatsächlich geprüften Startpfad protokollieren |
| Sensorwahl im vorgesehenen AE-Lernschritt | Nur vorhandene, übergebene Geräte/Dateidaten erwarten; kein zusätzlicher Sensor als Pflicht |

Die Live-Anbindung wird nach dem vorhandenen AE-Lernweg und der realen Verfügbarkeit durchgeführt. Dateidaten erlauben fachliche Arbeit, beweisen aber keinen Live-Datenweg. Fehlende Live-Integration wird offen benannt, nicht durch EDB zur neuen Zusatzpflicht gemacht.

**Optional oder Zukunft:** kombinierter Temperatur-/Feuchtestatus, CO₂-Anzeige mit geeigneter eigener Messquelle, E-Mail, Export, automatische Lüftung, Warnbenachrichtigungen, automatisches Aktualisieren oder zusätzliche Diagramme. Auch ein Interviewwunsch macht daraus keinen AE-/PE-Auftrag. Aus dem Gaswert des BME680 lässt sich kein gemessener CO₂-ppm-Wert ableiten.

## Eine Kette statt vieler Methoden

**Nur illustratives Beispiel, keine erhobene Interviewbeobachtung:**

| Stufe | Beispiel |
|---|---|
| I-01 | «Ich möchte vor einer Massnahme erkennen, ob der Raum zu warm ist.» |
| E-01 | Die Person braucht eine verständliche erste Orientierung. |
| A-01, Pflicht | Temperatur mit Einheit und verständlichem Temperaturstatus anzeigen. |
| AK-01 | Wenn gültige 27,0 °C geladen werden, sind 27,0 °C und «kritisch» nach R1 erkennbar. |
| TF-02 | Kontrollierten Datensatz laden, Anzeige und Status mit R1 vergleichen. |
| Ergebnis | Noch nicht geprüft; erst nach Ausführung mit App-Stand und Quelle eintragen. |
| Demo | Nur bei passendem Nachweis: «Diesen Fall haben wir an dieser App/Referenz geprüft.» |

Du erstellst eure eigene Kette. Bei fehlendem Interview verwendest du den ausdrücklich bezeichneten schriftlichen Trainingsfall, niemals ein angeblich reales Gespräch.

## Wann ist dein EDB-Auftrag erfüllt?

Eine andere Person findet eure tatsächlichen Interview-/Fallquellen, 3–5 priorisierte Anforderungen, eindeutige Akzeptanzkriterien, den Regelbezug, einen kleinen Sollprozess, ein aktuelles Aufgabenboard und ausführbare Tests. Mindestens eine Kette reicht bis zu einem **tatsächlich protokollierten** Ergebnis an einem klar benannten Prüfobjekt. Wenn nur Referenzmaterial verfügbar war, wird genau das gezeigt; eine Lernenden-Abnahme wird nicht behauptet. Offene Punkte und Empfänger sind erkennbar. Jede EDB-Person leistet einen eigenen fachlichen Demo-Beitrag.

Eine vollständige technische Fertigstellung aller Apps, perfekte Gestaltung, zusätzliche Methoden oder die Teilnahme an einem geselligen Abschluss sind keine EDB-Definition-of-Done.
