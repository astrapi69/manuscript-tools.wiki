# Installation und Setup

## Voraussetzungen

- Python 3.11 oder hoeher
- Poetry (Dependency Management)
- Git

Falls Poetry noch nicht installiert ist:

```bash
curl -sSL https://install.python-poetry.org | python3 -
```

Oder via SDKMAN! (falls im Stack vorhanden):

```bash
# Poetry laeuft ueber pip, nicht SDKMAN!, aber Python selbst kann darueber verwaltet werden
sdk install python 3.12.0
```

## Projekt klonen und installieren

```bash
git clone https://github.com/dein-user/manuscript-tools.git
cd manuscript-tools
make install
```

Das installiert alle Runtime-Dependencies (aktuell nur `ftfy`).

## Dev-Dependencies mitinstallieren

```bash
make install-dev
```

Installiert zusaetzlich `pytest` und `ruff` fuer Tests und Linting.

## Git-Hooks aktivieren

```bash
make git-setup
```

Aktiviert den Conventional-Commits-Hook und das Commit-Message-Template. Ab diesem Zeitpunkt wird jede Commit-Message beim `git commit` automatisch validiert.

## Pruefen ob alles funktioniert

```bash
make test
```

Erwartet: 22 Tests bestanden, keine Fehler.

## Projektstruktur nach der Installation

```
manuscript-tools/
├── src/manuscript_tools/    # Library-Code
│   ├── models.py            # Datenklassen
│   ├── io.py                # Datei-Discovery
│   ├── checker.py           # Style-Validierung
│   ├── sanitizer.py         # Textbereinigung
│   ├── metrics.py           # Wortzaehlung
│   └── cli.py               # CLI-Einstiegspunkte
├── tests/                   # Testsuites
├── .githooks/               # Commit-Message-Validierung
├── .gitmessage              # Commit-Template
├── Makefile                 # Task-Runner
├── pyproject.toml           # Poetry-Konfiguration
├── LICENSE                  # BSD 3-Clause
├── README.md                # Englisch
└── README.de.md             # Deutsch
```

---

Weiter: [Verwendung](02-Verwendung.md)
