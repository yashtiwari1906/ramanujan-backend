# Ramanujan Dynamics: Backend Technical Design

This document details the configuration structures, request lifecycle pipelines, middleware integrations, and security enforcement mechanisms of the backend Django service.

---

## 1. Django Monolithic Core Configuration

To adapt Django's structure for a pure MongoDB datastore, we modify standard settings to prevent relational engine overhead.

### Setting Up a Database-less Django Core (`config/settings.py`)
```python
# Bypassing Django SQL migrations and models entirely.
# Django requires a dummy/empty SQL database structure if session features are active.
# We disable native session/auth middlewares and build lightweight stateless replacements.
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.dummy',
    }
}

# Middleware configuration pipeline
MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'apps.core.middlewares.CorsMiddleware',            # Custom CORS filter
    'apps.core.middlewares.JwtAuthenticationMiddleware', # JWT parser & identity context
    'django.middleware.common.CommonMiddleware',
]
```

---

## 2. Request Lifecycle & Global Exception Handler

Every HTTP request undergoes validation, execution, and output packaging:

```
[Browser Request]
       │
       ▼
[Nginx Proxy]
       │
       ▼
[JwtAuthenticationMiddleware] (Extracts & decodes Authorization Header)
       │
       ▼
[DRF Router & Controller] (Parses body into DTOSerializer)
       │
       ▼
[Service Layer] (Applies validation & business calculations)
       │
       ▼
[Repository Layer] (Executes PyMongo operations on MongoDB)
       │
       ▼
[API Exception Interceptor] (Formats exceptions into JSON wrappers)
       │
       ▼
[Formatted HTTP Response]
```

### DRF Global Exception Handler Interceptor (`apps/core/exceptions.py`)
This function catches all validation errors, authorization blocks, and runtime bugs, normalizing them into our unified success/error envelope.

```python
from rest_framework.views import exception_handler
from rest_framework.response import Response
from rest_framework import status

def global_api_exception_handler(exc, context):
    # Call DRF's default exception handler first to get the standard response
    response = exception_handler(exc, context)
    
    # Initialize standard error envelope fields
    message = "An unexpected server error occurred."
    errors = []
    status_code = status.HTTP_500_INTERNAL_SERVER_ERROR
    
    if response is not None:
        status_code = response.status_code
        if isinstance(response.data, dict):
            # Parse serializer validation errors
            message = response.data.get("detail", "Validation failed.")
            for field, error_detail in response.data.items():
                if field == "detail":
                    continue
                errors.append({
                    "field": field,
                    "message": error_detail[0] if isinstance(error_detail, list) else str(error_detail)
                })
        else:
            message = str(response.data)
    else:
        # Uncaught runtime python exception
        errors.append({
            "field": "global",
            "message": str(exc)
        })
        
    return Response({
        "success": False,
        "message": message,
        "data": None,
        "errors": errors
    }, status=status_code)
```

---

## 3. JWT Security & Context Middleware

Authentication is fully stateless. The frontend sends the access token in the `Authorization: Bearer <token>` header.

### Authentication Extraction Middleware (`apps/core/middlewares.py`)
```python
import jwt
from django.conf import settings
from django.http import JsonResponse
from apps.authentication.services import UserService

class JwtAuthenticationMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        auth_header = request.headers.get('Authorization', None)
        request.user = None # Initialize empty session context
        
        if auth_header and auth_header.startswith('Bearer '):
            try:
                token = auth_header.split(' ')[1]
                payload = jwt.decode(token, settings.JWT_SECRET, algorithms=['HS256'])
                
                # Retrieve base user identity information (bypass DB on simple requests by decoding claims)
                request.user = {
                    "id": payload.get("sub"),
                    "email": payload.get("email"),
                    "role": payload.get("role"),
                    "isActive": payload.get("isActive")
                }
            except jwt.ExpiredSignatureError:
                return JsonResponse({
                    "success": False,
                    "message": "Authentication token has expired.",
                    "data": None,
                    "errors": [{"field": "auth", "message": "Token expired"}]
                }, status=401)
            except jwt.InvalidTokenError:
                return JsonResponse({
                    "success": False,
                    "message": "Invalid authentication token.",
                    "data": None,
                    "errors": [{"field": "auth", "message": "Token validation failed"}]
                }, status=401)
                
        return self.get_response(request)

---

## 4. CORS Dynamic Safelist Middleware (`apps/core/middlewares.py`)
To prevent unauthorized domains from fetching data while allowing localhost dev builds and production configurations:

```python
from django.conf import settings
from django.http import HttpResponse

class CorsMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Handle pre-flight OPTIONS request
        if request.method == "OPTIONS":
            response = HttpResponse()
        else:
            response = self.get_response(request)

        origin = request.headers.get("Origin")
        safelist = getattr(settings, "CORS_ALLOWED_ORIGINS", [])
        
        if origin in safelist or "*" in safelist:
            response["Access-Control-Allow-Origin"] = origin
            response["Access-Control-Allow-Methods"] = "GET, POST, PUT, DELETE, OPTIONS"
            response["Access-Control-Allow-Headers"] = "Content-Type, Authorization, X-Requested-With"
            response["Access-Control-Allow-Credentials"] = "true"

        return response
```

---

## 5. Custom Django Authentication Backend (`apps/authentication/auth_backend.py`)
This class overrides standard SQL queries and authenticates users via the custom `UserRepository`.

```python
from django.contrib.auth.backends import BaseBackend
from apps.authentication.repositories import UserRepository
from apps.authentication.models import MongoUserSessionObj

class MongoUserAuthBackend(BaseBackend):
    def __init__(self):
        self.user_repository = UserRepository()

    def authenticate(self, request, username=None, password=None, **kwargs):
        # In a custom DB setup, username typically maps to email
        email = username or kwargs.get("email")
        if not email or not password:
            return None
            
        user = self.user_repository.find_by_email(email)
        if user and user.verify_password(password):
            return MongoUserSessionObj(user) # Returns stateless UserSessionObj
        return None

    def get_user(self, user_id):
        # Used by Django session system if active
        user = self.user_repository.find_by_id(user_id)
        return MongoUserSessionObj(user) if user else None
```
```
