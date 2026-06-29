# Ramanujan Dynamics: Backend Database & Repository Implementation

This document provides the concrete PyMongo connection class setup, base repository structures, and startup collection index initializations for the Django application.

---

## 1. PyMongo Thread-Safe Client Initialization (`apps/core/db_client.py`)

A single `MongoClient` instance manages internal socket pooling automatically. We wrapping this client inside a singleton wrapper.

```python
import os
from pymongo import MongoClient
from django.conf import settings

class MongoDBClientManager:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(MongoDBClientManager, cls).__new__(cls)
            uri = getattr(settings, 'MONGODB_URI', os.environ.get('MONGODB_URI'))
            cls._instance.client = MongoClient(
                uri,
                maxPoolSize=100,
                minPoolSize=10,
                maxIdleTimeMS=60000,
                connectTimeoutMS=5000,
                serverSelectionTimeoutMS=5000
            )
            # Default fallback database
            cls._instance.default_db_name = uri.split('/')[-1].split('?')[0] if '/' in uri else 'ramanujan_db'
            cls._instance.default_db = cls._instance.client[cls._instance.default_db_name]
            
        return cls._instance

    def get_collection(self, name: str, tenant_db_name: Optional[str] = None):
        """Resolves target database dynamically to support Hybrid Tenancy."""
        if tenant_db_name and tenant_db_name != "shared":
            # Enterprise Tier Isolation - separate database instance
            return self.client[tenant_db_name][name]
        # Shared Tier / Public static site
        return self.default_db[name]

# Thread-safe global connector handle
db_client = MongoDBClientManager()
```

---

## 2. Base Repository Class (`apps/core/repositories.py`)

Every domain repository inherits from the abstract `BaseRepository`. Crucially, we enforce passing active transaction sessions and tenant context configurations down.

```python
from typing import Generic, TypeVar, Optional, List, Dict, Any
from bson import ObjectId
from apps.core.db_client import db_client

T = TypeVar('T') # Represent the Entity DTO model type

class BaseRepository(Generic[T]):
    def __init__(self, collection_name: str):
        self.collection_name = collection_name

    def _get_collection(self, tenant_db: Optional[str] = None):
        """Fetches thread-safe connection to the collection based on active tenant routing."""
        return db_client.get_collection(self.collection_name, tenant_db_name=tenant_db)

    def _to_dto(self, doc: Optional[Dict[str, Any]]) -> Optional[T]:
        """Converts raw MongoDB BSON document dict into entity class. Overridden in child repositories."""
        raise NotImplementedError

    def find_by_id(self, entity_id: str, tenant_db: Optional[str] = None, session: Optional[Any] = None) -> Optional[T]:
        try:
            coll = self._get_collection(tenant_db)
            doc = coll.find_one({"_id": ObjectId(entity_id)}, session=session)
            return self._to_dto(doc) if doc else None
        except Exception as e:
            # Logger configuration goes here
            raise e

    def save(self, data: Dict[str, Any], tenant_db: Optional[str] = None, session: Optional[Any] = None) -> str:
        """Inserts or updates a document depending on presence of _id inside transactional context."""
        coll = self._get_collection(tenant_db)
        if "_id" in data and data["_id"]:
            obj_id = data["_id"]
            if isinstance(obj_id, str):
                obj_id = ObjectId(obj_id)
            coll.replace_one({"_id": obj_id}, data, session=session)
            return str(obj_id)
        else:
            result = coll.insert_one(data, session=session)
            return str(result.inserted_id)

    def delete_by_id(self, entity_id: str, tenant_db: Optional[str] = None, session: Optional[Any] = None) -> bool:
        coll = self._get_collection(tenant_db)
        result = coll.delete_one({"_id": ObjectId(entity_id)}, session=session)
        return result.deleted_count > 0
```

---

## 3. Collection Index Initialization on Startup (`apps/core/apps.py`)

To ensure indexes exist before any read/write events execute, we register index creation loops inside the Django app's `ready()` configurations.

```python
from django.apps import AppConfig
import logging

logger = logging.getLogger("django")

class CoreConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'apps.core'

    def ready(self):
        # Programmatic index migrations logic on process startup
        try:
            from apps.core.db_client import db_client
            
            logger.info("Initializing MongoDB collection indexes...")
            
            # UserCollection Indexes
            users = db_client.get_collection("UserCollection")
            users.create_index("email", unique=True)
            
            # BlogPostCollection Indexes
            blogs = db_client.get_collection("BlogPostCollection")
            blogs.create_index("slug", unique=True)
            blogs.create_index([("tags", 1), ("publishedAt", -1)])
            
            # ContactQueryCollection Indexes
            contacts = db_client.get_collection("ContactQueryCollection")
            contacts.create_index([("status", 1), ("createdAt", -1)])
            
            # NewsletterSubscriberCollection Indexes
            newsletters = db_client.get_collection("NewsletterSubscriberCollection")
            newsletters.create_index("email", unique=True)
            
            logger.info("MongoDB collection indexes initialized successfully.")
        except Exception as e:
            logger.error(f"Failed to build MongoDB indexes: {str(e)}")
```
