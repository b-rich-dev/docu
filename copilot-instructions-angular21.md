---
# Copilot-Anweisungen: Angular 21
# Kopiere diesen Block in: .github/copilot-instructions.md
# oder in: .vscode/<name>.instructions.md (mit applyTo-Frontmatter)
# Version: Angular 21 · TypeScript 5.x · Stand: März 2026
---

## Angular 21 – Regeln & Konventionen

### Komponenten – Standalone (Pflicht)
- Alle Komponenten, Pipes und Direktiven sind `standalone: true` – kein `NgModule`
- Es werden keine `NgModule` mehr erstellt – weder `AppModule` noch Feature-Module
- `standalone: true` muss nicht mehr explizit angegeben werden (Standard ab Angular 19), aber zur Klarheit beibehalten
- Imports in Komponenten auf das Minimum beschränken – nur was wirklich verwendet wird

### Reaktivität – Signals bevorzugt
- Verwende `signal()`, `computed()`, `effect()` für lokalen State
- Bevorzuge `input()` statt `@Input()`
- Bevorzuge `output()` statt `@Output()` + `new EventEmitter()`
- Für Async/Observable → `toSignal()` aus `@angular/core/rxjs-interop` verwenden
- `toSignal()` immer mit `initialValue` aufrufen um `undefined`-Typen zu vermeiden
- Verwende `signal.asReadonly()` für öffentlich lesbare Signals in Services

### Template-Syntax – Neue Control Flow (Pflicht)
- Verwende `@if` / `@else if` / `@else` statt `*ngIf`
- Verwende `@for ... track` statt `*ngFor` – `track` ist Pflicht
- Verwende `@switch` / `@case` / `@default` statt `[ngSwitch]`
- Verwende `@defer` für schwere Komponenten (Lazy Loading im Template)
- CommonModule-Imports sind durch die neue Syntax überflüssig

### Dependency Injection
- Verwende `inject()` statt Konstruktor-Injektion für alle neuen Dateien
- Services mit `providedIn: 'root'` als Singleton bereitstellen
- Feature-spezifische Services auf Route-Ebene providieren: `providers: [MyService]` in der Route
- `DestroyRef` + `takeUntilDestroyed()` statt `Subject` + `takeUntil` für Subscriptions

### Routing
- Alle Routes sind Lazy-Loaded: `loadComponent` für Einzelansichten, `loadChildren` für Feature-Routen
- Route-Params mit `input()` binden wenn `withComponentInputBinding()` in `provideRouter()` aktiviert ist
- Guards als Functional Guards implementieren (`CanActivateFn`, `CanMatchFn`)
- Resolver als Functional Resolvers
- Named Router Outlets vermeiden (schwer zu warten)

### Services & State
- Services sind zustandsbehaftet mit Signals (kein BehaviorSubject für einfachen State)
- `HttpClient` immer mit `inject(HttpClient)` einbinden
- Functional Interceptors statt Klassen-Interceptors (`HttpInterceptorFn`)
- `provideHttpClient(withInterceptors([myInterceptor]))` in `app.config.ts`

### Lifecycle
- `afterNextRender` statt `ngAfterViewInit` für SSR-sicheren DOM-Zugriff
- `ngOnDestroy` nur für manuelle Cleanups (z.B. `setInterval`, `addEventListener`)
- `DestroyRef` bevorzugen für Cleanup-Logik

### Projektstruktur
- `core/` – einmalige Services, Interceptors, Guards (nie in Komponenten-Ordnern)
- `shared/` – wiederverwendbare UI-Komponenten, Pipes, Direktiven
- `features/` – Feature-Bereiche mit eigenem `<feature>.routes.ts`
- Keine Deep-Imports aus anderen Features (`features/a` importiert nicht in `features/b`)

### Verbotene Muster
- Kein `NgModule` (auch kein `AppModule`, `SharedModule`, `CoreModule`)
- Kein `*ngIf`, `*ngFor`, `[ngSwitch]` – neue Control Flow Syntax verwenden
- Kein `@Output() clicked = new EventEmitter()` – verwende `output()`
- Kein `@Input() value` – verwende `input()` oder `input.required()`
- Kein `constructor(private service: MyService)` – verwende `inject()`
- Kein `ngOnDestroy` + Subject für Subscription-Cleanup – verwende `takeUntilDestroyed()`
- Keine direkten DOM-Manipulationen (`document.getElementById`) – ViewChild oder Renderer2 verwenden
