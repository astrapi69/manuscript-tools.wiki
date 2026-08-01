# Konfiguration

manuscript-tools lässt sich über `[tool.manuscript-tools]` in der `pyproject.toml` des Buchprojekts konfigurieren. Ohne Konfiguration greifen die Defaults.

## Vollständiges Beispiel

```toml
[tool.manuscript-tools]
rules = ["max-sentence-length"]
disable = ["passive-voice-de"]
max-sentence-words = 30
flesch-target = [65, 80]
filler-words-extra = ["definitiv", "absolut", "total"]
```

## Optionen im Detail

### rules

Zusätzliche Regeln, die mit den Defaults zusammengeführt werden.

```toml
rules = ["max-sentence-length", "filler-words-de"]
```

Die angegebenen Regeln werden zur aktiven Default-Liste hinzugefügt (Union). Bereits aktive Regeln werden nicht doppelt aufgenommen. Unbekannte Regelnamen erzeugen eine Warnung.

Verfügbare Regelnamen:

| Name | Gruppe | Beschreibung |
|---|---|---|
| `no-dashes` | Core | Gedankenstriche |
| `no-invisible-chars` | Core | Unsichtbare Unicode-Zeichen |
| `no-repeated-words` | Core | Wiederholte Wörter |
| `no-double-spaces` | Core | Doppelte Leerzeichen |
| `non-german-quotes` | Core | Nicht-deutsche Anführungszeichen |
| `broken-formatting` | Core | Gebrochene Bold/Italic-Marker |
| `max-sentence-length` | Prosa | Sätze über Schwellenwert |
| `filler-words-de` | Prosa | Deutsche Füllwörter |
| `passive-voice-de` | Prosa | Passivkonstruktionen |
| `faked-dashes` | Opt-in | Gefakte Gedankenstriche (`--`, gespationierter Bindestrich) |
| `ascii-umlauts` | Opt-in | ASCII-Umlaut-Schreibweisen (`fuer`, `Uebung`), kuratierte Wortliste |

Opt-in-Regeln sind in keinem Modus automatisch aktiv — sie laufen nur, wenn sie explizit in `rules` stehen. `faked-dashes` widerspricht bewusst `no-dashes`: eine Regel verbietet Gedankenstriche, die andere verlangt korrekt gesetzte. Eine aktivieren, die andere per `disable` abschalten.

### disable

Regeln, die aus dem aktiven Set entfernt werden.

```toml
disable = ["passive-voice-de", "filler-words-de"]
```

`disable` hat immer Vorrang. Wenn eine Regel sowohl in `rules` als auch in `disable` steht, wird sie deaktiviert und eine Warnung ausgegeben:

```
CONFIG: Regel 'passive-voice-de' ist in 'rules' und 'disable' gleichzeitig
definiert. 'disable' hat Vorrang, Regel wird deaktiviert.
```

### max-sentence-words

Schwellenwert für die Regel `max-sentence-length`. Positive Ganzzahl.

```toml
max-sentence-words = 30  # Default: 40
```

Sätze mit mehr Wörtern als dem Schwellenwert werden gemeldet. Der Wert wird nur angewandt wenn `max-sentence-length` in der aktiven Regelliste ist.

### flesch-target

Zielbereich für den Flesch-DE-Lesbarkeitsindex. Liste mit zwei Werten [min, max].

```toml
flesch-target = [65, 80]
```

`ms-validate` prüft den Gesamtwert des Manuskripts gegen diesen Bereich und warnt, wenn der Score ausserhalb liegt. Ohne Konfiguration findet keine Bereichsprüfung statt.

Richtwerte nach Genre:

| Genre | Empfohlener Bereich |
|---|---|
| Kinderbuch | `[80, 100]` |
| Unterhaltungsroman | `[65, 80]` |
| Sachbuch | `[50, 65]` |
| Fachbuch | `[30, 50]` |

### filler-words-extra

Zusätzliche Füllwörter, die zur eingebauten Liste hinzugefügt werden. Die eingebaute Liste enthält ca. 30 deutsche Füllwörter.

```toml
filler-words-extra = ["definitiv", "absolut", "total", "mega"]
```

Gross-/Kleinschreibung wird ignoriert. Der Wert wird nur angewandt wenn `filler-words-de` in der aktiven Regelliste ist.

### umlaut-words-extra

