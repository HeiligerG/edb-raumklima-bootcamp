# ADR-0001: Eigenständiger fachlicher Lernweg mit versioniertem Ausgangsstand

Status: accepted
Datum: 2026-12-14

## Kontext

EDB benötigt einen anfängergerechten, kumulativen Lernweg, während AE bereits einen dichten individuellen V2-Lernweg hat und PE eine eigene Plattform erarbeitet. Frühere Unterlagen nennen teils andere Regeln und viele Methoden ohne durchgängige Ergebnisverwendung. Live-Systeme und Lernenden-Apps können zu einem EDB-Arbeitsschritt noch fehlen. Dieses Paket bearbeitet ausschliesslich das EDB-Runbook.

## Entscheidung

Die Dokumentationsarchitektur folgt einer einzigen Kette von Interview bis Demo. Tagesseiten führen die Ausführung, sechs kopierbare lokale Vorlagen enthalten die eigenen Ergebnisse und Trainer-Hinweise bleiben getrennt. MkDocs Material stellt Navigation und Suche bereit; ein neuer Dienst, Account, Deployment oder Git-Workflow für EDB ist nicht nötig.

R1 erhält als gültiger didaktischer Ausgangsstand die vorhandene einfache AE-V2-Temperaturfunktion. Feuchte bleibt sichtbar, eine kombinierte Bewertung wird keine neue Pflicht. EDB recherchiert Kontext und Grenzen und schlägt Änderungen mit Auswirkungen vor. Ein bestätigter Nachfolger muss im gemeinsamen Kursstand eindeutig bezeichnet und den Betroffenen vor Verwendung übergeben sein.

Fachliche Testvorbereitung ist mit Datei/Papier möglich. Referenzprüfung und tatsächliche Lernenden-App-Prüfung erhalten getrennte Objekt-/Standangaben. Übergaben werden in vorhandene Bedarfspunkte eingebettet; AE behält Einzelarbeit und den frei gestaltbaren Tag 4.

## Konsequenzen

Eine technische Verzögerung blockiert nicht den fachlichen Lernweg. Die geringe Werkzeuglast unterstützt Anfänger; Versionen und Pfade müssen dafür bewusst gepflegt werden. Eine Referenzprüfung ersetzt keine Lernenden-Abnahme und ein Doku-Build keine Generalprobe. Die Kursverantwortung bestätigt lokal Ablage, Betreuung, Interviewpartner, Referenz und Demo-Plan. Widersprüche in anderen Repositories werden sichtbar gemacht und separat behoben, nicht in diesem Paket still überschrieben.
