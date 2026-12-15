# EDB Raumklima-Bootcamp

Das aktuelle Runbook beginnt in [docs/index.md](docs/index.md). Es führt in fünf Tagen vom Interview über Anforderungen und Tests bis zum fachlichen Demo-Beitrag. Lernende benötigen weder Git noch eine eigene Python-Installation.

## Dokumentation bauen

Für die Pflege: Python 3.12 und eine virtuelle Umgebung verwenden. Die Build-Abhängigkeiten MkDocs 1.6.1 und MkDocs Material 9.6.14 werden mit den folgenden Befehlen direkt in festgelegten Versionen installiert; eine zusätzliche Requirements-Datei ist nicht nötig:

```bash
python3 -m venv /tmp/edb-docs-venv
/tmp/edb-docs-venv/bin/python -m pip install "mkdocs==1.6.1" "mkdocs-material==9.6.14"
/tmp/edb-docs-venv/bin/python -m mkdocs build --strict --site-dir /tmp/edb-docs-site
```

Die Befehle im Repository-Root ausführen. Das Ausgabeziel liegt absichtlich ausserhalb des Repos, damit keine generierte Website versioniert wird. Für eine Vorschau kann dieselbe Umgebung `python -m mkdocs serve` ausführen. Externe Quellen müssen zusätzlich geprüft werden; der Build ist keine Hardware-, API- oder Unterrichts-Generalprobe.

## Geltung

`docs/` ist die aktuelle Dokumentation. `informations/` bleibt unverändertes historisches Quellenmaterial, nicht der neue Stundenplan.

## Automatische Prüfung und Veröffentlichung

Der Workflow [`.github/workflows/docs.yml`](.github/workflows/docs.yml) prüft Pull Requests gegen `master` mit `mkdocs build --strict`. Pushes auf `master` bauen und veröffentlichen die Dokumentation auf GitHub Pages. Ein manueller Lauf baut auch andere Branches, veröffentlicht aber ausschliesslich `master`. Pull Requests erhalten keine Deployment-Berechtigungen.

Vor der ersten Veröffentlichung unter **Settings → Pages → Build and deployment → Source** «GitHub Actions» auswählen. Die tatsächliche Website-Adresse zeigt der erfolgreiche Deployment-Lauf an; sie wird vor diesem Nachweis nicht als bereits verfügbar vorausgesetzt.
