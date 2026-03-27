---
# Copilot-Anweisungen: Django 5.x
# Kopiere diesen Block in: .github/copilot-instructions.md
# oder in: .vscode/<name>.instructions.md (mit applyTo-Frontmatter)
# Version: Django 5.x · Python 3.12 · Stand: März 2026
---

## Django 5.x – Regeln & Konventionen

### Allgemein
- Python-Version: 3.12 – verwende aktuelle Sprachfeatures (Match/Case, Type Hints, f-Strings)
- Type Hints für alle Funktionen, Methoden und Klassen-Attribute
- Keine `*`-Imports: `from module import *` ist verboten
- Keine `print()`-Aufrufe in Produktionscode – verwende `logging`
- Alle Strings die dem Benutzer angezeigt werden mit `gettext_lazy` als `_("...")` wrappen

### Models
- Immer `__str__` definieren
- `Meta`-Klasse mit `ordering`, `verbose_name`, `verbose_name_plural` befüllen
- `TextChoices` (oder `IntegerChoices`) statt raw Strings/Integer-Konstanten für Felder mit festen Werten
- Datenbankindizes für häufig gefilterte Felder: `models.Index(fields=[...])`
- Foreign Keys mit explizitem `related_name` und `on_delete`
- Kein `null=True` auf `CharField`/`TextField` – `blank=True` reicht; `null=True` nur für FK/O2O
- `auto_now_add` für `created_at`, `auto_now` für `updated_at`
- Custom User Model (`AbstractUser`) immer von Anfang an verwenden – nicht nachträglich migrieren
- `DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"` in settings.py

### Views
- Class-Based Views (CBV) bevorzugen für Standard-CRUD-Operationen
- Function-Based Views (FBV) für einfache oder spezielle Endpunkte akzeptabel
- `get_object_or_404()` statt manuellem `try/except DoesNotExist`
- `@login_required` / `LoginRequiredMixin` für authentifizierungsgeschützte Views
- `@require_http_methods(["GET", "POST"])` bei FBVs die nur bestimmte Methoden erlauben
- Redirect nach erfolgreichen POST-Requests (Post/Redirect/Get-Pattern)

### URLs
- Namespaces für Apps: `app_name = "meine_app"` in `urls.py`
- URL-Namen für alle Muster definieren – hardcodierte URLs vermeiden
- In Templates: `{% url 'app:name' %}`, in Python: `reverse("app:name")`
- Django 5.x: `path()` verwenden – kein `url()` (entfernt in Django 4.0)
- Typisierte URL-Konverter verwenden: `<int:pk>`, `<slug:slug>`, `<uuid:uid>`

### QuerySets & Datenbankzugriffe
- N+1-Queries vermeiden: `select_related()` für ForeignKey/OneToOne, `prefetch_related()` für ManyToMany
- `F()`-Ausdrücke für Feld-zu-Feld-Vergleiche und atomare Updates
- `Q()`-Objekte für komplexe Filter mit AND/OR/NOT
- `bulk_create()` / `bulk_update()` für Massenoperationen
- Keine Raw SQL (`cursor.execute`) außer wenn zwingend notwendig – dann mit parametrisierter Form
- `values()` / `values_list()` wenn keine Modelinstanzen benötigt werden (Performance)
- `annotate()` statt Python-seitiger Berechnung für aggregierte Werte

### Sicherheit
- `SECRET_KEY` nur aus Umgebungsvariablen laden – nie hartcodiert
- `DEBUG = False` in Produktion, `ALLOWED_HOSTS` restriktiv setzen
- CSRF-Schutz immer aktiv (`CsrfViewMiddleware` in MIDDLEWARE)
- Nutzereingaben nie mit `mark_safe()` oder `format_html()` ohne Escaping ausgeben
- Passwörter nur über Django's `make_password()`/`check_password()` oder `set_password()` verwalten
- Datei-Uploads validieren (Dateityp, Größe) bevor sie gespeichert werden

### Templates
- Template-Vererbung mit `{% extends %}` und `{% block %}`
- Keine Business-Logik in Templates – nur Darstellung
- Komplexe Logik in Custom Template Tags/Filter oder in die View auslagern
- Nutzereingaben immer autoescape lassen – kein `{{ variable|safe }}` ohne Prüfung

### Settings
- Verschiedene Settings-Dateien für Environments: `settings/base.py`, `settings/development.py`, `settings/production.py`
- Oder: Alle Environments in `settings.py` mit Umgebungsvariablen steuern
- `python-decouple` oder `django-environ` für sauberes Laden von Umgebungsvariablen

### Verbotene Muster
- Kein `url()` in URLs (Django 4.0 entfernt)
- Kein `from django.contrib.auth.models import User` – immer `get_user_model()` verwenden
- Keine direkte Modelinstanz-Erstellung ohne Validierung: kein `Model.objects.create()` aus nicht-validierten Daten
- Kein `DEBUG = True` in Produktions-Settings
- Kein `SECRET_KEY` hardcodiert in settings.py
- Keine Raw SQL ohne Parameterbindung (SQL-Injection-Gefahr)
