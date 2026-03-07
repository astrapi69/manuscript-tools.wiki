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

```python
from manuscript_tools.checker import check_file, DEFAULT_RULES

my_rules = [*DEFAULT_RULES, rule_no_todos]
report = check_file(Path("kapitel-01.md"), rules=my_rules)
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

### Doppelte Leerzeichen

```python
import re

_DOUBLE_SPACE = re.compile(r"(?<!\n) {2,}(?!\n)")

def rule_no_double_spaces(text: str, path: Path) -> list[StyleViolation]:
    return [
        StyleViolation(
            file=path,
            rule="no-double-spaces",
            message="Doppelte Leerzeichen gefunden",
            line=lineno,
        )
        for lineno, line in enumerate(text.splitlines(), start=1)
        if _DOUBLE_SPACE.search(line)
    ]
```

### Wiederholte Woerter ("der der", "und und")

```python
import re

_REPEATED_WORD = re.compile(r"\b(\w+)\s+\1\b", re.IGNORECASE | re.UNICODE)

def rule_no_repeated_words(text: str, path: Path) -> list[StyleViolation]:
    return [
        StyleViolation(
            file=path,
            rule="no-repeated-words",
            message=f"Wiederholtes Wort: '{m.group(1)}'",
            line=lineno,
        )
        for lineno, line in enumerate(text.splitlines(), start=1)
        for m in _REPEATED_WORD.finditer(line)
    ]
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

Zurueck: [Verwendung](02-Verwendung.md) | Weiter: [Integration](04-Integration.md)
