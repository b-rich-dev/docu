# Python – Grundlagen

> Version: Python 3.12 · Stand: März 2026

---

## Inhaltsverzeichnis

- [Datentypen](#datentypen)
- [Operatoren](#operatoren)
- [Kontrollstrukturen](#kontrollstrukturen)
- [Funktionen](#funktionen)
- [Klassen & OOP](#klassen--oop)
- [Comprehensions](#comprehensions)
- [Fehlerbehandlung](#fehlerbehandlung)
- [Dateien & I/O](#dateien--io)
- [Module & Pakete](#module--pakete)
- [Type Hints](#type-hints)
- [Wichtige Standardbibliotheken](#wichtige-standardbibliotheken)
- [virtualenv & pip](#virtualenv--pip)
- [Nützliche Built-in-Funktionen](#nützliche-built-in-funktionen)

---

## Datentypen

```python
# Numerisch
ganzzahl: int = 42
dezimal: float = 3.14
komplex: complex = 2 + 3j
big_number = 1_000_000  # Unterstriche als Tausender-Trennzeichen

# Text
name: str = "Alice"
multiline = """
Mehrere
Zeilen
"""
raw = r"C:\Users\Alice"          # Raw-String (kein Escape)
formatted = f"Hallo {name}!"     # f-String (empfohlen)
old_style = "Hallo {}!".format(name)  # Veraltet

# Boolean
aktiv: bool = True
inaktiv = not aktiv  # False

# None
wert = None

# Listen (mutable, geordnet)
numbers: list[int] = [1, 2, 3, 4, 5]
mixed = [1, "zwei", 3.0, True]
numbers.append(6)
numbers.insert(0, 0)
numbers.remove(3)  # Erstes Vorkommen entfernen
popped = numbers.pop()  # Letztes Element entfernen und zurückgeben
numbers.sort()
numbers.sort(reverse=True)
sub = numbers[1:4]     # Slicing [start:stop:step]
rev = numbers[::-1]    # Umkehren

# Tuple (immutable, geordnet)
punkt: tuple[int, int] = (10, 20)
einzeln = (42,)        # Komma notwendig bei 1 Element!
a, b = punkt           # Unpacking
a, *rest = numbers     # Star-Unpacking

# Set (mutable, ungeordnet, einzigartig)
tags: set[str] = {"python", "django", "api"}
tags.add("rest")
tags.discard("api")    # Kein Fehler wenn nicht vorhanden
intersection = tags & {"python", "java"}
union = tags | {"java", "go"}
diff = tags - {"django"}

# Dict (mutable, geordnet ab Python 3.7)
config: dict[str, str | int] = {
    "host": "localhost",
    "port": 8000,
    "debug": True,
}
config["name"] = "Meine App"
wert = config.get("timeout", 30)    # Mit Default-Wert
config.setdefault("timeout", 30)    # Nur setzen wenn nicht vorhanden
keys = config.keys()
values = config.values()
items = config.items()              # Liste von (key, value)-Tupeln

# Kopieren (wichtig: kein Alias durch Zuweisung!)
shallow = config.copy()
import copy
deep = copy.deepcopy(config)       # Für verschachtelte Strukturen
```

---

## Operatoren

```python
# Arithmetisch
10 + 3   # 13
10 - 3   # 7
10 * 3   # 30
10 / 3   # 3.3333 (float)
10 // 3  # 3      (ganzzahlige Division)
10 % 3   # 1      (Modulo)
2 ** 10  # 1024   (Potenz)

# Vergleich
x == y   # Gleich
x != y   # Ungleich
x < y    # Kleiner
x <= y   # Kleiner gleich
x > y    # Größer
x >= y   # Größer gleich

# Logisch
x and y  # UND
x or y   # ODER
not x    # NICHT

# Identität & Mitgliedschaft
x is None       # Identitätsprüfung (nicht == für None verwenden!)
x is not None
"key" in dct    # Mitgliedschaft
3 not in [1, 2] # True

# Zuweisungs-Operatoren
x += 5
x -= 2
x *= 3
x //= 2
x **= 2

# Walrus-Operator (Python 3.8+) – Zuweisung in Ausdruck
if (n := len(numbers)) > 10:
    print(f"Liste ist lang: {n}")
```

---

## Kontrollstrukturen

### if / elif / else

```python
temperatur = 22

if temperatur > 30:
    print("Heiß")
elif temperatur > 20:
    print("Warm")
elif temperatur > 10:
    print("Kühl")
else:
    print("Kalt")

# Ternärer Ausdruck
status = "aktiv" if user.is_active else "inaktiv"
```

### for-Schleife

```python
# Über Liste
for item in items:
    print(item)

# Über Range
for i in range(5):       # 0, 1, 2, 3, 4
    pass

for i in range(1, 11):   # 1 bis 10
    pass

for i in range(0, 10, 2): # 0, 2, 4, 6, 8 (Schrittweite)
    pass

# Enumerate – Index + Wert
for index, value in enumerate(["a", "b", "c"], start=1):
    print(f"{index}: {value}")

# Zip – parallele Listen
for name, alter in zip(namen, alter_liste):
    print(f"{name} ist {alter}")

# Dict
for key, value in config.items():
    print(f"{key} = {value}")

# break / continue / else
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            break
    else:
        print(f"{n} ist eine Primzahl")  # Nur wenn kein break
```

### while-Schleife

```python
versuche = 0
while versuche < 3:
    password = input("Passwort: ")
    if password == "korrekt":
        break
    versuche += 1
else:
    print("Zu viele Fehlversuche!")
```

### match / case (Python 3.10+)

```python
befehl = "quit"

match befehl:
    case "quit" | "exit":
        print("Beenden")
    case "help":
        print("Hilfe anzeigen")
    case str(cmd) if cmd.startswith("go "):
        print(f"Gehe zu: {cmd[3:]}")
    case _:
        print(f"Unbekannter Befehl: {befehl}")

# Strukturelles Pattern Matching
match response:
    case {"status": 200, "data": data}:
        process(data)
    case {"status": 404}:
        print("Nicht gefunden")
    case {"status": int(code)} if code >= 500:
        print(f"Serverfehler: {code}")
```

---

## Funktionen

```python
from typing import Optional, Callable, Any

# Basis
def begruesse(name: str, gruss: str = "Hallo") -> str:
    return f"{gruss}, {name}!"

# *args – variable Positional-Argumente
def addiere(*zahlen: int) -> int:
    return sum(zahlen)

# **kwargs – variable Keyword-Argumente
def konfiguriere(**optionen: Any) -> dict:
    return optionen

# Beides kombiniert
def log(nachricht: str, *args: Any, level: str = "INFO", **kwargs: Any) -> None:
    print(f"[{level}] {nachricht.format(*args)}", kwargs)

# Rückgabe mehrerer Werte (als Tuple)
def minmax(zahlen: list[int]) -> tuple[int, int]:
    return min(zahlen), max(zahlen)

minimum, maximum = minmax([3, 1, 4, 1, 5, 9])

# Docstring
def berechne_bmi(gewicht: float, groesse: float) -> float:
    """
    Berechnet den Body-Mass-Index.

    Args:
        gewicht: Gewicht in Kilogramm.
        groesse: Größe in Metern.

    Returns:
        BMI als float.

    Raises:
        ValueError: Wenn Größe 0 ist.
    """
    if groesse == 0:
        raise ValueError("Größe darf nicht 0 sein.")
    return gewicht / groesse ** 2

# Lambda
sortiere_nach_laenge = sorted(["Banane", "Apfel", "Kirsche"], key=lambda x: len(x))

# Higher-Order Functions
def wende_an(funktion: Callable[[int], int], werte: list[int]) -> list[int]:
    return list(map(funktion, werte))

verdoppelt = wende_an(lambda x: x * 2, [1, 2, 3, 4])

# Closure
def zaehler(start: int = 0):
    count = start
    def erhoehen(schritt: int = 1) -> int:
        nonlocal count
        count += schritt
        return count
    return erhoehen

zaehle = zaehler(10)
print(zaehle())    # 11
print(zaehle(5))   # 16

# Dekoratoren
import functools
import time

def zeitmessung(func: Callable) -> Callable:
    @functools.wraps(func)
    def wrapper(*args: Any, **kwargs: Any) -> Any:
        start = time.perf_counter()
        ergebnis = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"{func.__name__} dauerte {end - start:.4f}s")
        return ergebnis
    return wrapper

@zeitmessung
def langsame_funktion() -> None:
    time.sleep(0.1)

# Generator
def fibonacci():
    a, b = 0, 1
    while True:
        yield a
        a, b = b, a + b

for n in fibonacci():
    if n > 100:
        break
    print(n)
```

---

## Klassen & OOP

```python
from __future__ import annotations
from dataclasses import dataclass, field
from abc import ABC, abstractmethod
from typing import ClassVar


# Einfache Klasse
class Tier:
    # Klassen-Attribut
    anzahl: ClassVar[int] = 0

    def __init__(self, name: str, alter: int) -> None:
        self.name = name
        self.alter = alter
        Tier.anzahl += 1

    def __repr__(self) -> str:
        return f"Tier(name={self.name!r}, alter={self.alter})"

    def __str__(self) -> str:
        return f"{self.name} ({self.alter} Jahre)"

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Tier):
            return NotImplemented
        return self.name == other.name and self.alter == other.alter

    # Property
    @property
    def ist_jung(self) -> bool:
        return self.alter < 2

    @property
    def steckbrief(self) -> str:
        return f"Name: {self.name}, Alter: {self.alter}"

    # Klassenmethod
    @classmethod
    def aus_dict(cls, daten: dict) -> "Tier":
        return cls(daten["name"], daten["alter"])

    # Staticmethod
    @staticmethod
    def gueltige_altersangabe(alter: int) -> bool:
        return 0 <= alter <= 50


# Vererbung
class Hund(Tier):
    def __init__(self, name: str, alter: int, rasse: str) -> None:
        super().__init__(name, alter)
        self.rasse = rasse

    def bellen(self) -> str:
        return f"{self.name} sagt: Wuff!"


# Abstrakte Basisklasse
class Form(ABC):
    @abstractmethod
    def flaeche(self) -> float: ...

    @abstractmethod
    def umfang(self) -> float: ...

    def beschreibe(self) -> str:
        return f"Fläche: {self.flaeche():.2f} cm², Umfang: {self.umfang():.2f} cm"


class Kreis(Form):
    def __init__(self, radius: float) -> None:
        self.radius = radius

    def flaeche(self) -> float:
        import math
        return math.pi * self.radius ** 2

    def umfang(self) -> float:
        import math
        return 2 * math.pi * self.radius


# Dataclass (Python 3.7+) – weniger Boilerplate
@dataclass
class Produkt:
    name: str
    preis: float
    lager: int = 0
    tags: list[str] = field(default_factory=list)

    def ist_verfuegbar(self) -> bool:
        return self.lager > 0

    def __post_init__(self) -> None:
        if self.preis < 0:
            raise ValueError("Preis darf nicht negativ sein.")


# Dunder-Methoden (Magic Methods)
class Vektor:
    def __init__(self, x: float, y: float) -> None:
        self.x = x
        self.y = y

    def __add__(self, other: "Vektor") -> "Vektor":
        return Vektor(self.x + other.x, self.y + other.y)

    def __mul__(self, scalar: float) -> "Vektor":
        return Vektor(self.x * scalar, self.y * scalar)

    def __len__(self) -> int:
        return 2

    def __getitem__(self, index: int) -> float:
        return (self.x, self.y)[index]

    def __iter__(self):
        yield self.x
        yield self.y
```

---

## Comprehensions

```python
zahlen = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

# List Comprehension
quadrate = [x ** 2 for x in zahlen]
gerade_quadrate = [x ** 2 for x in zahlen if x % 2 == 0]

# Dict Comprehension
quadrat_map = {x: x ** 2 for x in zahlen}
umgekehrt = {v: k for k, v in {"a": 1, "b": 2}.items()}

# Set Comprehension
einzigartig = {x % 3 for x in zahlen}

# Generator Expression (lazy – keine Liste im Speicher)
gen = (x ** 2 for x in range(1_000_000))
summe = sum(x ** 2 for x in zahlen)

# Verschachtelt
matrix = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]
flach = [element for zeile in matrix for element in zeile]

# Conditional Expression in Comprehension
klassifiziert = ["gerade" if x % 2 == 0 else "ungerade" for x in zahlen]
```

---

## Fehlerbehandlung

```python
from typing import Optional

# try / except / else / finally
def datei_lesen(pfad: str) -> Optional[str]:
    try:
        with open(pfad, "r", encoding="utf-8") as f:
            return f.read()
    except FileNotFoundError:
        print(f"Datei nicht gefunden: {pfad}")
        return None
    except PermissionError as e:
        print(f"Keine Berechtigung: {e}")
        return None
    except Exception as e:
        print(f"Unbekannter Fehler: {type(e).__name__}: {e}")
        raise  # Weiterschmeißen
    else:
        # Wird nur ausgeführt wenn kein Fehler aufgetreten
        print("Datei erfolgreich gelesen")
    finally:
        # Wird immer ausgeführt (Cleanup)
        print("Leseoperation abgeschlossen")


# Eigene Ausnahmen
class AppFehler(Exception):
    """Basis-Fehler für diese Anwendung"""

class ValidationFehler(AppFehler):
    def __init__(self, feld: str, nachricht: str) -> None:
        self.feld = feld
        self.nachricht = nachricht
        super().__init__(f"Validierungsfehler in '{feld}': {nachricht}")

class NichtGefundenFehler(AppFehler):
    def __init__(self, ressource: str, id: int) -> None:
        super().__init__(f"{ressource} mit ID {id} nicht gefunden.")


# Kontextmanager
class DatenbankVerbindung:
    def __enter__(self):
        print("Verbindung aufgebaut")
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        print("Verbindung geschlossen")
        return False  # Ausnahme nicht unterdrücken

with DatenbankVerbindung() as db:
    # Wird automatisch geschlossen
    pass

# contextlib
from contextlib import contextmanager

@contextmanager
def verbinde(url: str):
    print(f"Verbinde mit {url}")
    try:
        yield {"url": url, "connected": True}
    finally:
        print(f"Verbindung zu {url} geschlossen")

with verbinde("postgresql://localhost/db") as conn:
    print(conn)
```

---

## Dateien & I/O

```python
from pathlib import Path
import json
import csv

# Pathlib (empfohlen gegenüber os.path)
pfad = Path("daten") / "datei.txt"
pfad = Path.home() / "Downloads" / "datei.txt"

pfad.exists()
pfad.is_file()
pfad.is_dir()
pfad.suffix      # ".txt"
pfad.stem        # "datei"
pfad.parent      # "daten"
pfad.mkdir(parents=True, exist_ok=True)

for datei in pfad.parent.glob("*.txt"):
    print(datei)

# Textdatei lesen/schreiben
with open("datei.txt", "r", encoding="utf-8") as f:
    inhalt = f.read()           # Gesamter Inhalt
    zeilen = f.readlines()      # Liste von Zeilen

with open("datei.txt", "w", encoding="utf-8") as f:
    f.write("Hallo, Welt!\n")

with open("datei.txt", "a", encoding="utf-8") as f:
    f.write("Anhang\n")  # Anhängen

# JSON
daten = {"name": "Alice", "alter": 30}

with open("daten.json", "w", encoding="utf-8") as f:
    json.dump(daten, f, ensure_ascii=False, indent=2)

with open("daten.json", "r", encoding="utf-8") as f:
    geladen = json.load(f)

# String ↔ JSON
json_str = json.dumps(daten, ensure_ascii=False)
obj = json.loads(json_str)

# CSV
with open("daten.csv", "w", newline="", encoding="utf-8") as f:
    writer = csv.DictWriter(f, fieldnames=["name", "alter"])
    writer.writeheader()
    writer.writerows([{"name": "Alice", "alter": 30}])

with open("daten.csv", "r", encoding="utf-8") as f:
    reader = csv.DictReader(f)
    for zeile in reader:
        print(zeile["name"])
```

---

## Module & Pakete

```python
# importieren
import os
import sys
from datetime import datetime, date, timedelta
from pathlib import Path
from typing import Optional, Union, Any, TypeVar

# Paket-Struktur
# meinpaket/
#   __init__.py
#   modul_a.py
#   modul_b.py
#   unterpaket/
#     __init__.py
#     modul_c.py

# __init__.py – öffentliche API des Pakets
from .modul_a import KlasseA
from .modul_b import funktion_b
__all__ = ["KlasseA", "funktion_b"]

# Relative Imports (nur innerhalb von Paketen)
from . import modul_a           # Gleiches Verzeichnis
from ..unterpaket import modul_c # Übergeordnetes Verzeichnis

# __name__ guard
if __name__ == "__main__":
    # Wird nur ausgeführt wenn direkt aufgerufen, nicht bei Import
    main()
```

---

## Type Hints

```python
from typing import (
    Optional,      # Optional[X] = X | None
    Union,         # Union[X, Y] = X | Y (Python 3.9: X | Y direkt)
    Any,           # Beliebiger Typ (vermeiden)
    TypeVar,       # Generische Typen
    Generic,       # Generische Klassen
    Callable,      # Funktionstypen
    Iterator,      # Generator-Typen
    Generator,
    Sequence,      # Unveränderliche Sequenz
    Mapping,       # Dict-ähnlich
    TYPE_CHECKING, # Nur für Typ-Checker importieren
)
from collections.abc import Callable, Iterator
from dataclasses import dataclass

# Python 3.10+ Syntax (empfohlen)
def verarbeite(wert: str | int | None) -> str:
    if wert is None:
        return ""
    return str(wert)

# TypeVar
T = TypeVar("T")

def erstes_element(liste: list[T]) -> T | None:
    return liste[0] if liste else None

# TypedDict
from typing import TypedDict

class UserDict(TypedDict):
    id: int
    name: str
    email: str

# Protocol (strukturelles Subtyping / Duck Typing)
from typing import Protocol

class Serialisierbar(Protocol):
    def to_json(self) -> str: ...

# NewType – eigener Typ auf Basis eines bestehenden
from typing import NewType

UserId = NewType("UserId", int)
user_id: UserId = UserId(42)

# Literal
from typing import Literal

def setze_richtung(d: Literal["links", "rechts", "hoch", "runter"]) -> None: ...
```

---

## Wichtige Standardbibliotheken

```python
# datetime
from datetime import datetime, date, timedelta, timezone

jetzt = datetime.now()
utc = datetime.now(tz=timezone.utc)
datum = date.today()
delta = timedelta(days=7)
naechste_woche = datum + delta
formatiert = jetzt.strftime("%d.%m.%Y %H:%M")
geparst = datetime.strptime("27.03.2026", "%d.%m.%Y")

# os & pathlib
import os
from pathlib import Path

os.environ.get("HOME", "/tmp")
os.listdir(".")
os.path.exists("datei.txt")  # Veraltet → Path verwenden

# collections
from collections import defaultdict, Counter, deque, OrderedDict

zaehler = Counter(["a", "b", "a", "c", "b", "a"])
print(zaehler.most_common(2))  # [("a", 3), ("b", 2)]

wort_liste: defaultdict[str, list] = defaultdict(list)
wort_liste["x"].append(1)  # Kein KeyError

queue: deque = deque(maxlen=10)
queue.appendleft("erste")
queue.append("letzte")

# itertools
import itertools

gruppen = itertools.groupby(sorted([(1,"a"),(1,"b"),(2,"c")]), key=lambda x: x[0])
ketten = list(itertools.chain([1, 2], [3, 4], [5]))   # [1, 2, 3, 4, 5]
kombinationen = list(itertools.combinations([1,2,3], 2))

# functools
from functools import lru_cache, partial, reduce

@lru_cache(maxsize=128)
def fib(n: int) -> int:
    if n < 2:
        return n
    return fib(n - 1) + fib(n - 2)

verdopple = partial(lambda x, y: x * y, 2)

# re (reguläre Ausdrücke)
import re

muster = re.compile(r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b")
ip = muster.search("Server läuft auf 192.168.1.1:8080")
if ip:
    print(ip.group())  # "192.168.1.1"

bereinigt = re.sub(r"[^\w\s]", "", "Hallo, Welt!")  # Satzzeichen entfernen

# logging
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s [%(levelname)s] %(name)s: %(message)s",
)
logger = logging.getLogger(__name__)

logger.debug("Debug-Info")
logger.info("Anwendung gestartet")
logger.warning("Achtung!")
logger.error("Fehler aufgetreten")
logger.exception("Mit Traceback")  # Innerhalb von except verwenden
```

---

## virtualenv & pip

```bash
# Virtuelle Umgebung erstellen
python -m venv .venv

# Aktivieren
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Deaktivieren
deactivate

# Paket installieren
pip install requests
pip install "django>=5.0,<6.0"       # Version einschränken
pip install -r requirements.txt       # Aus Datei

# Pakete auflisten
pip list
pip list --outdated                   # Veraltete anzeigen

# Paket aktualisieren
pip install --upgrade django

# Deinstallieren
pip uninstall requests

# Abhängigkeiten sichern
pip freeze > requirements.txt

# Paket suchen
pip index versions django             # Verfügbare Versionen

# Mit pyproject.toml (moderner Ansatz)
pip install .                        # Paket aus pyproject.toml
pip install -e .                     # Editierbar (Development-Modus)
```

### pyproject.toml (moderner Standard)

```toml
[project]
name = "mein-projekt"
version = "1.0.0"
requires-python = ">=3.12"
dependencies = [
    "django>=5.0",
    "djangorestframework>=3.15",
]

[project.optional-dependencies]
dev = [
    "pytest",
    "black",
    "ruff",
    "mypy",
]

[tool.black]
line-length = 88
target-version = ["py312"]

[tool.ruff]
line-length = 88
select = ["E", "F", "I", "UP"]

[tool.mypy]
python_version = "3.12"
strict = true
```

---

## Nützliche Built-in-Funktionen

| Funktion | Beschreibung | Beispiel |
|---|---|---|
| `len()` | Länge | `len([1,2,3])` → `3` |
| `range()` | Zahlenbereich | `list(range(5))` → `[0,1,2,3,4]` |
| `enumerate()` | Index + Wert | `[(0,"a"),(1,"b")]` |
| `zip()` | Parallele Iteration | `zip([1,2],["a","b"])` |
| `map()` | Funktion auf Sequenz | `list(map(str, [1,2,3]))` |
| `filter()` | Filtern | `list(filter(None, [0,1,2]))` |
| `sorted()` | Sortiert neue Liste | `sorted(lst, key=..., reverse=True)` |
| `min()` / `max()` | Minimum / Maximum | `max(lst, key=lambda x: x.preis)` |
| `sum()` | Summe | `sum([1,2,3])` → `6` |
| `any()` / `all()` | Logik auf Sequenz | `all(x > 0 for x in lst)` |
| `abs()` | Absolutwert | `abs(-5)` → `5` |
| `round()` | Runden | `round(3.14159, 2)` → `3.14` |
| `type()` | Typ ermitteln | `type("x")` → `<class 'str'>` |
| `isinstance()` | Typprüfung | `isinstance(x, (str, int))` |
| `hasattr()` | Attribut vorhanden? | `hasattr(obj, "name")` |
| `getattr()` | Attribut holen | `getattr(obj, "name", "Standard")` |
| `vars()` | Objekt-Attribute als Dict | `vars(obj)` |
| `dir()` | Alle Attribute + Methoden | `dir(str)` |
| `id()` | Speicheradresse | `id(obj)` |
| `hash()` | Hash-Wert | `hash("text")` |
| `repr()` | Repr-String | `repr(obj)` |
| `int()` / `str()` / `float()` | Typ-Konvertierung | `int("42")` |
| `open()` | Datei öffnen | `open("f.txt", "r")` |
| `input()` | Benutzereingabe | `name = input("Name: ")` |
| `print()` | Ausgabe | `print(a, b, sep=", ", end="\n")` |