Zusätzliche Wörter für die `ascii-umlauts`-Regel und `ms-umlauts`. Die Ersetzung wird aus dem gelisteten Wort abgeleitet (ae/oe/ue im Wort werden Umlaute) — nur Wörter listen, deren ae/oe/ue ausnahmslos Umlaute sind.

```toml
umlaut-words-extra = ["oekologie", "oekosystem", "traeger"]
```

Gross-/Kleinschreibung wird ignoriert. Der Wert wirkt auf die Regel `ascii-umlauts` (falls aktiv) und immer auf `ms-umlauts`.

## Auflösungslogik

Die Regelauflösung folgt einer festen Reihenfolge:

```
1. Defaults laden
   ├── ms-check:          Core-Regeln (6)
   └── ms-check --strict
       oder ms-validate:  Alle Regeln (9)

2. rules mergen
   └── Validieren → unbekannte Namen warnen → neue zur Liste hinzufügen

3. disable anwenden
   └── Validieren → Overlap mit rules warnen → aus Liste entfernen

4. Schwellenwerte anwenden
   ├── max-sentence-words → Factory erstellt konfigurierte Regel
   └── filler-words-extra → Factory erstellt erweiterte Regel

5. flesch-target speichern
   └── ms-validate prüft Gesamtscore gegen Bereich
```

## Beispielkonfigurationen

### Kinderbuch (streng, einfache Sprache)

```toml
[tool.manuscript-tools]
rules = ["max-sentence-length", "filler-words-de"]
max-sentence-words = 15
flesch-target = [75, 100]
```

### Sachbuch (moderate Prosa-Checks)

```toml
[tool.manuscript-tools]
rules = ["max-sentence-length"]
disable = ["passive-voice-de"]
max-sentence-words = 35
flesch-target = [50, 70]
```

### Roman (nur technische Checks, keine Prosa-Einschränkungen)

```toml
[tool.manuscript-tools]
disable = ["filler-words-de", "passive-voice-de", "max-sentence-length"]
flesch-target = [55, 85]
```

### Fachbuch (alles aktiv, hohe Toleranz)

```toml
[tool.manuscript-tools]
rules = ["max-sentence-length", "filler-words-de", "passive-voice-de"]
max-sentence-words = 50
flesch-target = [25, 55]
filler-words-extra = ["grundsätzlich", "prinzipiell"]
```

### Belletristik mit echten Gedankenstrichen

Gedankenstriche sind erwünscht, müssen aber korrekt gesetzt sein — `--` und ` - ` werden geflaggt:

```toml
[tool.manuscript-tools]
rules = ["faked-dashes"]
disable = ["no-dashes"]
```

Gefundene Stellen schreibt `ms-dashes` um:

```bash
poetry run ms-dashes manuscript/ --to en   # deutsche Typografie (–)
poetry run ms-dashes manuscript/ --to em   # englische Typografie (—)
```

### Legacy-ASCII-Manuskript (Umlaute nachrüsten)

Alte Texte oder Transkripte mit ASCII-Umlauten (`fuer`, `Uebung`) — Regel meldet, `ms-umlauts` ersetzt:

```toml
[tool.manuscript-tools]
rules = ["ascii-umlauts"]
umlaut-words-extra = ["oekologie", "oekosystem"]
```

```bash
poetry run ms-umlauts manuscript/ --dry-run   # Vorschau
poetry run ms-umlauts manuscript/             # ersetzen (mit Backup)
```

## Wo die Konfiguration gesucht wird

`manuscript-tools` sucht die `pyproject.toml` ab dem aktuellen Verzeichnis aufwärts bis zum Filesystem-Root. Die erste gefundene Datei mit einem `[tool.manuscript-tools]`-Abschnitt wird verwendet. Das bedeutet: die Konfiguration liegt typischerweise im Root des Buchprojekts, genau dort wo auch `pyproject.toml` für Poetry liegt.

## Fehlerbehandlung

Ungültige Werte erzeugen Warnungen auf stderr, brechen den Lauf aber nicht ab. Stattdessen wird der Default verwendet:

```
CONFIG: 'max-sentence-words' muss eine positive Ganzzahl sein, erhalten: -5. Verwende Default (40).
CONFIG: Unbekannte Regel in 'rules': 'nonexistent'. Verfügbar: filler-words-de, max-sentence-length, ...
```

---

Zurück: [Quick Start](08-Quick-Start) | [Home](Home)
