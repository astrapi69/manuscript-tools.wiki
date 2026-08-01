# Verwendung

Alle Kommandos folgen dem gleichen Muster:

```bash
poetry run <kommando> [pfad] [--include GLOB] [--exclude GLOB]
```

Oder ueber das Makefile:

```bash
make <target> [MANUSCRIPT=pfad] [INCLUDE=pattern] [EXCLUDE=pattern]
```

Standard-Pfad ist immer `manuscript/`, Standard-Include ist `**/*.md`.

## ms-check - Style-Validierung

Prueft Manuskript-Dateien gegen definierte Regeln. Zwei Modi:

### Standardmodus (Core-Regeln)

```bash
make check
```

Prueft auf technische Probleme, die in jedem Text Fehler sind:

| Regel | Prueft auf |
|---|---|
| `no-dashes` | En-Dashes und Em-Dashes (Unicode U+2013, U+2014) |
| `no-invisible-chars` | Zero-Width-Spaces, BOM, Bidi-Controls |
| `no-repeated-words` | Doppelte Woerter ("der der", "und und") |
| `no-double-spaces` | Mehrfache Leerzeichen innerhalb einer Zeile |
| `non-german-quotes` | Nicht-deutsche Anführungszeichen (gerade, englische) |
| `broken-formatting` | Gebrochene Bold/Italic-Marker (Eclipse-Formatter) |

### Strict-Modus (Core + Prosa-Regeln)

```bash
make check-strict
# oder
poetry run ms-check manuscript/ --strict
```

Aktiviert zusaetzlich Regeln fuer Prosaqualitaet. Diese sind beratend, nicht jeder Treffer ist ein Fehler:

| Regel | Prueft auf |
|---|---|
| `max-sentence-length` | Saetze mit mehr als 40 Woertern |
| `filler-words-de` | Deutsche Fuellwoerter (eigentlich, irgendwie, quasi, halt, sozusagen, ...) |
| `passive-voice-de` | Passivkonstruktionen inkl. inseparabler Praefixe (wird gelesen, wurde behoben, ist versandt worden) |

### Opt-in-Regeln

Manche Regeln sind bewusst in keinem Modus automatisch aktiv und werden ueber die Konfiguration zugeschaltet:

| Regel | Prueft auf |
|---|---|
| `faked-dashes` | `--` und gespationierte Bindestriche (` - `) als Gedankenstrich-Ersatz |
| `ascii-umlauts` | ASCII-Umlaut-Schreibweisen (`fuer`, `Uebung`) aus kuratierter Wortliste |

```toml
[tool.manuscript-tools]
rules = ["faked-dashes", "ascii-umlauts"]
disable = ["no-dashes"]
```

`faked-dashes` widerspricht `no-dashes` bewusst: eine Regel verbietet Gedankenstriche im Korpus, die andere verlangt korrekt gesetzte. Eine aktivieren, die andere deaktivieren.

Beispiel-Ausgabe:

```
FAIL: manuscript/kapitel-02.md:12 [faked-dashes] Gefälschter Gedankenstrich gefunden ("--", " - "); ein echter Gedankenstrich wird als — geschrieben
FAIL: manuscript/kapitel-02.md:31 [ascii-umlauts] ASCII-Umlaut gefunden: "fuer" (gemeint: "für")
```

Die Funde beheben `ms-dashes` und `ms-umlauts` (siehe unten).

### Beispiele

```bash
# Ganzes Manuskript pruefen (Core)
make check

# Strenge Pruefung (Core + Prosa)
make check-strict

# Einzelne Datei
poetry run ms-check kapitel-03.md

# Bestimmtes Verzeichnis, Entwuerfe ausschliessen
make check MANUSCRIPT=buch/ EXCLUDE="entwuerfe/*"

# Streng + gefiltert
poetry run ms-check buch/ --strict --exclude 'entwuerfe/*'
```

### Ausgabe

```
OK: manuscript/kapitel-01.md (3412 Woerter)
FAIL: manuscript/kapitel-02.md:17 [no-dashes] Gedankenstrich (en/em-dash) gefunden
FAIL: manuscript/kapitel-02.md:23 [no-invisible-chars] Unsichtbare Unicode-Zeichen gefunden: U+200B ZERO WIDTH SPACE
FAIL: manuscript/kapitel-02.md:42 [no-repeated-words] Wiederholtes Wort: 'der'
FAIL: manuscript/kapitel-02.md:89 [filler-words-de] Fuellwort: 'eigentlich'
OK: manuscript/kapitel-03.md (2891 Woerter)
------------------------------------------------------------
Dateien: 3, Woerter: 9194
Status: FEHLER (1 Dateien, 4 Verstoss(e))
```

