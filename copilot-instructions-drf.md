---
# Copilot-Anweisungen: Django REST Framework 3.15+
# Kopiere diesen Block in: .github/copilot-instructions.md
# oder in: .vscode/<name>.instructions.md (mit applyTo-Frontmatter)
# Version: DRF 3.15+ · Django 5.x · Python 3.12 · Stand: März 2026
---

## Django REST Framework – Regeln & Konventionen

### API-Design
- RESTful Ressourcen-Benennung: Nomen im Plural (`/api/products/`, `/api/users/`)
- Konsistente Antwort-Struktur durch einheitliche Serializer-Felder und Pagination
- Versionierung von Anfang an einplanen: URL-Pfad-Versionierung (`/api/v1/`)
- HTTP-Statuscodes korrekt verwenden:
  - `200 OK` für erfolgreiche GET/PUT/PATCH
  - `201 Created` für erfolgreiche POST
  - `204 No Content` für erfolgreiche DELETE
  - `400 Bad Request` für Validierungsfehler
  - `401 Unauthorized` für fehlende Authentifizierung
  - `403 Forbidden` für fehlende Berechtigung
  - `404 Not Found` für nicht gefundene Ressourcen

### ViewSets
- `ModelViewSet` bevorzugen für Standard-CRUD mit automatischen Router-Endpunkten
- `ReadOnlyModelViewSet` für rein lesbare öffentliche Endpunkte
- `get_serializer_class()` überschreiben wenn List- und Detail-Ansichten unterschiedliche Serializer benötigen
- `get_queryset()` überschreiben für benutzerabhängige Datenmenge (kein direktes `queryset`-Attribut wenn Request-Kontext benötigt wird)
- `get_permissions()` überschreiben um aktionsspezifische Permissions zu setzen
- `perform_create()` / `perform_update()` für Felder, die nicht aus dem Request kommen (z.B. `created_by`)
- Custom Actions mit `@action(detail=True/False, methods=[...])` für nicht-CRUD-Endpunkte

### Serializer
- `ModelSerializer` für datenbanknahe Serialisierung
- Schreib-seitige Felder (`write_only=True`) für Passwörter, IDs, sensible Daten
- Lese-seitige Felder (`read_only=True`) für berechnete Properties, Timestamps
- `validate_<field>()` für feldspezifische Validierung
- `validate()` für feldübergreifende Validierung
- Verschachtelte Serializer: für Read `NestedSerializer(read_only=True)`, für Write `PrimaryKeyRelatedField`
- `SerializerMethodField` für berechnete, nichttriviale Werte
- `source="..."` für Feldname-Mapping (Python-Attribut ↔ API-Name)

### Authentifizierung
- JWT-Authentifizierung (`djangorestframework-simplejwt`) für stateless APIs – Standard
- Token-Authentifizierung als Alternative für einfachere Projekte
- Session-Authentifizierung nur für die Browser-API behalten (Development)
- Refresh-Token-Rotation aktivieren: `ROTATE_REFRESH_TOKENS = True`
- Token-Lifetime angemessen kurz: Access 30 Minuten, Refresh 7 Tage
- Tokens niemals in localStorage speichern (XSS) – httpOnly-Cookies bevorzugen

### Permissions
- Globale Defaults in `settings.py`: `DEFAULT_PERMISSION_CLASSES` auf `IsAuthenticated`
- Niemals `AllowAny` global setzen – nur explizit pro View/ViewSet
- Custom `BasePermission` für domänenspezifische Prüfungen (`has_permission`, `has_object_permission`)
- `has_object_permission()` für Objekt-Ownership-Checks (z.B. nur eigene Daten bearbeiten)
- `DjangoModelPermissions` für Admin-basierte Berechtigungen

### Performance
- `select_related()` und `prefetch_related()` in `get_queryset()` – kein N+1
- Pagination immer aktivieren (`DEFAULT_PAGINATION_CLASS` und `PAGE_SIZE` in settings.py)
- `CursorPagination` für Echtzeit-Feeds und große Datensätze
- `values()` / `only()` / `defer()` wenn nur bestimmte Felder benötigt werden
- Throttling für alle Endpunkte definieren (auch intern)

### Filtering
- `django-filter` für deklarative Filter über Model-Felder
- `SearchFilter` für textbasierte Suche: `search_fields` auf der ViewSet-Klasse
- `OrderingFilter` für clientseitige Sortierung: `ordering_fields` definieren
- Keine Filter-Logik in `get_queryset()` wenn ein FilterSet ausreicht

### Fehlerbehandlung
- Konsistente Fehlerantworten durch DRF's Standard-Fehler-Format (kein eigenes Wrapping notwendig)
- Custom Exception Handler für spezifische Fehler-Codes:
  ```python
  REST_FRAMEWORK = {"EXCEPTION_HANDLER": "myapp.exceptions.custom_exception_handler"}
  ```
- `ValidationError` aus `rest_framework.exceptions` im Serializer schmeißen
- Keine rohen Python-Exceptions außerhalb von Serializern und Views unkontrolliert propagieren lassen

### Testing
- `APITestCase` für alle DRF-Tests
- `force_authenticate(user=...)` für Authentifizierung in Tests (kein echtes Token)
- Jeden Endpunkt testen: authentifiziert, unauthentifiziert, mit ungültigen Daten
- Status-Codes und Antwort-Body explizit prüfen
- Separate Test-Datenbank (Django Standard) – nie Produktionsdaten

### OpenAPI / Dokumentation
- `drf-spectacular` für automatische OpenAPI 3.0-Dokumentation
- `@extend_schema(...)` für zusätzliche Beschreibungen und Response-Schemas
- Swagger UI unter `/api/docs/` in Development-Umgebung bereitstellen
- Schema-Datei in CI generieren und auf Änderungen überwachen

### Verbotene Muster
- Kein `AllowAny` als globale Default-Permission
- Keine Authentifizierungs-Tokens in URL-Parametern (`?token=...`) – immer Header
- Kein `request.user` ohne vorherige Authentifizierungsprüfung
- Keine Business-Logik in Serializern (`save()` überschreiben ist OK, externe Service-Calls nicht)
- Kein Raw SQL in Views oder Serializers
- Keine sensiblen Daten (Passwörter, vollständige Token) in API-Antworten
- Kein direktes `queryset = Model.objects.all()` wenn benutzerbezogene Filterung nötig ist
