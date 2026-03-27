# VS Code Extensions – Empfehlungen

> Framework-spezifische Erweiterungen für TypeScript/SCSS, Angular 21, Django 5.x, Django REST Framework  
> Stand: März 2026

---

## Inhaltsverzeichnis

- [TypeScript & SCSS](#typescript--scss)
- [Angular 21](#angular-21)
- [Django & Python](#django--python)
- [Django REST Framework](#django-rest-framework)
- [extensions.json (workspace)](#extensionsjson-workspace)

---

## TypeScript & SCSS

### ESLint
- **Publisher:** `dbaeumer.vscode-eslint`
- **Zweck:** TypeScript-Linting direkt in VS Code, Fehler und Warnungen inline
- **Relevante Settings:**
```json
{
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit"
  },
  "eslint.validate": ["typescript", "typescriptreact"]
}
```

### Prettier – Code Formatter
- **Publisher:** `esbenp.prettier-vscode`
- **Zweck:** Automatisches Code-Formatieren für TS, HTML, SCSS, JSON
- **Relevante Settings:**
```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[scss]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

### SCSS IntelliSense
- **Publisher:** `mrmlnc.vscode-scss`
- **Zweck:** Autovervollständigung für SCSS-Variablen, Mixins, Funktionen – auch über Dateigrenzen hinweg
- **Hinweis:** Erkennt `@use`/`@forward`-Imports und zeigt Variablen aus anderen Dateien

### Path IntelliSense
- **Publisher:** `christian-kohler.path-intellisense`
- **Zweck:** Autovervollständigung für Dateipfade in Import-Statements
- **Relevante Settings:**
```json
{
  "path-intellisense.mappings": {
    "@": "${workspaceRoot}/src"
  }
}
```

### TypeScript Import Sorter
- **Publisher:** `mike-co.import-sorter`
- **Zweck:** Imports automatisch sortieren und gruppieren
- **Relevante Settings:**
```json
{
  "importSorter.generalConfiguration.sortOnBeforeSave": true
}
```

---

## Angular 21

### Angular Language Service
- **Publisher:** `angular.ng-template`
- **Zweck:** IntelliSense, Autovervollständigung und Fehleranalyse direkt in Angular-Templates (`.html`), inklusive Unterstützung für `@if`, `@for`, `@switch`, Signals und Standalone-Komponenten
- **Pflicht-Extension für Angular-Entwicklung!**
- **Relevante Settings:**
```json
{
  "angular.enable-strict-mode-prompt": false,
  "angular.log": "off"
}
```

### Angular Snippets
- **Publisher:** `mikael.angular-beastcode`
- **Zweck:** Code-Snippets für Komponenten, Services, Pipes, Guards, Direktiven (Angular 21-kompatibel mit Standalone)
- **Wichtige Snippets:**
  - `a-component-standalone` → Standalone Component
  - `a-service` → Injectable Service
  - `a-http-client-get` → HttpClient GET mit Signal
  - `a-route-path-lazy` → Lazy-Loaded Route

### Angular File Generator
- **Publisher:** `alexiv.vscode-angular2-files`
- **Zweck:** Rechtsklick-Menü zum Generieren von Komponenten, Services, Modulen – ohne Terminal

### Karma Test Explorer
- **Publisher:** `lucono.karma-test-explorer`
- **Zweck:** Unit-Tests direkt in VS Code ausführen und debuggen (kompatibel mit Jasmine/Jest)

---

## Django & Python

### Python
- **Publisher:** `ms-python.python`
- **Zweck:** Python-Grundunterstützung: Interpreter-Auswahl, debugging, Testing, virtualenv-Erkennung
- **Hinweis:** Pflicht-Extension – installiert automatisch Pylance und den Debugger
- **Relevante Settings:**
```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/Scripts/python.exe",
  "python.terminal.activateEnvironment": true
}
```

### Pylance
- **Publisher:** `ms-python.vscode-pylance`
- **Zweck:** Schnelle Type-Checking-Engine, IntelliSense, Import-Auflösung, Type Hints-Inline – basiert auf Pyright
- **Relevante Settings:**
```json
{
  "python.analysis.typeCheckingMode": "standard",
  "python.analysis.autoImportCompletions": true,
  "python.analysis.inlayHints.variableTypes": true,
  "python.analysis.inlayHints.functionReturnTypes": true
}
```

### Django
- **Publisher:** `batisteo.vscode-django`
- **Zweck:** Syntax-Highlighting und IntelliSense für Django-Templates (`.html` mit `{% %}`/`{{ }}`), Template-Tag-Snippets
- **Relevante Settings:**
```json
{
  "files.associations": {
    "**/*.html": "django-html"
  },
  "emmet.includeLanguages": {
    "django-html": "html"
  }
}
```

### Python Docstring Generator
- **Publisher:** `njpwerner.autodocstring`
- **Zweck:** Automatisches Generieren von Docstrings (Google, NumPy, Sphinx-Stil) mit `"""` + Enter
- **Relevante Settings:**
```json
{
  "autoDocstring.docstringFormat": "google",
  "autoDocstring.generateDocstringOnEnter": true
}
```

### Ruff
- **Publisher:** `charliermarsh.ruff`
- **Zweck:** Extrem schneller Python-Linter und Formatter (Ersatz für flake8, isort, pycodestyle) – in Rust geschrieben
- **Relevante Settings:**
```json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll": "explicit",
      "source.organizeImports": "explicit"
    }
  }
}
```

### Python Test Explorer
- **Publisher:** `littlefoxteam.vscode-python-test-adapter`
- **Zweck:** Tests (pytest/unittest) im Test-Explorer von VS Code anzeigen
- **Hinweis:** Funktioniert zusammen mit der Python-Extension

---

## Django REST Framework

### REST Client
- **Publisher:** `humao.rest-client`
- **Zweck:** HTTP-Anfragen direkt in VS Code in `.http`-Dateien schreiben und senden – ideal zum Testen von DRF-Endpoints ohne Postman
- **Beispiel-Datei `api-tests.http`:**
```http
### Login (JWT)
POST http://localhost:8000/api/auth/token/
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "adminpass123"
}

### Produkte abrufen
GET http://localhost:8000/api/products/
Authorization: Bearer {{access_token}}
Accept: application/json

### Produkt erstellen
POST http://localhost:8000/api/products/
Authorization: Bearer {{access_token}}
Content-Type: application/json

{
  "name": "Neues Produkt",
  "slug": "neues-produkt",
  "price": "49.99",
  "stock": 10,
  "status": "draft",
  "category_id": 1
}
```

### Thunder Client
- **Publisher:** `rangav.vscode-thunder-client`
- **Zweck:** Vollständiger API-Client (Postman-Alternative) direkt in VS Code – mit Collections und Environment-Variablen für verschiedene Stages (dev/staging/prod)
- **Hinweis:** Gut für komplexere DRF-APIs mit vielen Endpoints und Environments

---

## extensions.json (workspace)

Diese Datei in `.vscode/extensions.json` speichern → VS Code empfiehlt Mitarbeitern automatisch die Installation:

### Angular-Projekt

```json
{
  "recommendations": [
    "angular.ng-template",
    "mikael.angular-beastcode",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "mrmlnc.vscode-scss",
    "christian-kohler.path-intellisense",
    "humao.rest-client",
    "lucono.karma-test-explorer"
  ]
}
```

### Django/DRF-Projekt

```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.vscode-pylance",
    "batisteo.vscode-django",
    "charliermarsh.ruff",
    "njpwerner.autodocstring",
    "humao.rest-client",
    "rangav.vscode-thunder-client"
  ]
}
```

### Fullstack-Projekt (Angular + Django)

```json
{
  "recommendations": [
    "angular.ng-template",
    "mikael.angular-beastcode",
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "mrmlnc.vscode-scss",
    "christian-kohler.path-intellisense",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "batisteo.vscode-django",
    "charliermarsh.ruff",
    "njpwerner.autodocstring",
    "humao.rest-client",
    "rangav.vscode-thunder-client"
  ]
}
```