Exit-Code 1 bei Verstoessen, 0 wenn alles sauber ist.

## ms-sanitize - Textbereinigung

Repariert und normalisiert den Text in Markdown-Dateien:

- Mojibake-Reparatur (via ftfy)
- Unicode-Normalisierung (NFKC)
- Ersetzung von No-Break-Spaces, Soft Hyphens, Line Separators
- Entfernung von Zero-Width-Zeichen, BOM, Bidi-Controls
- Entfernung von Control Characters (ausser Tab und Newline)
- Normalisierung von Zeilenenden auf `\n`
- Sicherstellung eines abschliessenden Newline

### Modi

```bash
# Vorschau: zeigt was geaendert wuerde, schreibt nichts
make sanitize-dry

# Mit Backup: erstellt .bak-Dateien vor dem Schreiben
make sanitize-backup

# In-Place: aendert Dateien direkt
make sanitize
```

### Backup-Dateien aufraeumen

```bash
make clean-bak
```

## ms-quotes - Deutsche Anführungszeichen

Konvertiert gerade ASCII-Quotes ("), englische typografische ("\u201c \u201d") und einfache (\u2018 \u2019) Anführungszeichen in deutsche Typografie:

- Doppelt: \u201e \u201c (U+201E / U+201C)
- Einfach: \u201a \u2018 (U+201A / U+2018)

```bash
# Vorschau
poetry run ms-quotes manuscript/ --dry-run

# Korrigieren (mit Backup)
poetry run ms-quotes manuscript/

# Ohne Backup
poetry run ms-quotes manuscript/ --no-backup
```

Geschützte Bereiche (YAML-Frontmatter, Code-Blöcke, Inline-Code, HTML-Attribute) werden nicht angefasst. Asymmetrische Anführungszeichen erzeugen eine Warnung statt einer Korrektur.

`ms-check` warnt über `non-german-quotes`, `ms-quotes` behebt das Problem.

## ms-dashes - Gedankenstriche normalisieren

Ersetzt gefakte Gedankenstriche — `--` zwischen Woertern und gespationierte Bindestriche (` - `) — durch einen echten Strich. `--to` ist Pflicht, weil es keinen korrekten Default gibt: englische Typografie will den Em-Dash (—), deutsche den Halbgeviertstrich (–).

```markdown
# Vorher
Er kam -- wie immer -- viel zu spaet.
Das Wetter - so schien es - wurde besser.
Seiten 12 - 15 behandeln das Thema.
[![CC BY-SA](https://img.shields.io/badge/CC--BY--SA--4.0-blue)](LICENSE)

# Nachher (--to en)
Er kam – wie immer – viel zu spaet.
Das Wetter – so schien es – wurde besser.
Seiten 12 - 15 behandeln das Thema.
[![CC BY-SA](https://img.shields.io/badge/CC--BY--SA--4.0-blue)](LICENSE)
```

Zahlenbereiche (`12 - 15`) bleiben unangetastet, ebenso Code-Blöcke, Inline-Code, Listen-Marker, Tabellen, horizontale Linien, Frontmatter, CLI-Flags wie `--dry-run` und URLs — Link-Targets `](...)`, `<...>`-Autolinks und nackte http(s)-URLs. Badge-Slugs wie `CC--BY--SA--4.0` enthalten legitime Doppel-Bindestriche (shields.io-Escaping) und werden weder gemeldet noch umgeschrieben.

```bash
# Vorschau
poetry run ms-dashes manuscript/ --to en --dry-run

# Deutsche Typografie: Halbgeviertstrich (–)
poetry run ms-dashes manuscript/ --to en

# Englische Typografie: Em-Dash (—)
poetry run ms-dashes manuscript/ --to em

# Ohne Backup
poetry run ms-dashes manuscript/ --to en --no-backup
```

### Ausgabe

```
FIXED: manuscript/kapitel-02.md (4 Ersetzung(en))
------------------------------------------------------------
Dateien: 1, Korrigiert: 1, Ersetzungen: 4
```

Die Opt-in-Regel `faked-dashes` warnt, `ms-dashes` behebt das Problem.

## ms-umlauts - ASCII-Umlaute ersetzen

Ersetzt ASCII-Umlaut-Schreibweisen (`fuer`, `Uebung`, `zurueck`) durch echte Umlaute. Bewusst kein Pattern, sondern eine kuratierte Wortliste: Deutsch ist voller legitimer ae/oe/ue-Folgen — Diphthong plus e („Frauen", „Feuer", „neue"), Namen („Goethe", „Michael"), Lehnwörter („Aerobic", „Poesie"). Ein Substring-Muster zerstörte im Test 17 von 21 Beispielwörtern. Es werden nur geprüfte ganze Wörter angefasst — null False Positives per Konstruktion.

```markdown
# Vorher
Das waere natuerlich schoen fuer alle.
Goethe traf die Frauen beim Feuer.

# Nachher
Das wäre natürlich schön für alle.
Goethe traf die Frauen beim Feuer.
```

Groß-/Kleinschreibung bleibt erhalten (`fuer`/`Fuer`/`FUER` wird `für`/`Für`/`FÜR`). Code-Blöcke, Inline-Code, Link-Targets und URLs werden nicht angefasst — ein Bezeichner `fuer_alle` behält seine ASCII-Schreibweise.

```bash
# Vorschau
poetry run ms-umlauts manuscript/ --dry-run

# Ersetzen (mit Backup)
poetry run ms-umlauts manuscript/

# Ohne Backup
poetry run ms-umlauts manuscript/ --no-backup
```

Die Wortliste ist projektspezifisch erweiterbar — die Ersetzung wird aus dem gelisteten Wort abgeleitet:

```toml
[tool.manuscript-tools]
umlaut-words-extra = ["oekologie", "oekosystem"]
```

`ss` zu `ß` ist bewusst nicht implementiert: kontextabhängige Regeln (Masse vs. Maße), Konflikt mit Schweizer Rechtschreibung. Ein falsches ß beschädigt den Text mehr als ein fehlendes.

### Bekannte Grenzen (dokumentiertes Design)

Das Tool ist High-Precision / Low-Recall: null False Positives, dafür bewusst unvollständige Abdeckung. Alle Grenzen sind als Tests in `tests/test_umlauts.py` festgeschrieben:

- **Ungelistete Wörter und Komposita bleiben stehen** — "kaefig" ist gelistet, "Vogelkaefig" nicht (Wortgrenzen-Match greift nicht im Kompositum). Lösung: `umlaut-words-extra` erweitern.
- **ss-Wörter fehlen absichtlich in der Liste** — "aeusserst" würde zu "äusserst" statt "äußerst"; halbe Korrektur wäre schlimmer als keine.
- **Am Zeilenende getrennte Wörter** (`Ue-` + Zeilenumbruch + `bertragung`) werden nicht erkannt — zeilenbasierter Scan, Zusammenfügen wäre Pre-Processing.
- **Schweizer Amtsschreibweise** ("Mueller", "Zuerich") ist rechtlich gültig — darum enthält die Kern-Liste keine Eigennamen. Wer sie per `umlaut-words-extra` ergänzt, übernimmt diese Entscheidung selbst.

Die Opt-in-Regel `ascii-umlauts` warnt, `ms-umlauts` behebt das Problem.

## ms-format - Gebrochene Formatierung

Erkennt und repariert Bold/Italic-Marker, die durch Code-Formatter (z.B. Eclipse) über Zeilengrenzen gebrochen wurden:

```markdown
# Vorher (Eclipse hat umgebrochen)
Das ist ein **
wichtiger** Absatz.

# Nachher
Das ist ein **wichtiger** Absatz.
```

```bash
# Vorschau
poetry run ms-format manuscript/ --dry-run

# Korrigieren (mit Backup)
poetry run ms-format manuscript/

# Ohne Backup
poetry run ms-format manuscript/ --no-backup
```

Geschützte Bereiche (Frontmatter, Code-Blöcke) und Listen-Marker werden nicht angefasst.

`ms-check` warnt über `broken-formatting`, `ms-format` behebt das Problem.

## ms-metrics - Textmetriken und Lesbarkeit

Zaehlt Woerter, Saetze und berechnet Lesbarkeitsmetriken pro Datei.

```bash
make metrics
```

### Ausgabe

```
kapitel-01.md                     3,412 Woerter    187 Saetze  Flesch: 68.3 (Mittel)
kapitel-02.md                     2,891 Woerter    154 Saetze  Flesch: 72.1 (Leicht)
kapitel-03.md                     2,891 Woerter    148 Saetze  Flesch: 55.7 (Mittelschwer)
------------------------------------------------------------
Gesamt                            9,194 Woerter    489 Saetze     489 Zeilen

Lesbarkeitsanalyse (gesamt):
  Flesch-DE:                  64.2 (Mittel)
  Durchschn. Satzlaenge:      18.8 Woerter
  Durchschn. Silben/Wort:     1.72
```

### Flesch-DE Skala

Der Flesch-Lesbarkeitsindex nach Amstad (1978), angepasst fuer deutsche Texte:

| Score | Bewertung | Typische Verwendung |
|---|---|---|
| 80-100 | Sehr leicht | Kinderbuch, einfache Sprache |
| 70-80 | Leicht | Unterhaltungsliteratur |
| 60-70 | Mittel | Belletristik, Sachbuch |
| 50-60 | Mittelschwer | Qualitaetsjournalismus |
| 30-50 | Schwer | Fachliteratur |
| 0-30 | Sehr schwer | Akademisch, juristisch |

Die Wortzaehlung nutzt Regex-Word-Boundaries statt `str.split()`. Markdown-Syntax wie `#`, `**`, `>` wird nicht mitgezaehlt. Die Silbenzaehlung erkennt deutsche Diphthonge (ei, au, eu, ie, ...).

## ms-validate - Vollstaendige Validierungs-Pipeline

Fuehrt alle fünf Phasen in einem Lauf aus:

1. Sanitize-Check (Dry-Run oder mit `--fix`)
2. Anführungszeichen-Check (Dry-Run oder mit `--fix`)
3. Formatierungs-Check (Dry-Run oder mit `--fix`)
4. Style-Check (alle Regeln, also Core + Prosa)
5. Lesbarkeitsreport

```bash
# Standard: Sanitize als Dry-Run, nur Bericht
make validate

# Mit automatischer Bereinigung (erstellt Backups)
make validate-fix
```

### Ausgabe

```
============================================================
PHASE 1: Sanitize
============================================================
  MUSS BEREINIGT WERDEN: manuscript/kapitel-02.md
  1 Datei(en) benoetigen Bereinigung.
  Tipp: --fix zum automatischen Bereinigen verwenden.

============================================================
PHASE 2: Anführungszeichen
============================================================
  MUSS KORRIGIERT WERDEN: manuscript/kapitel-02.md (3 Ersetzung(en))
  1 Datei(en) mit nicht-deutschen Anführungszeichen.
  Tipp: --fix oder ms-quotes zum Korrigieren verwenden.

============================================================
PHASE 3: Formatierung (Bold/Italic)
============================================================
  Keine gebrochenen Formatierungen.

============================================================
PHASE 4: Style-Check (alle Regeln)
============================================================
  OK: manuscript/kapitel-01.md
  FAIL: manuscript/kapitel-02.md:17 [no-dashes] Gedankenstrich (en/em-dash) gefunden
  FAIL: manuscript/kapitel-02.md:89 [filler-words-de] Fuellwort: 'eigentlich'
  FAIL: manuscript/kapitel-02.md:112 [passive-voice-de] Passivkonstruktion: 'wird ... gelesen'
  3 Verstoss(e) gefunden.

============================================================
PHASE 5: Lesbarkeit
============================================================
  kapitel-01.md                 3,412 W   187 S  Flesch 68.3 (Mittel)
  kapitel-02.md                 2,891 W   154 S  Flesch 72.1 (Leicht)
    Laengster Satz: 47 Woerter (Zeile 203)

  Gesamt: 6,303 Woerter, Flesch-DE 69.8 (Mittel)

============================================================
ERGEBNIS: Probleme gefunden. Siehe Details oben.
```

`ms-validate` ist der empfohlene Einstiegspunkt fuer Pre-Push-Checks und CI-Pipelines.

Alle Kommandos respektieren die Projekt-Konfiguration aus `[tool.manuscript-tools]` in der `pyproject.toml`. Damit lassen sich Regeln, Schwellenwerte und Fuellwortlisten pro Projekt anpassen. Siehe [Konfiguration](09-Konfiguration).

---

Zurueck: [Installation](01-Installation-und-Setup) | Weiter: [Eigene Regeln](03-Eigene-Regeln)
