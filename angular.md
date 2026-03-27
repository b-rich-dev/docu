# Angular – Dokumentation

> Version: Angular 21 · Node.js 22+ · TypeScript 5.x · Stand: März 2026

---

## Inhaltsverzeichnis

- [Angular CLI](#angular-cli)
- [Projektstruktur](#projektstruktur)
- [Standalone Components](#standalone-components)
- [Templates & neue Control Flow Syntax](#templates--neue-control-flow-syntax)
- [Signals & Reaktivität](#signals--reaktivität)
- [Services & Dependency Injection](#services--dependency-injection)
- [Routing](#routing)
- [HttpClient](#httpclient)
- [Reactive Forms](#reactive-forms)
- [Pipes](#pipes)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Direktiven](#direktiven)

---

## Angular CLI

### Installation

```bash
npm install -g @angular/cli
ng version
```

### Projekt erstellen

```bash
ng new mein-projekt
# Optionen:
ng new mein-projekt --style=scss --routing=true --ssr=false
ng new mein-projekt --standalone   # Standard ab Angular 17+
```

### Wichtigste CLI-Befehle

| Befehl | Beschreibung |
|---|---|
| `ng serve` | Dev-Server starten (http://localhost:4200) |
| `ng serve --port 4201` | Anderen Port verwenden |
| `ng build` | Produktions-Build |
| `ng build --configuration production` | Explizit Production-Config |
| `ng test` | Unit-Tests mit Karma/Jest starten |
| `ng e2e` | End-to-End-Tests (Playwright/Cypress) |
| `ng lint` | ESLint ausführen |
| `ng update` | Abhängigkeiten aktualisieren |
| `ng add @angular/material` | Angular Material hinzufügen |
| `ng generate` | Code generieren (siehe unten) |

### Code generieren (`ng generate` / `ng g`)

```bash
# Komponente
ng g c components/header
ng g c pages/home --inline-template --inline-style

# Service
ng g s services/user

# Direktive
ng g d directives/highlight

# Pipe
ng g p pipes/format-date

# Guard
ng g guard guards/auth --implements CanActivate

# Resolver
ng g resolver resolvers/user

# Interface / Class / Enum
ng g interface models/user
ng g class models/product
ng g enum models/status

# Klare Pfade (empfohlen)
ng g c features/dashboard/components/chart --flat
```

> Ab Angular 21 sind alle generierten Elemente standardmäßig **Standalone** – kein `NgModule` mehr.

---

## Projektstruktur

```
src/
├── app/
│   ├── core/                 # Einmalige Services, Interceptors, Guards
│   │   ├── services/
│   │   ├── interceptors/
│   │   └── guards/
│   ├── shared/               # Wiederverwendbare UI-Komponenten, Pipes, Direktiven
│   │   ├── components/
│   │   ├── pipes/
│   │   └── directives/
│   ├── features/             # Feature-Bereiche (Lazy-Loaded)
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   ├── services/
│   │   │   ├── models/
│   │   │   └── dashboard.routes.ts
│   │   └── users/
│   ├── models/               # Globale Interfaces/Types
│   ├── app.component.ts
│   ├── app.config.ts         # App-Konfiguration (ersetzt AppModule)
│   └── app.routes.ts         # Root-Routes
├── assets/
├── styles/
│   ├── _variables.scss
│   ├── _mixins.scss
│   └── styles.scss
└── main.ts
```

---

## Standalone Components

Ab Angular 17 ist Standalone der Standard. Kein `NgModule` mehr erforderlich.

### main.ts

```ts
import { bootstrapApplication } from "@angular/platform-browser";
import { appConfig } from "./app/app.config";
import { AppComponent } from "./app/app.component";

bootstrapApplication(AppComponent, appConfig).catch(console.error);
```

### app.config.ts

```ts
import { ApplicationConfig, provideZoneChangeDetection } from "@angular/core";
import { provideRouter, withComponentInputBinding } from "@angular/router";
import { provideHttpClient, withInterceptors } from "@angular/common/http";
import { routes } from "./app.routes";
import { authInterceptor } from "./core/interceptors/auth.interceptor";

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),
  ],
};
```

### Komponente

```ts
import { Component, signal, computed, input, output } from "@angular/core";
import { CommonModule } from "@angular/common";
import { RouterLink } from "@angular/router";

@Component({
  selector: "app-user-card",
  standalone: true,
  imports: [RouterLink],
  template: `
    <div class="card">
      <h2>{{ user().name }}</h2>
      <p>{{ user().email }}</p>
      @if (isAdmin()) {
        <span class="badge">Admin</span>
      }
      <button (click)="onSelect()">Auswählen</button>
    </div>
  `,
  styleUrl: "./user-card.component.scss",
})
export class UserCardComponent {
  // Neu in Angular 17+: typed inputs mit input()
  user = input.required<User>();
  isAdmin = input(false);

  // Neu: output() statt @Output() + EventEmitter
  selected = output<User>();

  onSelect(): void {
    this.selected.emit(this.user());
  }
}
```

---

## Templates & neue Control Flow Syntax

> Ab Angular 17: `@if`, `@for`, `@switch` ersetzen `*ngIf`, `*ngFor`, `[ngSwitch]`

### @if

```html
@if (user()) {
  <div>Willkommen, {{ user()!.name }}!</div>
} @else if (isLoading()) {
  <app-spinner />
} @else {
  <p>Kein Benutzer gefunden.</p>
}
```

### @for

```html
@for (product of products(); track product.id) {
  <app-product-card [product]="product" />
} @empty {
  <p>Keine Produkte vorhanden.</p>
}
```

> `track` ist **Pflicht** bei `@for` und verbessert die Performance (wie `trackBy` bei `*ngFor`).

### @switch

```html
@switch (status()) {
  @case ("loading") {
    <app-spinner />
  }
  @case ("error") {
    <app-error-message [message]="errorMessage()" />
  }
  @case ("success") {
    <app-data-table [data]="data()" />
  }
  @default {
    <p>Unbekannter Status</p>
  }
}
```

### @defer (Lazy Loading von Komponenten)

```html
<!-- Komponente erst laden, wenn sie im Viewport sichtbar ist -->
@defer (on viewport) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="chart-skeleton" style="height: 300px"></div>
} @loading {
  <app-spinner />
} @error {
  <p>Fehler beim Laden des Charts.</p>
}
```

---

## Signals & Reaktivität

> Signals sind das neue reaktive Primitiv in Angular (ab v16, stabil ab v17).

```ts
import {
  signal,
  computed,
  effect,
  Signal,
  WritableSignal,
} from "@angular/core";

@Component({ /* ... */ })
export class CounterComponent {
  // Writable Signal
  count: WritableSignal<number> = signal(0);

  // Computed Signal – wird nur neu berechnet wenn count sich ändert
  doubled: Signal<number> = computed(() => this.count() * 2);

  // Effect – Seiteneffekte bei Signal-Änderungen
  constructor() {
    effect(() => {
      console.log(`Count ist jetzt: ${this.count()}`);
    });
  }

  increment(): void {
    this.count.update(c => c + 1);    // Funktional
    // oder:
    this.count.set(this.count() + 1); // Direkt setzen
  }

  reset(): void {
    this.count.set(0);
  }
}
```

### Signals in Services (globaler State)

```ts
import { Injectable, signal, computed } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CartService {
  private items = signal<CartItem[]>([]);

  // Öffentlich nur lesbar
  readonly cartItems = this.items.asReadonly();
  readonly total = computed(() =>
    this.items().reduce((sum, item) => sum + item.price * item.quantity, 0),
  );
  readonly count = computed(() => this.items().length);

  addItem(item: CartItem): void {
    this.items.update(current => [...current, item]);
  }

  removeItem(id: number): void {
    this.items.update(current => current.filter(i => i.id !== id));
  }
}
```

### toSignal & toObservable (Interop)

```ts
import { toSignal, toObservable } from "@angular/core/rxjs-interop";
import { HttpClient } from "@angular/common/http";

@Component({ /* ... */ })
export class UserListComponent {
  private http = inject(HttpClient);

  // Observable → Signal
  users = toSignal(
    this.http.get<User[]>("/api/users"),
    { initialValue: [] },
  );

  // Signal → Observable (für rxjs-Operatoren)
  searchTerm = signal("");
  searchTerm$ = toObservable(this.searchTerm);
}
```

---

## Services & Dependency Injection

```ts
import { Injectable, inject } from "@angular/core";
import { HttpClient } from "@angular/common/http";
import { Observable } from "rxjs";
import { map, catchError } from "rxjs/operators";

export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({
  providedIn: "root", // Singleton global verfügbar
})
export class UserService {
  private http = inject(HttpClient);
  private readonly apiUrl = "/api/users";

  getAll(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }

  getById(id: number): Observable<User> {
    return this.http.get<User>(`${this.apiUrl}/${id}`);
  }

  create(user: Omit<User, "id">): Observable<User> {
    return this.http.post<User>(this.apiUrl, user);
  }

  update(id: number, changes: Partial<User>): Observable<User> {
    return this.http.patch<User>(`${this.apiUrl}/${id}`, changes);
  }

  delete(id: number): Observable<void> {
    return this.http.delete<void>(`${this.apiUrl}/${id}`);
  }
}

// In Komponente konsumieren
@Component({ /* ... */ })
export class UserListComponent {
  private userService = inject(UserService);

  users = toSignal(this.userService.getAll(), { initialValue: [] });
}
```

### Interceptor (Functional – empfohlen ab Angular 15+)

```ts
import { HttpInterceptorFn } from "@angular/common/http";
import { inject } from "@angular/core";
import { AuthService } from "../services/auth.service";

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const auth = inject(AuthService);
  const token = auth.getToken();

  if (token) {
    const authReq = req.clone({
      setHeaders: { Authorization: `Bearer ${token}` },
    });
    return next(authReq);
  }

  return next(req);
};
```

---

## Routing

### app.routes.ts

```ts
import { Routes } from "@angular/router";
import { authGuard } from "./core/guards/auth.guard";

export const routes: Routes = [
  {
    path: "",
    redirectTo: "dashboard",
    pathMatch: "full",
  },
  {
    path: "dashboard",
    loadComponent: () =>
      import("./features/dashboard/dashboard.component").then(
        m => m.DashboardComponent,
      ),
    canActivate: [authGuard],
  },
  {
    path: "users",
    loadChildren: () =>
      import("./features/users/users.routes").then(m => m.usersRoutes),
    canActivate: [authGuard],
  },
  {
    path: "login",
    loadComponent: () =>
      import("./features/auth/login/login.component").then(
        m => m.LoginComponent,
      ),
  },
  {
    path: "**",
    loadComponent: () =>
      import("./shared/components/not-found/not-found.component").then(
        m => m.NotFoundComponent,
      ),
  },
];
```

### Route mit Input Binding (ab Angular 16)

```ts
// In app.config.ts:
provideRouter(routes, withComponentInputBinding())

// In der Komponente – keine ActivatedRoute mehr nötig!
@Component({ /* ... */ })
export class UserDetailComponent {
  id = input.required<string>(); // Wird automatisch aus :id-Parameter befüllt
}
```

### Functional Guard

```ts
import { CanActivateFn, Router } from "@angular/router";
import { inject } from "@angular/core";
import { AuthService } from "../services/auth.service";

export const authGuard: CanActivateFn = (route, state) => {
  const auth = inject(AuthService);
  const router = inject(Router);

  if (auth.isLoggedIn()) {
    return true;
  }

  return router.createUrlTree(["/login"], {
    queryParams: { returnUrl: state.url },
  });
};
```

---

## HttpClient

```ts
import { HttpClient, HttpParams, HttpErrorResponse } from "@angular/common/http";
import { inject } from "@angular/core";
import { catchError, throwError } from "rxjs";

@Injectable({ providedIn: "root" })
export class ProductService {
  private http = inject(HttpClient);

  // GET mit Query-Parametern
  search(query: string, page = 1): Observable<ProductPage> {
    const params = new HttpParams()
      .set("q", query)
      .set("page", page.toString())
      .set("limit", "20");

    return this.http
      .get<ProductPage>("/api/products", { params })
      .pipe(catchError(this.handleError));
  }

  // POST mit Body
  create(product: CreateProductDto): Observable<Product> {
    return this.http
      .post<Product>("/api/products", product)
      .pipe(catchError(this.handleError));
  }

  // PUT/PATCH
  update(id: number, dto: UpdateProductDto): Observable<Product> {
    return this.http
      .patch<Product>(`/api/products/${id}`, dto)
      .pipe(catchError(this.handleError));
  }

  // Datei-Upload
  upload(file: File): Observable<{ url: string }> {
    const formData = new FormData();
    formData.append("file", file);
    return this.http.post<{ url: string }>("/api/upload", formData);
  }

  private handleError(error: HttpErrorResponse) {
    const message =
      error.error instanceof ErrorEvent
        ? error.error.message
        : `Server Error: ${error.status}`;
    return throwError(() => new Error(message));
  }
}
```

---

## Reactive Forms

```ts
import {
  Component,
  inject,
} from "@angular/core";
import {
  FormBuilder,
  FormGroup,
  Validators,
  ReactiveFormsModule,
  AbstractControl,
  ValidationErrors,
} from "@angular/forms";

// Custom Validator
function emailDomainValidator(domain: string) {
  return (control: AbstractControl): ValidationErrors | null => {
    const value: string = control.value;
    if (!value) return null;
    return value.endsWith(`@${domain}`)
      ? null
      : { emailDomain: { required: domain, actual: value } };
  };
}

@Component({
  selector: "app-register-form",
  standalone: true,
  imports: [ReactiveFormsModule],
  template: `
    <form [formGroup]="form" (ngSubmit)="onSubmit()">
      <input formControlName="name" placeholder="Name" />
      @if (form.get('name')?.invalid && form.get('name')?.touched) {
        <span class="error">Name ist erforderlich (mind. 2 Zeichen)</span>
      }

      <input formControlName="email" type="email" placeholder="E-Mail" />

      <div formGroupName="passwordGroup">
        <input formControlName="password" type="password" />
        <input formControlName="confirm" type="password" />
        @if (form.get('passwordGroup')?.errors?.['mismatch']) {
          <span class="error">Passwörter stimmen nicht überein</span>
        }
      </div>

      <button type="submit" [disabled]="form.invalid">Registrieren</button>
    </form>
  `,
})
export class RegisterFormComponent {
  private fb = inject(FormBuilder);

  form: FormGroup = this.fb.group({
    name: ["", [Validators.required, Validators.minLength(2)]],
    email: ["", [Validators.required, Validators.email, emailDomainValidator("example.com")]],
    passwordGroup: this.fb.group(
      {
        password: ["", [Validators.required, Validators.minLength(8)]],
        confirm: ["", Validators.required],
      },
      { validators: this.passwordMatchValidator },
    ),
  });

  passwordMatchValidator(group: AbstractControl): ValidationErrors | null {
    const pw = group.get("password")?.value;
    const confirm = group.get("confirm")?.value;
    return pw === confirm ? null : { mismatch: true };
  }

  onSubmit(): void {
    if (this.form.valid) {
      console.log(this.form.value);
    } else {
      this.form.markAllAsTouched();
    }
  }
}
```

---

## Pipes

### Eingebaute Pipes

| Pipe | Beispiel | Ausgabe |
|---|---|---|
| `date` | `{{ date \| date:'dd.MM.yyyy' }}` | `27.03.2026` |
| `currency` | `{{ 29.99 \| currency:'EUR':'symbol':'1.2-2' }}` | `€29,99` |
| `decimal` | `{{ 1234.5 \| number:'1.2-2' }}` | `1.234,50` |
| `percent` | `{{ 0.75 \| percent:'1.0-1' }}` | `75%` |
| `uppercase` | `{{ 'hallo' \| uppercase }}` | `HALLO` |
| `lowercase` | `{{ 'HALLO' \| lowercase }}` | `hallo` |
| `slice` | `{{ [1,2,3,4] \| slice:1:3 }}` | `[2,3]` |
| `json` | `{{ obj \| json }}` | JSON-String |
| `keyvalue` | `@for (item of obj \| keyvalue; ...)` | Schlüssel-Wert-Paare |
| `async` | `{{ observable$ \| async }}` | Automatisches Subscribe |

### Custom Pipe

```ts
import { Pipe, PipeTransform } from "@angular/core";

@Pipe({
  name: "truncate",
  standalone: true,
  pure: true, // Standard – nur neu berechnen wenn Input sich ändert
})
export class TruncatePipe implements PipeTransform {
  transform(value: string, maxLength = 50, ellipsis = "..."): string {
    if (!value || value.length <= maxLength) return value;
    return value.slice(0, maxLength).trimEnd() + ellipsis;
  }
}

// Verwendung:
// {{ longText | truncate:100 }}
// {{ longText | truncate:50:'…' }}
```

---

## Lifecycle Hooks

| Hook | Wann | Wichtig für |
|---|---|---|
| `ngOnInit` | Nach erster Input-Bindung | Daten laden, Service-Calls |
| `ngOnChanges` | Wenn Inputs sich ändern | Auf Input-Änderungen reagieren |
| `ngAfterViewInit` | Nach View-Initialisierung | DOM-Zugriff, ViewChild |
| `ngOnDestroy` | Vor Zerstörung | Subscriptions beenden, Cleanup |
| `afterNextRender` | Nach erstem Render (neu) | Browser-APIs (SSR-sicher) |
| `afterRender` | Nach jedem Render (neu) | Animations, Canvas |

```ts
import {
  Component,
  OnInit,
  OnDestroy,
  OnChanges,
  SimpleChanges,
  input,
  afterNextRender,
  inject,
  DestroyRef,
} from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";

@Component({ /* ... */ })
export class ExampleComponent implements OnInit, OnChanges, OnDestroy {
  userId = input.required<number>();

  private destroyRef = inject(DestroyRef);
  private userService = inject(UserService);

  constructor() {
    // afterNextRender statt ngAfterViewInit für SSR-sicheren Browser-Zugriff
    afterNextRender(() => {
      // DOM ist hier garantiert verfügbar
    });
  }

  ngOnInit(): void {
    this.userService
      .getById(this.userId())
      .pipe(takeUntilDestroyed(this.destroyRef)) // Automatisches Unsubscribe
      .subscribe(user => console.log(user));
  }

  ngOnChanges(changes: SimpleChanges): void {
    if (changes["userId"]) {
      console.log("UserId changed:", changes["userId"].currentValue);
    }
  }

  ngOnDestroy(): void {
    // Für manuelle Cleanups (z. B. setInterval, addEventListener)
  }
}
```

> **Tipp:** `takeUntilDestroyed(this.destroyRef)` aus `@angular/core/rxjs-interop` ersetzt `Subject` + `takeUntil` Pattern.

---

## Direktiven

### Attribute-Direktive

```ts
import {
  Directive,
  HostBinding,
  HostListener,
  input,
} from "@angular/core";

@Directive({
  selector: "[appHighlight]",
  standalone: true,
})
export class HighlightDirective {
  appHighlight = input("yellow");

  @HostBinding("style.backgroundColor")
  backgroundColor = "";

  @HostListener("mouseenter")
  onMouseEnter(): void {
    this.backgroundColor = this.appHighlight();
  }

  @HostListener("mouseleave")
  onMouseLeave(): void {
    this.backgroundColor = "";
  }
}

// Verwendung: <p appHighlight="lightblue">Hover mich!</p>
```

### Strukturelle Direktive

```ts
import { Directive, TemplateRef, ViewContainerRef, input, effect } from "@angular/core";

@Directive({
  selector: "[appIfRole]",
  standalone: true,
})
export class IfRoleDirective {
  appIfRole = input.required<string>();

  constructor(
    private templateRef: TemplateRef<unknown>,
    private viewContainer: ViewContainerRef,
    private authService: AuthService,
  ) {
    effect(() => {
      if (this.authService.hasRole(this.appIfRole())) {
        this.viewContainer.createEmbeddedView(this.templateRef);
      } else {
        this.viewContainer.clear();
      }
    });
  }
}

// Verwendung: <button *appIfRole="'admin'">Löschen</button>
```
