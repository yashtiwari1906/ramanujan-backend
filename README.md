# Ramanujan Dynamics: Django API Backend Service

This repository houses the core API server for **Ramanujan Dynamics** built with Python 3.12, Django 5.x, Django Rest Framework, and PyMongo MongoDB database adapters.

---

## 1. Tech Stack & Infrastructure

*   **Runtime**: Python 3.12.3
*   **Web Framework**: Django 5.0.x + Django Rest Framework (DRF) 3.15.x
*   **Database Connector**: PyMongo 4.6.x (Thread-safe MongoDB client wrapper)
*   **Authentication**: PyJWT (JSON Web Token signature validations)
*   **WSGI Server**: Gunicorn (for containerized execution)
*   **System Testing**: PyTest + Django Test Framework

---

## 2. Directory Layout & Module Structure

The project code is divided into standard Django configurations and app boundaries:

```
backend/
├── apps/
│   ├── authentication/     # Users, custom JWT logic, credentials
│   ├── core/               # Connection pooling, Abstract Repository/Service base blocks
│   ├── contact/            # Sales leads and form logic
│   ├── newsletter/         # Newsletter campaigns and opt-in queries
│   └── blog/               # Research blogs and tag engines
├── config/
│   ├── __init__.py
│   ├── settings.py         # Middlewares, DB pools, JWT configurations
│   ├── urls.py             # Route registration & Swagger schema loading
│   ├── wsgi.py             # Web Server Gateway Interface entry point
│   └── asgi.py             # Asynchronous Gateway Interface (for future WebSockets)
├── nginx/
│   └── default.conf        # Production proxy routing configurations
├── Dockerfile              # Monolith containerization instructions
├── docker-compose.yml      # Orchestrates local Django API and MongoDB image
├── requirements.txt        # Backend dependencies manifest
└── README.md
```

---

## 3. Local Development Setup

Ensure you have **Python 3.12+** and **Docker** installed.

### Virtual Environment Initialization
```bash
# Create Python virtual environment
python -m venv venv

# Activate environment (macOS/Linux)
source venv/bin/activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt
```

### Configure Local Environment Variables
Create a `.env` file in the root of the `backend/` directory:

```ini
# Security Key for cryptographic signatures
SECRET_KEY=django-insecure-ramanujan-dynamics-secret-key-development-2026

# Active Environment
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# MongoDB Connection String
MONGODB_URI=mongodb://root:password@localhost:27017/ramanujan_db?authSource=admin

# Token Expiry Durations (Seconds)
JWT_ACCESS_EXPIRY=3600
JWT_REFRESH_EXPIRY=604800
```

### Starting the Server
```bash
# Start local Django HTTP development listener
python manage.py runserver 0.0.0.0:8000
```

### Running Test Suites
```bash
# Run pytest check scripts
pytest
```

---

## 4. Dockerized Infrastructure Orchestration

We provide a pre-packaged multi-container configuration for quick bootstrapping of the database and backend.

### Run Stack via Docker Compose
```bash
# Spins up MongoDB and the Django app inside a private bridge network
docker-compose up --build -d
```

### Check Logs
```bash
docker-compose logs -f web
```

### Stop Containers
```bash
docker-compose down -v
```

---

## 5. Nginx Production Proxy Gateway Template (`nginx/default.conf`)

For deployment environments, the Nginx reverse-proxy acts as the gateway routing request traffic:

```nginx
# Rate limiting setup
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;

upstream django_backend {
    server web:8000;
}

server {
    listen 80;
    server_name api.ramanujandynamics.com;

    # Redirect non-HTTPS traffic to HTTPS in production
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name api.ramanujandynamics.com;

    ssl_certificate /etc/letsencrypt/live/api.ramanujandynamics.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.ramanujandynamics.com/privkey.pem;
    
    # Modern SSL profiles (Mozilla recommended configurations)
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # Compression configurations
    gzip on;
    gzip_types application/json text/plain;

    location /api/v1/ {
        # Apply rate limiting rules
        limit_req zone=api_limit burst=20 nodelay;

        proxy_pass http://django_backend;
        
        # Standard proxy parameters
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Buffer tweaks for telemetry response packages
        proxy_buffers 8 16k;
        proxy_buffer_size 32k;
    }

    # Static file routes configuration for Django Admin fallback assets
    location /static/ {
        alias /app/static/;
        expires 30d;
        add_header Cache-Control "public, no-transform";
    }
}
```
