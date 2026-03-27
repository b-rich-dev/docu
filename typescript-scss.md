# TypeScript & SCSS – Dokumentation

> Version: TypeScript 5.x · SCSS (Dart Sass 1.x) · Stand: März 2026

---

## Inhaltsverzeichnis

- [TypeScript](#typescript)
  - [Typen & Typannotationen](#typen--typannotationen)
  - [Interfaces & Type Aliases](#interfaces--type-aliases)
  - [Generics](#generics)
  - [Enums](#enums)
  - [Klassen](#klassen)
  - [Funktionen](#funktionen)
  - [Utility Types](#utility-types)
  - [Type Narrowing & Guards](#type-narrowing--guards)
  - [Decorators](#decorators)
  - [tsconfig.json Grundlagen](#tsconfigjson-grundlagen)
- [SCSS](#scss)
  - [Variablen & Custom Properties](#variablen--custom-properties)
  - [Nesting](#nesting)
  - [Mixins](#mixins)
  - [Extend / Placeholder](#extend--placeholder)
  - [@use & @forward](#use--forward)
  - [Funktionen & @each / @for](#funktionen--each--for)
  - [BEM-Konvention](#bem-konvention)

---

## TypeScript

### Typen & Typannotationen

| Typ | Beispiel |
|---|---|
| `string` | `let name: string = "Alice"` |
| `number` | `let age: number = 30` |
| `boolean` | `let active: boolean = true` |
| `any` | Nicht verwenden – deaktiviert Typprüfung |
| `unknown` | Sicheres Äquivalent zu `any` – erfordert Typprüfung |
| `never` | Funktion, die niemals zurückgibt |
| `void` | Funktion ohne Rückgabewert |
| `null` / `undefined` | Nur mit `strictNullChecks: true` relevant |
| Array | `string[]` oder `Array<string>` |
| Tuple | `[string, number]` |
| Union | `string \| number` |
| Intersection | `TypeA & TypeB` |
| Literal | `"left" \| "right" \| "center"` |

```ts
// Union Type
function formatId(id: string | number): string {
  return `ID-${id}`;
}

// Literal Type
type Direction = "up" | "down" | "left" | "right";
let move: Direction = "up";

// Tuple
const point: [number, number] = [10, 20];

// Optional & Default Parameter
function greet(name: string, greeting: string = "Hallo"): string {
  return `${greeting}, ${name}!`;
}
```

---

### Interfaces & Type Aliases

```ts
// Interface – erweiterbar mit extends
interface User {
  id: number;
  name: string;
  email?: string; // optional
  readonly createdAt: Date; // nur lesbar
}

interface AdminUser extends User {
  role: "admin" | "superadmin";
}

// Type Alias – flexibler, auch für Unions/Intersections
type ID = string | number;

type ApiResponse<T> = {
  data: T;
  status: number;
  message: string;
};

// Interface vs. Type: Interfaces können gemergt werden (Declaration Merging)
interface Config {
  debug: boolean;
}
interface Config {
  version: string; // wird automatisch zusammengeführt
}
```

**Wann was verwenden:**  
- `interface` → Objekt-Shapes, Klassen-Kontrakte  
- `type` → Unions, Intersections, berechnete Typen

---

### Generics

```ts
// Generische Funktion
function identity<T>(value: T): T {
  return value;
}

// Generische Klasse
class Stack<T> {
  private items: T[] = [];

  push(item: T): void {
    this.items.push(item);
  }

  pop(): T | undefined {
    return this.items.pop();
  }
}

// Constraint mit extends
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Mehrere Typ-Parameter
function merge<T extends object, U extends object>(a: T, b: U): T & U {
  return { ...a, ...b };
}

const merged = merge({ name: "Alice" }, { age: 30 });
// Typ: { name: string } & { age: number }
```

---

### Enums

```ts
// Numeric Enum (Standard)
enum Status {
  Pending,      // 0
  Active,       // 1
  Inactive,     // 2
}

// String Enum (empfohlen – lesbar im Debug/JSON)
enum Role {
  Admin = "ADMIN",
  User = "USER",
  Guest = "GUEST",
}

// Const Enum – wird zur Kompilierzeit aufgelöst (kein Runtime-Objekt)
const enum Direction {
  Up = "UP",
  Down = "DOWN",
}

const role: Role = Role.Admin;
console.log(role); // "ADMIN"
```

> **Tipp:** Für einfache Fälle ist `type Role = "ADMIN" | "USER"` oft besser als Enum.

---

### Klassen

```ts
class Animal {
  // Kurzschreibweise: Parameter-Properties
  constructor(
    private name: string,
    protected age: number,
    public readonly species: string,
  ) {}

  speak(): string {
    return `${this.name} macht ein Geräusch.`;
  }
}

class Dog extends Animal {
  constructor(name: string, age: number) {
    super(name, age, "Hund");
  }

  speak(): string {
    return `${super.speak()} Wuff!`;
  }
}

// Abstract Class
abstract class Shape {
  abstract getArea(): number;

  describe(): string {
    return `Fläche: ${this.getArea()} cm²`;
  }
}

// Interface implementieren
interface Serializable {
  toJSON(): string;
}

class Circle extends Shape implements Serializable {
  constructor(private radius: number) {
    super();
  }

  getArea(): number {
    return Math.PI * this.radius ** 2;
  }

  toJSON(): string {
    return JSON.stringify({ radius: this.radius });
  }
}
```

---

### Funktionen

```ts
// Funktionstyp
type MathFn = (a: number, b: number) => number;

const add: MathFn = (a, b) => a + b;

// Overloads
function format(value: string): string;
function format(value: number, decimals: number): string;
function format(value: string | number, decimals?: number): string {
  if (typeof value === "number") {
    return value.toFixed(decimals ?? 2);
  }
  return value.trim();
}

// Rest-Parameter
function sum(...numbers: number[]): number {
  return numbers.reduce((acc, n) => acc + n, 0);
}

// Async / Await
async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error("Fehler beim Laden");
  return response.json() as Promise<User>;
}
```

---

### Utility Types

| Utility Type | Beschreibung |
|---|---|
| `Partial<T>` | Alle Felder optional |
| `Required<T>` | Alle Felder erforderlich |
| `Readonly<T>` | Alle Felder readonly |
| `Pick<T, K>` | Nur ausgewählte Felder |
| `Omit<T, K>` | Felder ausschließen |
| `Record<K, V>` | Objekt mit definierten Schlüsseln |
| `Exclude<T, U>` | Typen aus Union entfernen |
| `Extract<T, U>` | Typen aus Union behalten |
| `NonNullable<T>` | `null` und `undefined` entfernen |
| `ReturnType<T>` | Rückgabetyp einer Funktion |
| `Parameters<T>` | Parameter-Typen einer Funktion |
| `Awaited<T>` | Aufgelöster Typ eines Promise |

```ts
interface Product {
  id: number;
  name: string;
  price: number;
  description: string;
}

// Partielles Update
type ProductUpdate = Partial<Product>;

// Nur für Listen
type ProductListItem = Pick<Product, "id" | "name" | "price">;

// Ohne interne Felder
type PublicProduct = Omit<Product, "id">;

// Schlüssel-Wert-Map
type CategoryMap = Record<string, Product[]>;

// ReturnType
async function loadProduct() {
  return { id: 1, name: "Laptop" };
}
type LoadedProduct = Awaited<ReturnType<typeof loadProduct>>;
```

---

### Type Narrowing & Guards

```ts
// typeof
function process(value: string | number) {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return value.toFixed(2);
}

// instanceof
function handleError(error: unknown) {
  if (error instanceof Error) {
    console.error(error.message);
  }
}

// in-Operator
interface Cat { meow(): void }
interface Dog { bark(): void }

function makeNoise(animal: Cat | Dog) {
  if ("meow" in animal) {
    animal.meow();
  } else {
    animal.bark();
  }
}

// Type Predicate (Custom Guard)
function isString(value: unknown): value is string {
  return typeof value === "string";
}

// Discriminated Union
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "rect"; width: number; height: number };

function getArea(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "rect":
      return shape.width * shape.height;
  }
}
```

---

### Decorators

> Decorators erfordern `"experimentalDecorators": true` in `tsconfig.json`.  
> In Angular sind sie Standard-Bestandteil.

```ts
// Klassen-Decorator
function Sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

@Sealed
class BankAccount {
  constructor(public balance: number) {}
}

// Methoden-Decorator
function Log(
  target: object,
  propertyKey: string,
  descriptor: PropertyDescriptor,
) {
  const original = descriptor.value;
  descriptor.value = function (...args: unknown[]) {
    console.log(`Aufruf: ${propertyKey}(${args})`);
    return original.apply(this, args);
  };
  return descriptor;
}

class Service {
  @Log
  doWork(id: number): void {
    console.log(`Arbeit für ID ${id}`);
  }
}
```

---

### tsconfig.json Grundlagen

```json
{
  "compilerOptions": {
    "target": "ES2022",           // Ziel-JavaScript-Version
    "module": "ESNext",           // Modul-System
    "moduleResolution": "bundler",// Für Vite/Webpack/ESBuild
    "lib": ["ES2022", "DOM"],     // Verfügbare Typen
    "strict": true,               // Alle strict-Checks aktivieren
    "strictNullChecks": true,     // null/undefined explizit behandeln
    "noImplicitAny": true,        // Kein implizites any
    "noUncheckedIndexedAccess": true, // Array-Zugriffe prüfen
    "exactOptionalPropertyTypes": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]            // Pfad-Aliase
    },
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "skipLibCheck": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

**Wichtige strict-Optionen im Überblick:**

| Option | Effekt |
|---|---|
| `strict` | Aktiviert alle unten stehenden Optionen auf einmal |
| `strictNullChecks` | `null`/`undefined` nicht mehr silent zuweisbar |
| `noImplicitAny` | Typ muss immer ableitbar sein |
| `strictFunctionTypes` | Kovarianz-Fehler bei Funktionstypen |
| `useUnknownInCatchVariables` | `catch (e)` → `e` ist `unknown` statt `any` |

---

## SCSS

### Variablen & Custom Properties

```scss
// SCSS-Variablen (Sass-intern, nur zur Kompilierzeit)
$primary: #3b82f6;
$spacing-base: 8px;
$border-radius: 4px;

// CSS Custom Properties (Laufzeit, z. B. für Theme-Switching)
:root {
  --color-primary: #{$primary};
  --spacing-sm: #{$spacing-base};
  --spacing-md: #{$spacing-base * 2};
  --spacing-lg: #{$spacing-base * 3};
}

.button {
  background: var(--color-primary);
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: $border-radius;
}
```

> **Tipp:** SCSS-Variablen für Berechnungen und Logik nutzen, CSS Custom Properties für Themes und dynamische Werte.

---

### Nesting

```scss
// Standard-Nesting (BEM-kompatibel mit &)
.card {
  background: white;
  border-radius: 8px;

  &__header {         // .card__header
    font-weight: bold;
    padding: 16px;
  }

  &__body {           // .card__body
    padding: 16px;
  }

  &--featured {       // .card--featured
    border: 2px solid var(--color-primary);
  }

  &:hover {           // .card:hover
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  // Pseudo-Elemente
  &::before {
    content: "";
    display: block;
  }

  // Media Query innerhalb des Selektors
  @media (max-width: 768px) {
    border-radius: 0;
  }
}
```

---

### Mixins

```scss
// Mixin definieren
@mixin flex-center($direction: row) {
  display: flex;
  flex-direction: $direction;
  align-items: center;
  justify-content: center;
}

@mixin responsive($breakpoint) {
  @if $breakpoint == "sm" {
    @media (max-width: 640px) { @content; }
  } @else if $breakpoint == "md" {
    @media (max-width: 768px) { @content; }
  } @else if $breakpoint == "lg" {
    @media (max-width: 1024px) { @content; }
  }
}

@mixin truncate($lines: 1) {
  @if $lines == 1 {
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  } @else {
    display: -webkit-box;
    -webkit-line-clamp: $lines;
    -webkit-box-orient: vertical;
    overflow: hidden;
  }
}

// Mixin anwenden
.hero {
  @include flex-center(column);

  @include responsive("md") {
    padding: 16px;
  }
}

.title {
  @include truncate(2);
}
```

---

### Extend / Placeholder

```scss
// Placeholder – wird nicht direkt ausgegeben
%button-base {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: opacity 0.2s;

  &:hover {
    opacity: 0.85;
  }
}

.btn-primary {
  @extend %button-base;
  background: var(--color-primary);
  color: white;
}

.btn-secondary {
  @extend %button-base;
  background: transparent;
  border: 1px solid var(--color-primary);
  color: var(--color-primary);
}
```

> **Mixin vs. Extend:**  
> - `@extend` → für gleiche CSS-Ausgabe ohne Parameter → erzeugt Mehrfach-Selektoren  
> - `@mixin` → wenn Parameter oder `@content` gebraucht wird  
> - Im Zweifel: Mixin bevorzugen (kein unerwartetes Selektor-Verhalten)

---

### @use & @forward

```scss
// _variables.scss
$primary: #3b82f6;
$gray-100: #f3f4f6;

// _mixins.scss
@use "variables" as v;

@mixin card-shadow {
  box-shadow: 0 2px 8px rgba(v.$primary, 0.15);
}

// main.scss – @use statt @import (veraltet!)
@use "variables" as vars;
@use "mixins" as mix;

.button {
  background: vars.$primary;
  @include mix.card-shadow;
}
```

```scss
// _index.scss (Barrel-Datei mit @forward)
@forward "variables";
@forward "mixins";
@forward "functions";

// In anderen Dateien:
@use "styles/index" as s;

.component {
  color: s.$primary;
}
```

> **Wichtig:** `@import` ist veraltet (deprecated) und wird in Dart Sass entfernt. Immer `@use`/`@forward` verwenden.

---

### Funktionen & @each / @for

```scss
// Eigene Funktion
@use "sass:math";
@use "sass:color";

@function rem($px, $base: 16) {
  @return math.div($px, $base) * 1rem;
}

@function lighten-custom($color, $amount) {
  @return color.adjust($color, $lightness: $amount);
}

// @each – über Liste/Map iterieren
$sizes: (sm: 8px, md: 16px, lg: 24px, xl: 32px);

@each $name, $value in $sizes {
  .p-#{$name} { padding: $value; }
  .m-#{$name} { margin: $value; }
  .gap-#{$name} { gap: $value; }
}

// @for – numerische Iteration
@for $i from 1 through 12 {
  .col-#{$i} {
    width: math.percentage(math.div($i, 12));
  }
}

// Anwendung
.title {
  font-size: rem(24);    // 1.5rem
  font-size: rem(32);    // 2rem
}
```

---

### BEM-Konvention

**BEM** = Block, Element, Modifier  
Schema: `.block__element--modifier`

```scss
// Block
.navigation {
  display: flex;
  gap: 16px;

  // Element
  &__item {
    list-style: none;
  }

  &__link {
    color: inherit;
    text-decoration: none;

    // Modifier
    &--active {
      color: var(--color-primary);
      font-weight: bold;
    }

    &--disabled {
      opacity: 0.4;
      pointer-events: none;
    }
  }

  // Block-Modifier
  &--vertical {
    flex-direction: column;
  }
}
```

**Ausgabe:**
```css
.navigation { }
.navigation__item { }
.navigation__link { }
.navigation__link--active { }
.navigation__link--disabled { }
.navigation--vertical { }
```

**Regeln:**
- Elemente kennen nur ihren Block, nicht andere Elemente
- Max. 1 Ebene Tiefe (kein `.block__element__subelement`)
- Modifier beschreiben Zustand oder Variante, nie Layout
- Für Layout → eigene Layout-Klassen (`.layout-grid`, `.stack`)
