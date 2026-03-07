# Eigene Regeln schreiben

Der Checker ist bewusst erweiterbar gebaut. Eine Regel ist jedes Callable mit folgender Signatur:

```python
def rule_name(text: str, path: Path) -> list[StyleViolation]
```

Keine Basisklasse, kein Interface, kein Decorator. Einfach eine Funktion.

## Aufbau einer Regel

```python
from pathlib import Path
from manuscript_tools.models import StyleViolation


def rule_no_todos(text: str, path: Path) -> list[StyleViolation]:
    """Findet TODO-Kommentare im Text."""
    violations: list[StyleViolation] = []
    for lineno, line in enumerate(text.splitlines(), start=1):
        if "TODO" in line:
            violations.append(
                StyleViolation(
                    file=path,
                    rule="no-todos",
                    message="TODO gefunden",
                    line=lineno,
                )
            )
    return violations
```

Jede `StyleViolation` hat vier Felder:

| Feld | Typ | Beschreibung |
|---|---|---|
| `file` | `Path` | Dateipfad (wird vom Checker uebergeben) |
| `rule` | `str` | Eindeutiger Regelname fuer die Ausgabe |
| `message` | `str` | Menschenlesbare Beschreibung |
| `line` | `int \| None` | Zeilennummer (optional) |

## Regel verwenden

### Programmatisch

```python
from pathlib import Path
from manuscript_tools.checker import check_file

report = check_file(
    Path("kapitel-01.md"),
    rules=[rule_no_todos],
)

for v in report.violations:
    print(f"{v.file}:{v.line} [{v.rule}] {v.message}")
```

### Mit den Standardregeln kombiniert

Es gibt drei vordefinierte Regelgruppen:

| Gruppe | Inhalt |
|---|---|
| `CORE_RULES` | no-dashes, no-invisible-chars, no-repeated-words, no-double-spaces |
| `PROSE_RULES_DE` | max-sentence-length, filler-words-de, passive-voice-de |
| `ALL_RULES_DE` | Core + Prosa (identisch mit `--strict`) |
| `DEFAULT_RULES` | Identisch mit CORE_RULES |

```python
from manuscript_tools.checker import check_file, CORE_RULES, ALL_RULES_DE

# Eigene Regel zu Core hinzufuegen
my_rules = [*CORE_RULES, rule_no_todos]
report = check_file(Path("kapitel-01.md"), rules=my_rules)

# Eigene Regel zum vollen Regelset hinzufuegen
strict_plus = [*ALL_RULES_DE, rule_no_todos]
report = check_file(Path("kapitel-01.md"), rules=strict_plus)
```

### Mehrere Dateien

```python
from manuscript_tools.checker import check_files
from manuscript_tools.io import resolve_files

files = resolve_files(Path("manuscript"), include="**/*.md")
reports = check_files(files, rules=my_rules)

for report in reports:
    if not report.ok:
        for v in report.violations:
            print(f"{v.file}:{v.line} [{v.rule}] {v.message}")
```

## Weitere Beispiele

Die folgenden Regeln sind nicht eingebaut und dienen als Vorlage fuer eigene Erweiterungen. Regeln fuer doppelte Leerzeichen, wiederholte Woerter, Satzlaenge, Fuellwoerter und Passiv sind bereits integriert (siehe [Verwendung](02-Verwendung.md)).

### Maximale Zeilenlaenge

```python
def rule_max_line_length(text: str, path: Path) -> list[StyleViolation]:
    max_len = 120
    return [
        StyleViolation(
            file=path,
            rule="max-line-length",
            message=f"Zeile hat {len(line)} Zeichen (max {max_len})",
            line=lineno,
        )
        for lineno, line in enumerate(text.splitlines(), start=1)
        if len(line) > max_len
    ]
```

### Fehlende Leerzeile nach Ueberschrift

```python
def rule_blank_after_heading(text: str, path: Path) -> list[StyleViolation]:
    """Markdown-Ueberschriften brauchen eine Leerzeile danach."""
    violations: list[StyleViolation] = []
    lines = text.splitlines()
    for i, line in enumerate(lines):
        if line.startswith("#") and i + 1 < len(lines):
            next_line = lines[i + 1].strip()
            if next_line:  # nicht leer
                violations.append(
                    StyleViolation(
                        file=path,
                        rule="blank-after-heading",
                        message="Keine Leerzeile nach Ueberschrift",
                        line=i + 1,
                    )
                )
    return violations
```

### Verbotene Woerter (projektspezifisch)

```python
def make_rule_forbidden_words(
    words: set[str],
    rule_name: str = "forbidden-words",
) -> StyleRule:
    """Factory: erstellt eine Regel fuer projektspezifische Wortsperren."""
    import re
    pattern = re.compile(
        r"\b(" + "|".join(re.escape(w) for w in sorted(words)) + r")\b",
        re.IGNORECASE,
    )

    def _rule(text: str, path: Path) -> list[StyleViolation]:
        return [
            StyleViolation(
                file=path,
                rule=rule_name,
                message=f"Verbotenes Wort: '{m.group(1)}'",
                line=lineno,
            )
            for lineno, line in enumerate(text.splitlines(), start=1)
            for m in pattern.finditer(line)
        ]

    return _rule

# Verwendung:
rule_no_brand_names = make_rule_forbidden_words(
    {"Google", "Facebook", "Amazon"},
    rule_name="no-brand-names",
)
```

## Regeln testen

Regeln sind pure Functions, kein Dateisystem noetig:

```python
def test_rule_no_todos_finds_todo() -> None:
    text = "Zeile eins\nTODO: das hier fixen\nZeile drei\n"
    violations = rule_no_todos(text, Path("test.md"))
    assert len(violations) == 1
    assert violations[0].line == 2
    assert violations[0].rule == "no-todos"


def test_rule_no_todos_clean() -> None:
    text = "Alles erledigt.\n"
    violations = rule_no_todos(text, Path("test.md"))
    assert len(violations) == 0
```

---

Zurueck: [Verwendung](02-Verwendung) | Weiter: [Integration](04-Integration)
