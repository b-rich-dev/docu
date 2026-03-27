# Django – Dokumentation

> Version: Django 5.x · Python 3.12 · Stand: März 2026

---

## Inhaltsverzeichnis

- [Setup & Installation](#setup--installation)
- [Projektstruktur](#projektstruktur)
- [settings.py Grundstruktur](#settingspy-grundstruktur)
- [Models](#models)
- [Migrations](#migrations)
- [Views – Function-Based (FBV)](#views--function-based-fbv)
- [Views – Class-Based (CBV)](#views--class-based-cbv)
- [URLs & Router](#urls--router)
- [Templates](#templates)
- [Forms](#forms)
- [Admin](#admin)
- [QuerySet-API](#queryset-api)
- [Signals](#signals)
- [Middleware](#middleware)
- [Management Commands](#management-commands)

---

## Setup & Installation

```bash
# Virtuelle Umgebung erstellen (empfohlen)
python -m venv .venv

# Aktivieren
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# Django installieren
pip install django

# Versions-Check
python -m django --version

# Abhängigkeiten sichern
pip freeze > requirements.txt

# Aus requirements.txt installieren
pip install -r requirements.txt
```

### Neues Projekt starten

```bash
# Projektstruktur erstellen
django-admin startproject meinprojekt .
# Der Punkt (.) verhindert doppelte Verschachtelung!

# App erstellen
python manage.py startapp accounts
python manage.py startapp products

# Dev-Server starten
python manage.py runserver
# Anderen Port:
python manage.py runserver 8080

# Erste Migrationen ausführen
python manage.py migrate

# Superuser erstellen
python manage.py createsuperuser

# Shell starten
python manage.py shell
```

---

## Projektstruktur

```
meinprojekt/
├── meinprojekt/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py           # Root-URL-Konfiguration
│   ├── wsgi.py           # WSGI-Einstiegspunkt (z. B. Gunicorn)
│   └── asgi.py           # ASGI-Einstiegspunkt (z. B. Daphne/Uvicorn)
├── accounts/             # Custom-App
│   ├── migrations/
│   ├── templates/
│   │   └── accounts/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── products/
├── templates/            # Globale Templates
├── static/               # Statische Dateien
├── media/                # Upload-Dateien
├── requirements.txt
└── manage.py
```

---

## settings.py Grundstruktur

```python
from pathlib import Path
import os

BASE_DIR = Path(__file__).resolve().parent.parent

# In Produktion: aus Umgebungsvariablen laden!
SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "dev-fallback-key")
DEBUG = os.environ.get("DEBUG", "True") == "True"
ALLOWED_HOSTS = os.environ.get("ALLOWED_HOSTS", "localhost,127.0.0.1").split(",")

INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Eigene Apps
    "accounts",
    "products",
]

MIDDLEWARE = [
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
    "django.contrib.messages.middleware.MessageMiddleware",
    "django.middleware.clickjacking.XFrameOptionsMiddleware",
]

ROOT_URLCONF = "meinprojekt.urls"

TEMPLATES = [
    {
        "BACKEND": "django.template.backends.django.DjangoTemplates",
        "DIRS": [BASE_DIR / "templates"],
        "APP_DIRS": True,
        "OPTIONS": {
            "context_processors": [
                "django.template.context_processors.request",
                "django.contrib.auth.context_processors.auth",
                "django.contrib.messages.context_processors.messages",
            ],
        },
    },
]

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}

# PostgreSQL (Produktion)
# DATABASES = {
#     "default": {
#         "ENGINE": "django.db.backends.postgresql",
#         "NAME": os.environ.get("DB_NAME"),
#         "USER": os.environ.get("DB_USER"),
#         "PASSWORD": os.environ.get("DB_PASSWORD"),
#         "HOST": os.environ.get("DB_HOST", "localhost"),
#         "PORT": os.environ.get("DB_PORT", "5432"),
#     }
# }

LANGUAGE_CODE = "de-de"
TIME_ZONE = "Europe/Berlin"
USE_I18N = True
USE_TZ = True

STATIC_URL = "/static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
STATIC_ROOT = BASE_DIR / "staticfiles"  # Für collectstatic

MEDIA_URL = "/media/"
MEDIA_ROOT = BASE_DIR / "media"

DEFAULT_AUTO_FIELD = "django.db.models.BigAutoField"
AUTH_USER_MODEL = "accounts.User"  # Custom User Model (falls verwendet)
```

---

## Models

```python
from django.db import models
from django.contrib.auth.models import AbstractUser
from django.utils.translation import gettext_lazy as _


# Custom User Model (immer frühzeitig definieren!)
class User(AbstractUser):
    email = models.EmailField(_("E-Mail"), unique=True)
    avatar = models.ImageField(upload_to="avatars/", blank=True, null=True)

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["username"]

    class Meta:
        verbose_name = _("Benutzer")
        verbose_name_plural = _("Benutzer")

    def __str__(self) -> str:
        return self.email


class Category(models.Model):
    name = models.CharField(max_length=100)
    slug = models.SlugField(unique=True)
    parent = models.ForeignKey(
        "self",
        on_delete=models.SET_NULL,
        null=True,
        blank=True,
        related_name="children",
    )

    class Meta:
        ordering = ["name"]
        verbose_name_plural = "Categories"

    def __str__(self) -> str:
        return self.name


class Product(models.Model):
    class Status(models.TextChoices):
        DRAFT = "draft", _("Entwurf")
        PUBLISHED = "published", _("Veröffentlicht")
        ARCHIVED = "archived", _("Archiviert")

    name = models.CharField(max_length=200)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    stock = models.PositiveIntegerField(default=0)
    status = models.CharField(
        max_length=20,
        choices=Status.choices,
        default=Status.DRAFT,
    )
    category = models.ForeignKey(
        Category,
        on_delete=models.PROTECT,  # Verhindert Löschen wenn Produkte zugeordnet
        related_name="products",
    )
    tags = models.ManyToManyField("Tag", blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]
        indexes = [
            models.Index(fields=["slug"]),
            models.Index(fields=["status", "created_at"]),
        ]

    def __str__(self) -> str:
        return self.name

    @property
    def is_available(self) -> bool:
        return self.status == self.Status.PUBLISHED and self.stock > 0


class Tag(models.Model):
    name = models.CharField(max_length=50, unique=True)

    def __str__(self) -> str:
        return self.name
```

**Wichtige Field-Typen:**

| Field | Beschreibung |
|---|---|
| `CharField(max_length=n)` | Kurzer Text |
| `TextField()` | Langer Text |
| `EmailField()` | E-Mail-Validierung |
| `SlugField()` | URL-freundlicher Text |
| `IntegerField()` | Ganzzahl |
| `DecimalField(max_digits, decimal_places)` | Genaue Dezimalzahl |
| `BooleanField()` | True/False |
| `DateField()` | Datum |
| `DateTimeField()` | Datum + Zeit |
| `ImageField(upload_to)` | Bild-Upload |
| `FileField(upload_to)` | Datei-Upload |
| `ForeignKey(Model, on_delete)` | 1:n Beziehung |
| `ManyToManyField(Model)` | n:m Beziehung |
| `OneToOneField(Model, on_delete)` | 1:1 Beziehung |

**on_delete-Optionen:**
- `CASCADE` – verknüpfte Objekte mitlöschen
- `PROTECT` – Löschen verhindern solange Verknüpfungen existieren
- `SET_NULL` – Feld auf NULL setzen (muss `null=True` haben)
- `SET_DEFAULT` – Feld auf default setzen

---

## Migrations

```bash
# Neue Migrationen erstellen (nach Model-Änderungen)
python manage.py makemigrations
python manage.py makemigrations accounts  # Nur für bestimmte App

# Migrationen anwenden
python manage.py migrate
python manage.py migrate accounts         # Nur für App
python manage.py migrate accounts 0002   # Zu bestimmter Migration

# Migration rückgängig machen
python manage.py migrate accounts 0001   # Auf Version zurück

# Migrations-Status anzeigen
python manage.py showmigrations

# SQL einer Migration anzeigen
python manage.py sqlmigrate accounts 0002

# Fake-Migration (bereits manuell durchgeführte Änderungen markieren)
python manage.py migrate --fake accounts 0002
```

---

## Views – Function-Based (FBV)

```python
from django.shortcuts import render, get_object_or_404, redirect
from django.contrib.auth.decorators import login_required, permission_required
from django.http import HttpRequest, HttpResponse, JsonResponse
from django.views.decorators.http import require_http_methods
from .models import Product
from .forms import ProductForm


def product_list(request: HttpRequest) -> HttpResponse:
    products = Product.objects.filter(status="published").select_related("category")
    return render(request, "products/list.html", {"products": products})


def product_detail(request: HttpRequest, slug: str) -> HttpResponse:
    product = get_object_or_404(Product, slug=slug, status="published")
    return render(request, "products/detail.html", {"product": product})


@login_required
@require_http_methods(["GET", "POST"])
def product_create(request: HttpRequest) -> HttpResponse:
    if request.method == "POST":
        form = ProductForm(request.POST, request.FILES)
        if form.is_valid():
            product = form.save(commit=False)
            product.save()
            return redirect("products:detail", slug=product.slug)
    else:
        form = ProductForm()
    return render(request, "products/form.html", {"form": form})


@login_required
def product_update(request: HttpRequest, pk: int) -> HttpResponse:
    product = get_object_or_404(Product, pk=pk)
    form = ProductForm(request.POST or None, request.FILES or None, instance=product)
    if form.is_valid():
        form.save()
        return redirect("products:detail", slug=product.slug)
    return render(request, "products/form.html", {"form": form, "product": product})


@login_required
@require_http_methods(["POST"])
def product_delete(request: HttpRequest, pk: int) -> HttpResponse:
    product = get_object_or_404(Product, pk=pk)
    product.delete()
    return redirect("products:list")
```

---

## Views – Class-Based (CBV)

```python
from django.views.generic import (
    ListView,
    DetailView,
    CreateView,
    UpdateView,
    DeleteView,
)
from django.contrib.auth.mixins import LoginRequiredMixin, PermissionRequiredMixin
from django.urls import reverse_lazy
from .models import Product
from .forms import ProductForm


class ProductListView(ListView):
    model = Product
    template_name = "products/list.html"
    context_object_name = "products"
    paginate_by = 20

    def get_queryset(self):
        qs = super().get_queryset().filter(status="published")
        query = self.request.GET.get("q")
        if query:
            qs = qs.filter(name__icontains=query)
        return qs.select_related("category")

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["title"] = "Produktliste"
        return context


class ProductDetailView(DetailView):
    model = Product
    template_name = "products/detail.html"
    context_object_name = "product"
    slug_field = "slug"
    slug_url_kwarg = "slug"


class ProductCreateView(LoginRequiredMixin, CreateView):
    model = Product
    form_class = ProductForm
    template_name = "products/form.html"
    success_url = reverse_lazy("products:list")

    def form_valid(self, form):
        # Vor dem Speichern Felder setzen
        form.instance.created_by = self.request.user
        return super().form_valid(form)


class ProductUpdateView(LoginRequiredMixin, PermissionRequiredMixin, UpdateView):
    model = Product
    form_class = ProductForm
    template_name = "products/form.html"
    permission_required = "products.change_product"

    def get_success_url(self):
        return self.object.get_absolute_url()


class ProductDeleteView(LoginRequiredMixin, DeleteView):
    model = Product
    template_name = "products/confirm_delete.html"
    success_url = reverse_lazy("products:list")
```

---

## URLs & Router

```python
# products/urls.py
from django.urls import path
from . import views

app_name = "products"

urlpatterns = [
    path("", views.ProductListView.as_view(), name="list"),
    path("neu/", views.ProductCreateView.as_view(), name="create"),
    path("<slug:slug>/", views.ProductDetailView.as_view(), name="detail"),
    path("<int:pk>/bearbeiten/", views.ProductUpdateView.as_view(), name="update"),
    path("<int:pk>/loeschen/", views.ProductDeleteView.as_view(), name="delete"),
]


# meinprojekt/urls.py (Root)
from django.contrib import admin
from django.urls import path, include
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    path("admin/", admin.site.urls),
    path("accounts/", include("django.contrib.auth.urls")),
    path("produkte/", include("products.urls")),
    path("api/", include("api.urls")),
] + static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

**URL-Pattern-Konverter:**

| Konverter | Beispiel | Passt zu |
|---|---|---|
| `str` | `<str:name>` | Beliebiger String (kein `/`) |
| `int` | `<int:pk>` | Positive Ganzzahl |
| `slug` | `<slug:slug>` | ASCII, Buchstaben, Zahlen, `-`, `_` |
| `uuid` | `<uuid:uid>` | UUID-Format |
| `path` | `<path:url>` | String inklusive `/` |

---

## Templates

```html
{# templates/base.html #}
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <title>{% block title %}Mein Shop{% endblock %}</title>
  {% load static %}
  <link rel="stylesheet" href="{% static 'css/styles.css' %}">
</head>
<body>
  {% include "partials/navbar.html" %}

  <main>
    {% if messages %}
      {% for message in messages %}
        <div class="alert alert--{{ message.tags }}">{{ message }}</div>
      {% endfor %}
    {% endif %}

    {% block content %}{% endblock %}
  </main>

  {% block scripts %}{% endblock %}
</body>
</html>
```

```html
{# templates/products/list.html #}
{% extends "base.html" %}
{% load static %}

{% block title %}Produkte – {{ block.super }}{% endblock %}

{% block content %}
<h1>Produkte</h1>

{# Formulardaten sicher ausgeben #}
<form method="get">
  <input name="q" value="{{ request.GET.q }}" placeholder="Suche...">
  <button type="submit">Suchen</button>
</form>

{% for product in products %}
  <article>
    {# Variablen: {{ variable }} – Tags: {% tag %} – Filter: {{ value|filter }} #}
    <h2>
      <a href="{% url 'products:detail' slug=product.slug %}">
        {{ product.name }}
      </a>
    </h2>
    <p>{{ product.price|floatformat:2 }} €</p>
    <p>{{ product.description|truncatewords:20 }}</p>
    {% if product.is_available %}
      <span class="badge">Verfügbar</span>
    {% endif %}
  </article>
{% empty %}
  <p>Keine Produkte gefunden.</p>
{% endfor %}

{# Pagination #}
{% if is_paginated %}
  <nav>
    {% if page_obj.has_previous %}
      <a href="?page={{ page_obj.previous_page_number }}">Zurück</a>
    {% endif %}
    Seite {{ page_obj.number }} von {{ page_obj.paginator.num_pages }}
    {% if page_obj.has_next %}
      <a href="?page={{ page_obj.next_page_number }}">Weiter</a>
    {% endif %}
  </nav>
{% endif %}
{% endblock %}
```

**Wichtige Template-Filter:**

| Filter | Beispiel |
|---|---|
| `truncatewords:n` | `{{ text\|truncatewords:30 }}` |
| `truncatechars:n` | `{{ text\|truncatechars:100 }}` |
| `date:"d.m.Y"` | `{{ datum\|date:"d.m.Y H:i" }}` |
| `floatformat:2` | `{{ preis\|floatformat:2 }}` |
| `default:"—"` | `{{ wert\|default:"Nicht angegeben" }}` |
| `lower` / `upper` | `{{ name\|lower }}` |
| `linebreaks` | `{{ text\|linebreaks }}` (nl → `<br>`) |
| `safe` | `{{ html\|safe }}` (nur für vertrauenswürdige Inhalte!) |
| `length` | `{{ liste\|length }}` |
| `join:", "` | `{{ liste\|join:", " }}` |

---

## Forms

```python
# products/forms.py
from django import forms
from django.core.exceptions import ValidationError
from .models import Product


class ProductForm(forms.ModelForm):
    class Meta:
        model = Product
        fields = ["name", "slug", "description", "price", "stock", "status", "category"]
        widgets = {
            "description": forms.Textarea(attrs={"rows": 5}),
            "status": forms.Select(attrs={"class": "select"}),
        }
        labels = {
            "name": "Produktname",
            "price": "Preis (€)",
        }

    def clean_price(self):
        price = self.cleaned_data.get("price")
        if price is not None and price < 0:
            raise ValidationError("Der Preis darf nicht negativ sein.")
        return price

    def clean(self):
        cleaned_data = super().clean()
        name = cleaned_data.get("name")
        slug = cleaned_data.get("slug")
        if name and slug and name.lower().replace(" ", "-") != slug:
            self.add_error("slug", "Slug passt nicht zum Namen.")
        return cleaned_data


# Einfaches (Modellunabhängiges) Formular
class ContactForm(forms.Form):
    name = forms.CharField(max_length=100, label="Ihr Name")
    email = forms.EmailField(label="E-Mail")
    message = forms.CharField(
        widget=forms.Textarea(attrs={"rows": 5}),
        label="Nachricht",
    )
    newsletter = forms.BooleanField(required=False, label="Newsletter abonnieren")
```

---

## Admin

```python
# products/admin.py
from django.contrib import admin
from django.utils.html import format_html
from .models import Product, Category, Tag


@admin.register(Category)
class CategoryAdmin(admin.ModelAdmin):
    list_display = ["name", "slug", "parent"]
    prepopulated_fields = {"slug": ("name",)}
    search_fields = ["name"]


class ProductTagInline(admin.TabularInline):
    model = Product.tags.through
    extra = 1


@admin.register(Product)
class ProductAdmin(admin.ModelAdmin):
    list_display = ["name", "price", "status", "stock", "category", "colored_status", "created_at"]
    list_filter = ["status", "category", "created_at"]
    search_fields = ["name", "description"]
    prepopulated_fields = {"slug": ("name",)}
    list_editable = ["status", "stock"]
    list_per_page = 25
    date_hierarchy = "created_at"
    readonly_fields = ["created_at", "updated_at"]
    inlines = [ProductTagInline]
    actions = ["publish_products", "archive_products"]

    fieldsets = [
        ("Allgemein", {"fields": ["name", "slug", "description"]}),
        ("Preis & Lager", {"fields": ["price", "stock"]}),
        ("Status", {"fields": ["status", "category"]}),
        ("Zeitstempel", {"fields": ["created_at", "updated_at"], "classes": ["collapse"]}),
    ]

    @admin.display(description="Status")
    def colored_status(self, obj):
        colors = {
            "published": "green",
            "draft": "orange",
            "archived": "grey",
        }
        color = colors.get(obj.status, "black")
        return format_html(
            '<span style="color: {}; font-weight: bold">{}</span>',
            color,
            obj.get_status_display(),
        )

    @admin.action(description="Ausgewählte Produkte veröffentlichen")
    def publish_products(self, request, queryset):
        updated = queryset.update(status="published")
        self.message_user(request, f"{updated} Produkt(e) veröffentlicht.")

    @admin.action(description="Ausgewählte Produkte archivieren")
    def archive_products(self, request, queryset):
        updated = queryset.update(status="archived")
        self.message_user(request, f"{updated} Produkt(e) archiviert.")
```

---

## QuerySet-API

```python
from django.db.models import Q, F, Count, Sum, Avg, Max, Min, Prefetch

# Grundlegende Abfragen
Product.objects.all()
Product.objects.filter(status="published")
Product.objects.exclude(status="archived")
Product.objects.get(pk=1)                    # Wirft DoesNotExist oder MultipleObjectsReturned
Product.objects.get_or_create(slug="test")   # (obj, created)
Product.objects.update_or_create(slug="test", defaults={"name": "Test"})
Product.objects.first()
Product.objects.last()
Product.objects.count()
Product.objects.exists()

# Filtern
Product.objects.filter(price__gte=10, price__lte=100)
Product.objects.filter(name__icontains="laptop")
Product.objects.filter(created_at__date=date.today())
Product.objects.filter(category__name="Elektronik")  # Über FK
Product.objects.filter(tags__name="sale")             # Über M2M

# Lookup-Suffixe
# exact, iexact, contains, icontains, startswith, endswith
# gt, gte, lt, lte, range, in, isnull

# Q-Objekte (komplexe Abfragen mit AND/OR/NOT)
Product.objects.filter(
    Q(status="published") & (Q(stock__gt=0) | Q(name__icontains="pre-order"))
)

# F-Ausdrücke (Felder miteinander vergleichen)
Product.objects.filter(stock__lt=F("min_stock"))
Product.objects.update(price=F("price") * 1.1)  # Preise um 10% erhöhen

# Aggregation
from django.db.models import Avg, Count, Sum
Product.objects.aggregate(avg_price=Avg("price"), total=Count("id"))

# Annotierung (Wert pro Objekt hinzufügen)
from django.db.models import Count
Category.objects.annotate(product_count=Count("products"))

# Sortieren
Product.objects.order_by("price")
Product.objects.order_by("-created_at", "name")
Product.objects.order_by("?")  # Zufällig (langsam!)

# Felder auswählen (Performance)
Product.objects.values("id", "name", "price")         # Dicts
Product.objects.values_list("id", "name")             # Tupel
Product.objects.values_list("id", flat=True)          # Nur IDs

# Joins optimieren (N+1 vermeiden!)
Product.objects.select_related("category")            # ForeignKey / OneToOne
Product.objects.prefetch_related("tags")              # ManyToMany / Reverse FK

# Kombiniert
Product.objects.filter(status="published") \
    .select_related("category") \
    .prefetch_related(
        Prefetch("tags", queryset=Tag.objects.filter(active=True))
    ) \
    .order_by("-created_at")[:20]

# Bulk-Operationen
Product.objects.bulk_create([
    Product(name="A", price=10),
    Product(name="B", price=20),
], batch_size=100)

Product.objects.filter(status="draft").update(status="archived")
Product.objects.filter(status="archived").delete()
```

---

## Signals

```python
# accounts/signals.py
from django.db.models.signals import post_save, pre_delete
from django.dispatch import receiver
from django.contrib.auth import get_user_model

User = get_user_model()


@receiver(post_save, sender=User)
def user_post_save(sender, instance, created, **kwargs):
    if created:
        # z. B. Profil erstellen, Willkommensmail senden
        Profile.objects.create(user=instance)


@receiver(pre_delete, sender=User)
def user_pre_delete(sender, instance, **kwargs):
    # Cleanup vor Löschung
    pass


# accounts/apps.py
from django.apps import AppConfig

class AccountsConfig(AppConfig):
    default_auto_field = "django.db.models.BigAutoField"
    name = "accounts"

    def ready(self):
        import accounts.signals  # noqa: F401
```

---

## Middleware

```python
# core/middleware.py
import time
import logging

logger = logging.getLogger(__name__)


class RequestLoggingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = time.time()
        response = self.get_response(request)
        duration = time.time() - start
        logger.info(
            "%s %s – %d (%.2fms)",
            request.method,
            request.path,
            response.status_code,
            duration * 1000,
        )
        return response

# In settings.py:
# MIDDLEWARE = [..., "core.middleware.RequestLoggingMiddleware"]
```

---

## Management Commands

```python
# products/management/commands/import_products.py
from django.core.management.base import BaseCommand, CommandError
from products.models import Product
import csv


class Command(BaseCommand):
    help = "Importiert Produkte aus einer CSV-Datei"

    def add_arguments(self, parser):
        parser.add_argument("csv_file", type=str, help="Pfad zur CSV-Datei")
        parser.add_argument(
            "--dry-run",
            action="store_true",
            help="Keine Änderungen speichern",
        )

    def handle(self, *args, **options):
        file_path = options["csv_file"]
        dry_run = options["dry_run"]

        try:
            with open(file_path, newline="", encoding="utf-8") as f:
                reader = csv.DictReader(f)
                count = 0
                for row in reader:
                    if not dry_run:
                        Product.objects.update_or_create(
                            slug=row["slug"],
                            defaults={"name": row["name"], "price": row["price"]},
                        )
                    count += 1
        except FileNotFoundError:
            raise CommandError(f"Datei nicht gefunden: {file_path}")

        prefix = "[DRY RUN] " if dry_run else ""
        self.stdout.write(
            self.style.SUCCESS(f"{prefix}{count} Produkte verarbeitet.")
        )

# Ausführen:
# python manage.py import_products produkte.csv
# python manage.py import_products produkte.csv --dry-run
```
