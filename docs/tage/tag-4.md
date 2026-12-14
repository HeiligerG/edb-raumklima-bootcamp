# Tag 4 – Ergebnisse prüfen und Nutzen vorbereiten

## Ziel und Voraussetzungen

Du vergleichst den Bedarf mit dem tatsächlich erreichten Ergebnis und bereitest einen ehrlichen fachlichen Demo-Beitrag vor. Deine EDB-Arbeitsaufträge sind heute verbindlich. **AE gestaltet Tag 4 weiterhin frei; Teilnahme an Tests ist freiwillig.** Du kannst alle EDB-Kernaufträge auch mit Referenz, Datei und bisherigen Nachweisen bearbeiten.

Du brauchst `00` bis `04`, den aktiven Regelstand, [Vorlage 05](../vorlagen/05-demo.md), einen abgestimmten Testgegenstand und lokal erreichbares Ersatzmaterial. Offene Testfälle bleiben sichtbar, auch wenn heute nicht jede App verfügbar ist.

## Tagesablauf

| Zeit | Arbeit und Ergebnis |
|---|---|
| 08:00–08:15 | Mit EDB-Trainer Prüfobjekt, Priorität und Einladungen klären |
| 08:15–09:45 | Eigene Testläufe an freigegebener Referenz/Datei oder freiwillig verfügbarer App |
| 09:45–10:00 | Pause |
| 10:00–11:00 | Ergebnisse auswerten, Rückmeldungen zuordnen und priorisieren |
| 11:00–12:00 | Kette vervollständigen, Einschränkungen und Stand verständlich dokumentieren |
| 12:00–13:00 | Mittag |
| 13:00–14:00 | Fachlichen Demo-Beitrag mit Nachweis und Rückfall aufbauen |
| 14:00–14:15 | PE-Betriebsnachweis U5 sichten, falls bereit; sonst bisheriges Material |
| 14:15–14:30 | Pause |
| 14:30–15:00 | Eigene Probe mit Zeitmessung und kurzer Gegenprüfung |
| 15:00–15:40 | Reserve für offene Kernfälle oder klarere Darstellung |
| 15:40–16:00 | U6 an Moderation/Trainer, Dateien sichern |

Die Testblöcke sind EDB-Zeiten, keine festen Einladungen an alle AE-Personen. Der AE-Trainer bietet bei Interesse ein kurzes passendes Fenster an. Keine Antwort bedeutet nicht Zustimmung und erzeugt keine Nachholpflicht.

## 1. Gezielt ausführen statt alles gleichzeitig testen

**Mini-Input:** Gute Nachweise sind wiederholbar und begrenzt. Ein bestandener Fall an App A sagt nichts über App B; ein Referenztest belegt nur die Referenz. Eine Datei zeigt Logik/Darstellung, keinen durchgängigen Sensorbetrieb.

1. Wähle mit der Betreuung 2–3 wichtigste Fälle aus `04`, zuerst die eigene Kernkette. Bestätige Prüfobjekt, Version, Quelle und Nutzungsfenster.
2. Führe die Schritte aus, erfasse Soll/Ist, Zeitpunkt und Ergebnis. Ein zweiter EDB-Lernender prüft nach; allein zeigst du einen Fall der Betreuung.
3. Führe Ausfall-/Wiederanlaufprüfungen nur im vereinbarten Rahmen mit Eigentümer/PE durch. Die getrennte Referenz bleibt unangetastet. Übernimm keinen technischen Betrieb.
4. Wiederhole einen korrigierten Fall nur mit bekanntem neuen Stand. Der frühere Lauf bleibt erhalten. Ist eine Wiederholung nicht möglich, bleibt die Rückmeldung offen.

Wenn keine Lernenden-App angeboten wird, erledigst du diese Schritte an der Referenz oder an den vorhandenen Daten. Schreibe «fachliche Datenprüfung», falls gar keine ausführbare App verfügbar ist, und lasse App-Läufe auf «nicht ausgeführt». Du wartest nicht den ganzen Vormittag.

## 2. Rückmeldungen einordnen und begrenzen

