# Verwendung

Alle drei Kommandos folgen dem gleichen Muster:

```bash
poetry run <kommando> [pfad] [--include GLOB] [--exclude GLOB]
```

Oder ueber das Makefile:

```bash
make <target> [MANUSCRIPT=pfad] [INCLUDE=pattern] [EXCLUDE=pattern]
```

Standard-Pfad ist immer `manuscript/`, Standard-Include ist `**/*.md`.

## ms-check - Style-Validierung

Prueft Manuskript-Dateien gegen definierte Regeln. Aktuell eingebaut:

| Regel | Prueft auf |
|---|---|
| `no-dashes` | En-Dashes und Em-Dashes (Unicode U+2013, U+2014) |
| `no-invisible-chars` | Zero-Width-Spaces, BOM, Bidi-Controls |

### Beispiele

```bash
# Ganzes Manuskript pruefen
make check

# Einzelne Datei
poetry run ms-check kapitel-03.md

# Bestimmtes Verzeichnis, Entwuerfe ausschliessen
make check MANUSCRIPT=buch/ EXCLUDE="entwuerfe/*"
```

### Ausgabe

```
OK: manuscript/kapitel-01.md (3412 Woerter)
FAIL: manuscript/kapitel-02.md:17 [no-dashes] Gedankenstrich (en/em-dash) gefunden
FAIL: manuscript/kapitel-02.md:42 [no-dashes] Gedankenstrich (en/em-dash) gefunden
OK: manuscript/kapitel-03.md (2891 Woerter)
----------------------------------------
Dateien: 3, Woerter: 9194
Status: FEHLER (1 Dateien, 2 Verstoss(e))
```

Exit-Code 1 bei Verstoessen, 0 wenn alles sauber ist. Damit laesst sich der Check direkt in CI-Pipelines oder Pre-Commit-Hooks einbinden.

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

### Ausgabe

```
CLEANED: manuscript/kapitel-02.md
OK: manuscript/kapitel-01.md
OK: manuscript/kapitel-03.md
----------------------------------------
Gesehen: 3, Bereinigt: 1, Fehler: 0
```

### Backup-Dateien aufraeumen

```bash
make clean-bak
```

## ms-metrics - Textmetriken

Zaehlt Woerter, Zeilen und Zeichen pro Datei.

```bash
make metrics
```

### Ausgabe

```
kapitel-01.md                     3,412 Woerter     187 Zeilen
kapitel-02.md                     2,891 Woerter     154 Zeilen
kapitel-03.md                     2,891 Woerter     148 Zeilen
----------------------------------------
Gesamt                            9,194 Woerter     489 Zeilen      55,312 Zeichen
```

Die Wortzaehlung nutzt Regex-Word-Boundaries statt `str.split()`. Markdown-Syntax wie `#`, `**`, `>` wird nicht mitgezaehlt.

## Kombinierte Validierung

```bash
make validate
```

Fuehrt `sanitize-dry` und `check` hintereinander aus. Sinnvoll als Pre-Push-Check:

```bash
# In .git/hooks/pre-push oder CI
make validate
```

---

Zurueck: [Installation](01-Installation-und-Setup.md) | Weiter: [Eigene Regeln](03-Eigene-Regeln.md)
