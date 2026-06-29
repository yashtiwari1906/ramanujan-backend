# Ramanujan Dynamics: Backend API Views & Serialization

This document details the serialization validation logic and concrete Django Rest Framework views representing the public endpoints.

---

## 1. Request Validation (Serializers acting as DTO Schemas)

DRF serializers validate client requests and map field requirements before the view invokes Service layers.

### A. Authentication Serializer DTOs (`apps/authentication/serializers.py`)
```python
from rest_framework import serializers

class RegisterUserRequestSerializer(serializers.Serializer):
    email = serializers.EmailField(required=True)
    password = serializers.CharField(min_length=8, max_length=128, required=True)
    firstName = serializers.CharField(max_length=50, required=True)
    lastName = serializers.CharField(max_length=50, required=True)

class LoginUserRequestSerializer(serializers.Serializer):
    email = serializers.EmailField(required=True)
    password = serializers.CharField(required=True)
```

### B. Contact Submission DTO (`apps/contact/serializers.py`)
```python
class CreateContactQueryRequestSerializer(serializers.Serializer):
    fullName = serializers.CharField(max_length=100, required=True)
    email = serializers.EmailField(required=True)
    companyName = serializers.CharField(max_length=100, required=True)
    inquiryType = serializers.ChoiceField(
        choices=["Sales", "TechnicalSupport", "Partnership", "General"], 
        required=True
    )
    message = serializers.CharField(min_length=10, max_length=5000, required=True)
```

---

## 2. API Controllers (Django Rest Framework Views)

Views accept requests, execute validation schemas, pass parsed python dict parameters to Services, and wrap outcomes in standard response JSON envelopes.

### A. Contact Us Submission endpoint (`apps/contact/views.py`)
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from apps.contact.serializers import CreateContactQueryRequestSerializer
from apps.contact.services import ContactQueryService

class ContactQueryController(APIView):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.contact_service = ContactQueryService()

    def post(self, request):
        serializer = CreateContactQueryRequestSerializer(data=request.data)
        
        # Validates incoming parameters; errors automatically bubble to global exception handler
        serializer.is_valid(raise_exception=True)
        
        # Pass validated fields directly to Service layer
        created_id = self.contact_service.create_inquiry(serializer.validated_data)
        
        return Response({
            "success": True,
            "message": "Contact inquiry submitted successfully.",
            "data": {
                "queryId": created_id
            },
            "errors": []
        }, status=status.HTTP_201_CREATED)
```

### B. User Authentication Login endpoint (`apps/authentication/views.py`)
```python
from rest_framework.views import APIView
from rest_framework.response import Response
from rest_framework import status
from apps.authentication.serializers import LoginUserRequestSerializer
from apps.authentication.services import UserService
from apps.authentication.exceptions import InvalidCredentialsException

class AuthLoginController(APIView):
    def __init__(self, **kwargs):
        super().__init__(**kwargs)
        self.user_service = UserService()

    def post(self, request):
        serializer = LoginUserRequestSerializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        
        try:
            login_data = self.user_service.authenticate_user(
                email=serializer.validated_data['email'],
                password=serializer.validated_data['password']
            )
            
            # Encapsulate Access Token in payload, but write Refresh Token to Secure Cookie
            response = Response({
                "success": True,
                "message": "Login successful.",
                "data": {
                    "accessToken": login_data["access_token"],
                    "user": login_data["user_dto"]
                },
                "errors": []
            }, status=status.HTTP_200_OK)
            
            # Set Secure HTTP-Only cookie for refresh token
            response.set_cookie(
                key="refresh_token",
                value=login_data["refresh_token"],
                httponly=True,
                secure=True,        # Requires HTTPS
                samesite="Strict",
                max_age=604800      # 7 days
            )
            return response
            
        except InvalidCredentialsException as e:
            return Response({
                "success": False,
                "message": "Authentication failed.",
                "data": None,
                "errors": [{"field": "global", "message": str(e)}]
            }, status=status.HTTP_401_UNAUTHORIZED)

---

## 3. Serialization Rules (Strict Anti-Relational Guidelines)

To maintain clean separation between Django Rest Framework and the PyMongo backplane, developers MUST abide by these serialization rules:

1.  **Never implement Serializer `.create()`, `.update()`, or `.save()` overrides**: DRF serializers are strictly utilized as Input/Output schemas (data validators and formatters). Saving is a business process that belongs to Services.
2.  **Explicit Serializer Base Classes**: Use `serializers.Serializer` instead of `serializers.ModelSerializer`. ModelSerializer expects a relational database configuration metadata.
3.  **Snake-to-Camel Field Mappings**: Frontend parameters must be formatted in camelCase, whereas Python standardizes on snake_case. Define custom fields mapping overrides or register global middleware to translate payloads dynamically during serialization loops.
```
