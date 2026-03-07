# Publishing auf PyPI

Dieser Guide beschreibt den vollstaendigen Ablauf vom lokalen Projekt bis zum oeffentlichen Paket auf pypi.org.

## Voraussetzungen

- Account auf [pypi.org](https://pypi.org)
- Optional: Account auf [test.pypi.org](https://test.pypi.org) (empfohlen fuer den ersten Durchlauf)
- Poetry installiert und Projekt laeuft lokal (`make test` bestanden)

## Schritt 1: API-Token generieren

Auf pypi.org einloggen, dann: Account Settings, API Tokens, "Add API token".

- Name: z.B. `manuscript-tools-publish`
- Scope: Beim ersten Mal "Entire account", danach auf das Projekt einschraenken

Token kopieren (beginnt mit `pypi-`). Wird nur einmal angezeigt.

## Schritt 2: Token bei Poetry hinterlegen

```bash
poetry config pypi-token.pypi pypi-DEIN_TOKEN_HIER
```

Der Token wird in der Poetry-Konfiguration gespeichert, nicht im Projekt. Er landet also nicht im Git-Repository.

## Schritt 3: Version pruefen

Die Version steht in `pyproject.toml` und `src/manuscript_tools/__init__.py`. Beide muessen uebereinstimmen.

```bash
grep version pyproject.toml
grep __version__ src/manuscript_tools/__init__.py
```

Version erhoehen:

```bash
poetry version patch   # 0.1.0 -> 0.1.1
poetry version minor   # 0.1.0 -> 0.2.0
poetry version major   # 0.1.0 -> 1.0.0
```

Danach `__init__.py` manuell anpassen (oder per Skript automatisieren).

## Schritt 4: Bauen

```bash
make build
```

Erzeugt unter `dist/`:

```
dist/
├── manuscript_tools-0.1.0.tar.gz    # sdist
└── manuscript_tools-0.1.0-py3-none-any.whl  # wheel
```

## Schritt 5: Testen auf TestPyPI (empfohlen)

TestPyPI ist eine separate Instanz zum Ausprobieren. Eigener Account noetig.

```bash
# TestPyPI-Repository registrieren
poetry config repositories.testpypi https://test.pypi.org/legacy/
poetry config pypi-token.testpypi pypi-DEIN_TEST_TOKEN

# Publizieren
poetry publish -r testpypi
```

Testen ob die Installation funktioniert:

```bash
pip install --index-url https://test.pypi.org/simple/ manuscript-tools
```

## Schritt 6: Auf PyPI publizieren

```bash
poetry publish
```

Das wars. Das Paket ist ab sofort unter [pypi.org/project/manuscript-tools](https://pypi.org/project/manuscript-tools) verfuegbar und mit `pip install manuscript-tools` installierbar.

## Vollstaendiger Release-Workflow

Zusammengefasst als Checkliste:

```bash
# 1. Sicherstellen dass alles sauber ist
make ci

# 2. Version erhoehen
poetry version patch
# __init__.py manuell anpassen

# 3. Commit und Tag
git add -A
git commit -m "chore: bump version to $(poetry version -s)"
git tag -a "v$(poetry version -s)" -m "v$(poetry version -s)"

# 4. Push
git push origin main --tags

# 5. Bauen und publizieren
make build
poetry publish
```

## Haeufige Probleme

**"File already exists"**: PyPI akzeptiert keine Version, die bereits existiert. Loesung: Version erhoehen, auch fuer Korrekturen.

**"Invalid API token"**: Token ist abgelaufen oder falsch kopiert. Neues Token generieren und mit `poetry config pypi-token.pypi` erneut setzen.

**"Name already taken"**: Ein anderer Nutzer besitzt den Paketnamen. Den Paketnamen in `pyproject.toml` unter `[tool.poetry] name` aendern. In diesem Fall ist `manuscript-tools` bereits reserviert und dir zugeordnet, also kein Problem.

---

Zurueck: [Integration](04-Integration.md) | Weiter: [Entwicklung und CI](06-Entwicklung-und-CI.md)
