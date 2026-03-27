# Django REST Framework – Dokumentation

> Version: DRF 3.15+ · Django 5.x · Python 3.12 · Stand: März 2026

---

## Inhaltsverzeichnis

- [Installation & Setup](#installation--setup)
- [Serializers](#serializers)
- [APIView](#apiview)
- [Generic Views](#generic-views)
- [ViewSets & Router](#viewsets--router)
- [Authentifizierung](#authentifizierung)
- [Permissions](#permissions)
- [Pagination](#pagination)
- [Filtering & Suche](#filtering--suche)
- [Throttling](#throttling)
- [Versionierung](#versionierung)
- [Testing](#testing)

---

## Installation & Setup

```bash
python -m venv env
env/Scripts/activate

python -m pip install Django
pip install djangorestframework

pip install django-filter          # Für erweiterte Filter
pip install djangorestframework-simplejwt  # Für JWT
pip install drf-spectacular        # Für OpenAPI/Swagger-Doku

pip freeze > requirements.txt
```

### settings.py

```python
INSTALLED_APPS = [
    # ...
    "rest_framework",
    "rest_framework.authtoken",    # Token-Authentifizierung
    "django_filters",              # Filter-Backend
    "drf_spectacular",             # OpenAPI-Doku
]

REST_FRAMEWORK = {
    # Authentifizierung
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
        "rest_framework.authentication.SessionAuthentication",  # Für Browser-API
    ],
    # Permissions: Standard ist AllowAny – in Produktion anpassen!
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
    # Pagination
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
    # Filter-Backend
    "DEFAULT_FILTER_BACKENDS": [
        "django_filters.rest_framework.DjangoFilterBackend",
        "rest_framework.filters.SearchFilter",
        "rest_framework.filters.OrderingFilter",
    ],
    # Schema / OpenAPI
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
    # Renderer (JSON only in Produktion)
    "DEFAULT_RENDERER_CLASSES": [
        "rest_framework.renderers.JSONRenderer",
        "rest_framework.renderers.BrowsableAPIRenderer",  # In Produktion entfernen
    ],
    # Throttling
    "DEFAULT_THROTTLE_CLASSES": [
        "rest_framework.throttling.AnonRateThrottle",
        "rest_framework.throttling.UserRateThrottle",
    ],
    "DEFAULT_THROTTLE_RATES": {
        "anon": "100/day",
        "user": "1000/day",
    },
}

# JWT-Konfiguration
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=30),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}

# OpenAPI-Konfiguration
SPECTACULAR_SETTINGS = {
    "TITLE": "Meine API",
    "DESCRIPTION": "API-Dokumentation",
    "VERSION": "1.0.0",
    "SERVE_INCLUDE_SCHEMA": False,
}
```

### urls.py

```python
from django.urls import path, include
from rest_framework.routers import DefaultRouter
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

from products.views import ProductViewSet

router = DefaultRouter()
router.register("products", ProductViewSet)

urlpatterns = [
    path("api/", include(router.urls)),

    # JWT-Endpunkte
    path("api/auth/token/", TokenObtainPairView.as_view(), name="token_obtain_pair"),
    path("api/auth/token/refresh/", TokenRefreshView.as_view(), name="token_refresh"),

    # OpenAPI / Swagger
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema"), name="swagger-ui"),
]
```

---

## Serializers

### ModelSerializer

```python
from rest_framework import serializers
from .models import Product, Category


class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ["id", "name", "slug"]
        read_only_fields = ["id"]


class ProductListSerializer(serializers.ModelSerializer):
    """Kompakter Serializer für Listenansichten"""
    category_name = serializers.CharField(source="category.name", read_only=True)

    class Meta:
        model = Product
        fields = ["id", "name", "slug", "price", "status", "category_name"]


class ProductDetailSerializer(serializers.ModelSerializer):
    """Detaillierter Serializer inkl. verschachtelter Kategorien"""
    category = CategorySerializer(read_only=True)
    category_id = serializers.PrimaryKeyRelatedField(
        queryset=Category.objects.all(),
        source="category",
        write_only=True,
    )
    is_available = serializers.BooleanField(read_only=True)  # Model-Property
    tags = serializers.SlugRelatedField(many=True, read_only=True, slug_field="name")

    class Meta:
        model = Product
        fields = [
            "id", "name", "slug", "description", "price",
            "stock", "status", "category", "category_id",
            "tags", "is_available", "created_at", "updated_at",
        ]
        read_only_fields = ["id", "created_at", "updated_at"]

    def validate_price(self, value):
        if value < 0:
            raise serializers.ValidationError("Preis darf nicht negativ sein.")
        return value

    def validate(self, data):
        """Feldübergreifende Validierung"""
        if data.get("status") == "published" and data.get("stock", 0) == 0:
            raise serializers.ValidationError({
                "stock": "Veröffentlichte Produkte müssen Lagerbestand haben."
            })
        return data
```

### Serializer (ohne Model)

```python
class LoginSerializer(serializers.Serializer):
    email = serializers.EmailField()
    password = serializers.CharField(write_only=True, min_length=8)

    def validate(self, data):
        from django.contrib.auth import authenticate
        user = authenticate(email=data["email"], password=data["password"])
        if not user:
            raise serializers.ValidationError("Ungültige Anmeldedaten.")
        if not user.is_active:
            raise serializers.ValidationError("Konto ist deaktiviert.")
        data["user"] = user
        return data
```

### Serializer-Felder Übersicht

| Feld | Verwendung |
|---|---|
| `CharField` | Text |
| `EmailField` | E-Mail mit Validierung |
| `IntegerField` | Ganzzahl |
| `DecimalField(max_digits, decimal_places)` | Dezimalzahl |
| `BooleanField` | True/False |
| `DateTimeField` | Datum + Zeit (ISO 8601) |
| `SerializerMethodField` | Read-only berechnetes Feld |
| `PrimaryKeyRelatedField` | FK als ID |
| `SlugRelatedField` | FK als bestimmtes Feld |
| `StringRelatedField` | FK als `__str__` |
| `HyperlinkedRelatedField` | FK als URL |
| `ListSerializer` | Liste von Objekten |

```python
# SerializerMethodField
class ProductSerializer(serializers.ModelSerializer):
    discount_price = serializers.SerializerMethodField()

    def get_discount_price(self, obj: Product) -> float:
        return float(obj.price) * 0.9
```

---

## APIView

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from rest_framework.permissions import IsAuthenticated
from django.shortcuts import get_object_or_404
from .models import Product
from .serializers import ProductDetailSerializer


class ProductDetailAPIView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request, pk: int) -> Response:
        product = get_object_or_404(Product, pk=pk)
        serializer = ProductDetailSerializer(product)
        return Response(serializer.data)

    def put(self, request, pk: int) -> Response:
        product = get_object_or_404(Product, pk=pk)
        serializer = ProductDetailSerializer(product, data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def patch(self, request, pk: int) -> Response:
        product = get_object_or_404(Product, pk=pk)
        serializer = ProductDetailSerializer(product, data=request.data, partial=True)
        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)
        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    def delete(self, request, pk: int) -> Response:
        product = get_object_or_404(Product, pk=pk)
        product.delete()
        return Response(status=status.HTTP_204_NO_CONTENT)
```

---

## Generic Views

```python
from rest_framework import generics
from rest_framework.permissions import IsAuthenticated, IsAdminUser
from .models import Product
from .serializers import ProductListSerializer, ProductDetailSerializer


class ProductListCreateView(generics.ListCreateAPIView):
    """GET /products/ → Liste | POST /products/ → Erstellen"""
    queryset = Product.objects.filter(status="published").select_related("category")
    serializer_class = ProductListSerializer

    def get_serializer_class(self):
        if self.request.method == "POST":
            return ProductDetailSerializer
        return ProductListSerializer

    def get_permissions(self):
        if self.request.method == "POST":
            return [IsAdminUser()]
        return [IsAuthenticated()]

    def perform_create(self, serializer):
        serializer.save(created_by=self.request.user)


class ProductRetrieveUpdateDestroyView(generics.RetrieveUpdateDestroyAPIView):
    """GET/PUT/PATCH/DELETE /products/<pk>/"""
    queryset = Product.objects.all()
    serializer_class = ProductDetailSerializer
    permission_classes = [IsAuthenticated]
```

**Generic View Klassen:**

| Klasse | HTTP-Methoden |
|---|---|
| `ListAPIView` | `GET` (Liste) |
| `CreateAPIView` | `POST` |
| `RetrieveAPIView` | `GET` (Detail) |
| `UpdateAPIView` | `PUT`, `PATCH` |
| `DestroyAPIView` | `DELETE` |
| `ListCreateAPIView` | `GET`, `POST` |
| `RetrieveUpdateAPIView` | `GET`, `PUT`, `PATCH` |
| `RetrieveDestroyAPIView` | `GET`, `DELETE` |
| `RetrieveUpdateDestroyAPIView` | `GET`, `PUT`, `PATCH`, `DELETE` |

---

## ViewSets & Router

```python
from rest_framework import viewsets, status
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated, IsAdminUser
from .models import Product
from .serializers import ProductListSerializer, ProductDetailSerializer


class ProductViewSet(viewsets.ModelViewSet):
    """
    Automatisch generierte Endpunkte:
    GET    /api/products/          → list()
    POST   /api/products/          → create()
    GET    /api/products/{pk}/     → retrieve()
    PUT    /api/products/{pk}/     → update()
    PATCH  /api/products/{pk}/     → partial_update()
    DELETE /api/products/{pk}/     → destroy()
    """
    queryset = Product.objects.all().select_related("category")
    serializer_class = ProductDetailSerializer
    filterset_fields = ["status", "category"]
    search_fields = ["name", "description"]
    ordering_fields = ["price", "created_at", "name"]
    ordering = ["-created_at"]

    def get_serializer_class(self):
        if self.action == "list":
            return ProductListSerializer
        return ProductDetailSerializer

    def get_permissions(self):
        if self.action in ["list", "retrieve"]:
            return [IsAuthenticated()]
        return [IsAdminUser()]

    def get_queryset(self):
        qs = super().get_queryset()
        if not self.request.user.is_staff:
            qs = qs.filter(status="published")
        return qs

    def perform_create(self, serializer):
        serializer.save(created_by=self.request.user)

    # Custom Action: GET /api/products/featured/
    @action(detail=False, methods=["get"], url_path="featured")
    def featured(self, request):
        featured = self.get_queryset().filter(is_featured=True)[:6]
        serializer = self.get_serializer(featured, many=True)
        return Response(serializer.data)

    # Custom Action: POST /api/products/{pk}/publish/
    @action(detail=True, methods=["post"])
    def publish(self, request, pk=None):
        product = self.get_object()
        if product.stock == 0:
            return Response(
                {"detail": "Produkt ohne Lagerbestand kann nicht veröffentlicht werden."},
                status=status.HTTP_400_BAD_REQUEST,
            )
        product.status = "published"
        product.save()
        return Response({"status": "Produkt veröffentlicht."})


# Router in urls.py
from rest_framework.routers import DefaultRouter
router = DefaultRouter()
router.register("products", ProductViewSet, basename="product")
```

**ReadOnlyModelViewSet** – Nur Lesen (list + retrieve):

```python
class PublicProductViewSet(viewsets.ReadOnlyModelViewSet):
    queryset = Product.objects.filter(status="published")
    serializer_class = ProductListSerializer
    permission_classes = []  # Public
```

---

## Authentifizierung

### JWT (empfohlen)

```bash
pip install djangorestframework-simplejwt
```

```python
# Login → Token erhalten
POST /api/auth/token/
{
  "email": "user@example.com",
  "password": "secret"
}

# Response:
{
  "access": "eyJ...",    # Kurzlebig (z. B. 30min)
  "refresh": "eyJ..."   # Langlebig (z. B. 7 Tage)
}

# Token erneuern
POST /api/auth/token/refresh/
{
  "refresh": "eyJ..."
}

# Request mit JWT:
Authorization: Bearer eyJ...
```

### Token-Authentifizierung (DRF built-in)

```bash
python manage.py migrate  # erstellt authtoken-Tabelle
```

```python
# In views.py
from rest_framework.authtoken.views import obtain_auth_token
# POST /api/auth/token/ → gibt Token zurück

# Token erstellen für User
from rest_framework.authtoken.models import Token
token, created = Token.objects.get_or_create(user=request.user)

# Request mit Token:
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

---

## Permissions

```python
from rest_framework.permissions import BasePermission, IsAuthenticated


class IsOwnerOrReadOnly(BasePermission):
    """Nur der Besitzer darf bearbeiten, alle dürfen lesen."""

    def has_object_permission(self, request, view, obj):
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return True
        return obj.created_by == request.user


class IsVerifiedUser(BasePermission):
    """Nur Nutzer mit verifizierter E-Mail."""
    message = "E-Mail-Verifizierung erforderlich."

    def has_permission(self, request, view):
        return bool(request.user and request.user.email_verified)


# In ViewSet verwenden
class ProductViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAuthenticated, IsOwnerOrReadOnly]
```

**Eingebaute Permission-Klassen:**

| Klasse | Beschreibung |
|---|---|
| `AllowAny` | Alle erlaubt (auch anonym) |
| `IsAuthenticated` | Angemeldet erforderlich |
| `IsAdminUser` | `is_staff=True` erforderlich |
| `IsAuthenticatedOrReadOnly` | Schreiben nur angemeldet, Lesen immer |
| `DjangoModelPermissions` | Django-Modell-Rechte |
| `DjangoObjectPermissions` | Objekt-spezifische Rechte |

---

## Pagination

```python
# Globale Konfiguration in settings.py (siehe oben)

# Custom Paginator
from rest_framework.pagination import PageNumberPagination, CursorPagination


class StandardPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = "page_size"  # ?page_size=50
    max_page_size = 100
    page_query_param = "page"            # ?page=2


class CursorBasedPagination(CursorPagination):
    """Für Echtzeit-Feeds – kein Zählen aller Seiten"""
    page_size = 20
    ordering = "-created_at"
    cursor_query_param = "cursor"


# In ViewSet verwenden
class ProductViewSet(viewsets.ModelViewSet):
    pagination_class = StandardPagination
```

**Antwort-Format (`PageNumberPagination`):**
```json
{
  "count": 150,
  "next": "http://api.example.com/products/?page=3",
  "previous": "http://api.example.com/products/?page=1",
  "results": []
}
```

---

## Filtering & Suche

```python
# pip install django-filter

# products/filters.py
import django_filters
from .models import Product


class ProductFilter(django_filters.FilterSet):
    min_price = django_filters.NumberFilter(field_name="price", lookup_expr="gte")
    max_price = django_filters.NumberFilter(field_name="price", lookup_expr="lte")
    name = django_filters.CharFilter(lookup_expr="icontains")
    created_after = django_filters.DateFilter(field_name="created_at", lookup_expr="date__gte")

    class Meta:
        model = Product
        fields = ["status", "category", "min_price", "max_price", "name"]


# In ViewSet
class ProductViewSet(viewsets.ModelViewSet):
    filterset_class = ProductFilter
    search_fields = ["name", "description", "^slug"]  # ^ = starts_with
    ordering_fields = ["price", "created_at"]

# URL-Beispiele:
# /api/products/?status=published&min_price=10&max_price=100
# /api/products/?search=laptop
# /api/products/?ordering=-price
```

---

## Throttling

```python
from rest_framework.throttling import UserRateThrottle, AnonRateThrottle

class BurstRateThrottle(UserRateThrottle):
    scope = "burst"

class SustainedRateThrottle(UserRateThrottle):
    scope = "sustained"

# In settings.py:
# "DEFAULT_THROTTLE_RATES": {
#     "burst": "60/min",
#     "sustained": "1000/day",
# }
```

---

## Versionierung

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.URLPathVersioning",
    "DEFAULT_VERSION": "v1",
    "ALLOWED_VERSIONS": ["v1", "v2"],
    "VERSION_PARAM": "version",
}

# urls.py
urlpatterns = [
    path("api/<version>/products/", ProductListView.as_view()),
]

# In View:
def get_serializer_class(self):
    if self.request.version == "v2":
        return ProductSerializerV2
    return ProductSerializer
```

---

## Testing

```python
from rest_framework.test import APITestCase, APIClient
from rest_framework import status
from django.contrib.auth import get_user_model
from .models import Product, Category

User = get_user_model()


class ProductAPITestCase(APITestCase):
    def setUp(self):
        self.user = User.objects.create_user(
            email="test@example.com",
            username="test",
            password="testpass123",
        )
        self.admin = User.objects.create_superuser(
            email="admin@example.com",
            username="admin",
            password="adminpass123",
        )
        self.category = Category.objects.create(name="Elektronik", slug="elektronik")
        self.product = Product.objects.create(
            name="Laptop",
            slug="laptop",
            price=999.99,
            stock=10,
            status="published",
            category=self.category,
        )

    def test_list_unauthenticated(self):
        response = self.client.get("/api/products/")
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)

    def test_list_authenticated(self):
        self.client.force_authenticate(user=self.user)
        response = self.client.get("/api/products/")
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(response.data["count"], 1)

    def test_create_as_admin(self):
        self.client.force_authenticate(user=self.admin)
        data = {
            "name": "Maus",
            "slug": "maus",
            "price": "29.99",
            "stock": 50,
            "status": "published",
            "category_id": self.category.pk,
        }
        response = self.client.post("/api/products/", data, format="json")
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(Product.objects.count(), 2)

    def test_jwt_authentication(self):
        response = self.client.post("/api/auth/token/", {
            "email": "test@example.com",
            "password": "testpass123",
        })
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertIn("access", response.data)

        # Mit Token authentifizieren
        self.client.credentials(HTTP_AUTHORIZATION=f"Bearer {response.data['access']}")
        response = self.client.get("/api/products/")
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```
