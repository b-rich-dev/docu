---
# Copilot-Anweisungen: Python 3.12 Basics
# Kopiere diesen Block in: .github/copilot-instructions.md
# oder in: .vscode/<name>.instructions.md (mit applyTo-Frontmatter)
# Version: Python 3.12 · Stand: März 2026
---

## Python 3.12 – Regeln & Konventionen

### Allgemein
- Python-Version: 3.12 – moderne Features aktiv nutzen (Match/Case, TypeVarTuple, f-Strings, `tomllib`)
- Folge PEP 8 für Code-Stil (automatisch durch `ruff` oder `black` formatieren lassen)
- Zeilenlänge: 88 Zeichen (Black-Standard) oder 100 Zeichen (Projektabsprache)
- Einrückung: 4 Leerzeichen – keine Tabs

### Variablen & Syntax
- Keine globalen Variablen außer Konstanten (GROSSBUCHSTABEN mit Unterstrichen)
- Verwende f-Strings für Stringformatierung: `f"Hallo {name}"` – kein `.format()` oder `%`
- Verwende `_` als "wegwerfbare" Variable: `for _ in range(5)`
- Unterstriche als Tausender-Trennzeichen: `1_000_000` statt `1000000`
- Walrus-Operator `(:=)` wo er Lesbarkeit verbessert, nicht erzwungen

### Type Hints (Pflicht)
- Alle Funktionsparameter und Rückgabetypen mit Type Hints annotieren
- Python 3.10+ Union-Syntax: `str | int | None` statt `Optional[str]` / `Union[str, int]`
- `from __future__ import annotations` für Forward-Referenzen (bei Circular Imports)
- `TypedDict` für Dictionary-Strukturen mit festen Schlüsseln
- `Protocol` für strukturelles Duck-Typing statt Vererbung
- `dataclass` für einfache Daten-Container statt `__init__`-Klassen

### Funktionen
- Docstrings für alle öffentlichen Funktionen und Klassen (Google-Stil empfohlen)
- Keine Seiteneffekte in Funktionen ohne explizite Kennzeichnung
- Kleine, fokussierte Funktionen – Single Responsibility
- `*args` und `**kwargs` nur wenn wirklich nötig – lieber explizite Parameter
- Default-Werte sind unveränderlich: kein `def f(lst=[])` – stattdessen `def f(lst=None): lst = lst or []`

### Klassen
- `@dataclass` für einfache Daten-Klassen (spart `__init__`, `__repr__`, `__eq__`)
- `@dataclass(frozen=True)` für unveränderliche Objekte (Value Objects)
- `ABC` / `@abstractmethod` für Basisklassen mit erzwungener Implementierung
- `@property` statt Getter-Methoden
- `__slots__` für speicheroptimierte Klassen mit vielen Instanzen
- `ClassVar[T]` für Klassen-Attribute im `@dataclass`

### Kontrollfluss
- `match`/`case` (Python 3.10+) statt langer `if/elif`-Ketten bei festen Werten
- Frühzeitiger Return ("Guard Clauses") statt tiefer Verschachtelung
- Keine leeren `except:`-Blöcke – immer spezifischen Ausnahme-Typ angeben
- `else` auf `for`/`while` für "kein break"-Logik nutzen

### Datenstrukturen
- `list` für geordnete, veränderliche Sequenzen
- `tuple` für geordnete, unveränderliche Daten (auch als Rückgabe mehrerer Werte)
- `set` für eindeutige Werte und Mengenoperationen
- `dict` für Schlüssel-Wert-Zuordnungen (ab Python 3.7+ geordnet)
- `collections.defaultdict` statt `if key not in dict: dict[key] = []`
- `collections.Counter` für Häufigkeitszählung
- `collections.deque` für Queue/Stack mit O(1)-Operationen am Ende
- Keine `list` als Default-Argument – verwende `field(default_factory=list)` in dataclasses

### Comprehensions & Ausdrücke
- List/Dict/Set Comprehensions für kompakte Transformationen
- Generator Expressions für lazy Auswertung bei großen Datenmengen
- Keine Comprehensions mit Seiteneffekten (z.B. kein `[print(x) for x in lst]`)
- Maximale Komplexität in einer Comprehension: 2 `for`-Klauseln + 1 `if`

### Fehlerbehandlung
- Spezifische Ausnahmen fangen: `except ValueError` nicht `except Exception`
- Eigene Ausnahmen von `Exception` ableiten (nicht `BaseException`)
- `finally` für Ressource-Cleanup oder `contextlib.contextmanager`
- `with`-Statement für alle Ressourcen (Dateien, Verbindungen, Locks)
- Ausnahmen mit Kontext weiterwerfen: `raise NewError("...") from original_error`

### Module & Imports
- Imports in dieser Reihenfolge (PEP 8): Standard → Third-Party → Local
- Relative Imports nur innerhalb von Paketen
- Kein `from module import *`
- `TYPE_CHECKING`-Guard für Imports, die nur für Type Hints benötigt werden
- `__all__` in `__init__.py` definieren für öffentliche API des Pakets

### Dateien & I/O
- `pathlib.Path` statt `os.path` für Dateipfad-Operationen
- `with open(...)` immer für Dateizugriffe (garantiertes Schließen)
- Encoding explizit angeben: `open("file.txt", encoding="utf-8")`
- `json.dumps(..., ensure_ascii=False)` für Unicode-Zeichen in JSON

### Performance & Best Practices
- `__slots__` für Klassen mit vielen Instanzen
- `@functools.lru_cache` / `@functools.cache` für teure reine Funktionen
- Generator statt Liste wenn nur einmalige Iteration benötigt
- `any()` / `all()` mit Generator statt konvertierter Liste: `any(x > 0 for x in lst)`

### Verbotene Muster
- Kein `from module import *`
- Kein `print()` in Produktionscode – verwende `logging`
- Kein `exec()` oder `eval()` mit externen Eingaben (Code-Injection-Gefahr)
- Keine veränderlichen Default-Argumente: `def f(lst=[])` → `def f(lst=None)`
- Kein `type()` für Typprüfung – verwende `isinstance()`
- Kein `==` für `None`-Vergleich – verwende `is None` / `is not None`
- Keine nackten `except:`-Blöcke ohne Ausnahme-Typ
- Kein `os.path` wenn `pathlib.Path` ausreicht
- Keine String-Formatierung mit `%` oder `.format()` – f-Strings verwenden