Gehe jede Abweichung durch: Ist R1 falsch verstanden, der Datensatz anders, die API nicht verfügbar oder die Darstellung unpassend? Trage in `04` konkrete Beobachtung und Auswirkung ein. Priorisiere **Kernfall betroffen**, **kleine Abweichung** oder **Idee für später**. Frage den Empfänger, ob er den Fall nachvollziehen kann. Die Betreuung entscheidet mit ihm über den nächsten Schritt; du vergibst keine technischen Reparaturpflichten.

Ein Zukunftswunsch wie Export ist kein Defekt. Ein nicht getesteter frischer Start ist keine bestätigte Fallback-Funktion. Eine fehlende kombinierte Klimabewertung ist im vereinbarten MVP kein Fehler.

## 3. Bedarf und Ergebnis zusammenführen

Ergänze in `05` eine einzige durchgehende Kette mit echten Kennungen aus euren Dateien. Schreibe zwei Absätze: «Diesen begrenzten Nutzen können wir zeigen» und «Das bleibt offen». Verknüpfe die Aussage mit einem konkreten Nachweis aus `04`. Wenn die Quelle ein Trainingsfall war, sag das ausdrücklich.

Sichte den PE-Nachweis U5, sofern verfügbar: Was war vor dem Unterbruch sichtbar, was fiel aus, welche Daten kamen danach neu? Ein Publish ist nicht zwingend eine Datenbankzeile; verlustfreies Nachholen ist ohne Nachweis nicht behauptbar. Du übernimmst nur verstandene Aussagen in deinen Beitrag, sonst fragst du die PE-Betreuung oder lässt den Punkt offen.

## 4. Demo fertig vorbereiten

**Mini-Input:** Eine Demo ist eine belegte Geschichte, keine Liste aller Methoden. Verwende Problem → fachliche Entscheidung → konkreter Test → Nutzen/Grenze. Ein Beleg mit klarem Stand ist stärker als viele dekorative Folien.

1. Kläre mit Trainer/Moderation die eigene Slotlänge. Plane beispielhaft 2–3 Minuten fachlichen EDB-Anteil; die endgültige Dauer hängt von der Personenzahl ab.
2. Jede EDB-Person übernimmt eine fachliche Aussage und einen Nachweis, nicht bloss Begrüssung oder Folienwechsel. Allein kombinierst du sie in einem Beitrag.
3. Lege lokal einen aussagekräftigen Screenshot, Daten-/Protokollauszug oder ein vorbereitetes Video ab. Beschrifte Quelle, Stand und was es tatsächlich zeigt. Prüfe, ob es sich vom vorgesehenen Präsentationsgerät öffnen lässt.
4. Sprich den Beitrag einmal mit Zeitmessung. Lass jemanden fragen: «Woher weisst du das?» Zeige direkt den Testlauf. Kürze Wiederholungen statt neue Inhalte einzubauen.

## Ergebnis, Selbstcheck und Übergabe

- [ ] Die wichtigste Kette reicht bis zu einem tatsächlichen, klar begrenzten Nachweis; nicht ausgeführte App-Tests sind sichtbar.
- [ ] Abweichungen, Blockaden und Zukunftsideen sind getrennt; Empfänger kennen den nächsten Schritt.
- [ ] EDB-, AE- und PE-Anteile werden nicht gegenseitig als eigene Arbeit ausgegeben.
- [ ] Jede EDB-Person hat einen geprobten fachlichen Beitrag und lokal geöffnetes Ersatzmaterial.
- [ ] Kein Test oder Änderungswunsch wurde AE als neue Tag-4-Pflicht auferlegt.

**U6 bis 16:00:** Moderation oder beauftragter Trainer erhält `05-demo`, genaue Materialpfade, Sprecher, Dauer, Quelle/Stand, offene Einschränkungen und Rückfall. Empfänger öffnet mindestens einen Nachweis. EDB-Trainer erhält den gesicherten Kursstand. An [Tag 5](tag-5.md) zeigst und reflektierst du die vorbereiteten Ergebnisse; keine neue Implementierung.

## Hilfe bei Blockaden

Keine Moderation benannt? EDB-Trainer trägt eine zuständige Person ein; nicht still selbst übernehmen. Kein Live-Datenweg? Zeige Datei/Referenz ehrlich. Zu viele offene Fehler? Wähle mit Betreuung einen belegbaren Kernfall und benenne Grenzen. Keine passende AE-Testzeit? Fahre mit Referenz fort. Fehlendes Ersatzmaterial hat Vorrang vor optischem Feinschliff.
