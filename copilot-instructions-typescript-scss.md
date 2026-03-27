---
# Copilot-Anweisungen: TypeScript 5.x & SCSS (Dart Sass 1.x)
# Kopiere diesen Block in: .github/copilot-instructions.md
# oder in: .vscode/<name>.instructions.md (mit applyTo-Frontmatter)
# Version: TypeScript 5.x · Dart Sass 1.x · Stand: März 2026
---

## TypeScript – Regeln & Konventionen

### Typen & Sicherheit
- Verwende immer explizite Typ-Annotationen für Funktionsparameter und Rückgabetypen
- Kein `any` – verwende stattdessen `unknown` und Type Guards
- Aktiviere `strict: true` in `tsconfig.json` (inkl. `strictNullChecks`, `noImplicitAny`)
- Verwende `unknown` als Typ in `catch`-Blöcken (`useUnknownInCatchVariables: true`)
- Validiere `unknown`-Werte vor der Verwendung mit Type Guards oder `instanceof`

### Syntax & Stil
- Verwende `const` standardmäßig, `let` nur wenn Neuzuweisung notwendig, kein `var`
- Verwende f-Strings – also Template Literals: `` `Hallo ${name}` `` statt String-Konkatenation
- Nutze Nullish Coalescing `??` statt `||` für Default-Werte
- Nutze Optional Chaining `?.` für potenziell undefined-Werte
- Verwende `interface` für Objekt-Shapes und Klassen-Kontrakte
- Verwende `type` für Unions, Intersections und berechnete Typen
- Bevorzuge `Readonly<T>`, `ReadonlyArray<T>` für unveränderliche Daten

### Klassen
- Verwende Parameter-Properties für einfache Klassen: `constructor(private name: string)`
- Trenne Implementierung von Interface durch explizite `implements`-Deklaration
- Nutze `abstract class` für Basisklassen mit gemeinsamem Verhalten

### Utility Types (bevorzugte Muster)
- `Partial<T>` für optionale Updates (z.B. PATCH-Payloads)
- `Omit<T, K>` um interne/berechnete Felder aus öffentlichen Typen auszuschließen
- `Pick<T, K>` für reduzierte Listenansichten
- `Record<K, V>` statt `{ [key: string]: V }` für typisierte Objekte
- `ReturnType<typeof fn>` für abgeleitete Typen

### Verbotene Muster
- Kein `any` – nicht einmal als temporärer Platzhalter
- Keine `// @ts-ignore` oder `// @ts-expect-error` ohne Kommentar warum
- Keine nicht-null Assertions (`!`) ohne Kommentar
- Kein `Function` als Typ – verwende `() => void` oder `Callable`
- Kein `Object` als Typ – verwende `object` oder ein Interface

---

## SCSS – Regeln & Konventionen

### Module-System
- Verwende ausschließlich `@use` und `@forward` – kein `@import` (deprecated in Dart Sass)
- Barrel-Dateien mit `@forward` erstellen (z.B. `styles/_index.scss`)
- Namespaces bei `@use` explizit benennen: `@use "variables" as vars`
- Sass-Module aus der Standardbibliothek über `@use "sass:math"`, `@use "sass:color"` einbinden

### Variablen
- SCSS-Variablen (`$var`) für Berechnung und Sass-Logik verwenden
- CSS Custom Properties (`--var`) für Themes und dynamische Laufzeitwerte verwenden
- Keine globalen SCSS-Variablen ohne Namespace in `@use`-Kontext

### Nesting
- Maximale Nesting-Tiefe: 3 Ebenen
- BEM mit `&`-Operator umsetzen: `&__element`, `&--modifier`
- Keine Selektoren-Ketten die tiefer als Block > Element gehen (kein `.block__el__sub`)
- `&:hover`, `&:focus`, `&::before` direkt im Element-Block nesten

### Mixins & Functions
- Mixins für wiederverwendbare CSS-Blöcke mit oder ohne Parameter
- `@extend` nur mit Placeholder-Selektoren (`%placeholder`)
- Eigene Funktionen für Berechnungen (z.B. `rem()`, Farb-Funktionen)
- Responsive Breakpoints immer über einen zentralen Mixin steuern

### Verbotene Muster
- Kein `@import` (veraltet)
- Kein unkontrolliertes Nesting über 3 Ebenen
- Keine `!important` außer bei Utility-Klassen mit expliziter Absicht
- Keine fest codierten Farb- oder Spacing-Werte – immer über Variablen
