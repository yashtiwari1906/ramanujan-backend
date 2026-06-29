# AI Agent Coding Rules: Backend Repository

As an AI agent building apps or refactoring views/repositories in this Django backend, you MUST strictly implement the following rules.

---

## 1. Architectural Integrity: Controller-Service-Repository

You are forbidden from skipping layers. Code must flow one-way: Controller $\rightarrow$ Service $\rightarrow$ Repository $\rightarrow$ Database.

*   **Controllers (Django Views)**:
    *   Must only process request metadata, bind request payloads to DTOs, call service methods, and format standard output envelopes.
    *   No business logic, DB queries, or math algorithms may be written inside a view.
*   **Services (Business Logic)**:
    *   Are the sole engine of business workflows, access control checks, external client calls, and transactional logic.
    *   Must never reference `request` (WSGIRequest) or `response` objects to remain testable in isolation.
*   **Repositories (Data Access Layer)**:
    *   Must contain every single query, update, delete, and read operation targeting MongoDB.
    *   No PyMongo queries, aggregate pipelines, or cursor executions are allowed outside of Repositories.

---

## 2. Naming & Case Conventions (Strict Java-Style Alignment)

While python files are named in snake_case, class declarations inside them MUST utilize Java-style conventions:

*   **Collections**: Represented as string variables or classes matching `*Collection` (e.g., class `UserCollection`).
*   **Repositories**: Must end with `Repository` suffix (e.g., class `UserRepository` in `user_repository.py`).
*   **Services**: Must end with `Service` suffix (e.g., class `UserService` in `user_service.py`).
*   **Controllers**: Must end with `Controller` or inherit from DRF view classes mapping requests as controllers (e.g., class `UserController` in `user_controller.py`).
*   **Request Inputs**: Must end with `Request` (e.g., class `CreateUserRequest` in `dtos/create_user_request.py`).
*   **Response Outputs**: Must end with `Response` (e.g., class `CreateUserResponse` in `dtos/create_user_response.py`).

---

## 3. MongoDB Connection Pooling & Client Management

*   **No Redundant Instantiations**: Do not instantiate `MongoClient` on every request. This is a massive resource leak.
*   **Connection Reuse**: Import the thread-safe connection instance managed by `apps.core.db_client.MongoClientInstance`.
*   **Collection Fetching**: Repositories must retrieve collections through `MongoClientInstance.get_collection("collection_name")`.

---

## 4. Error Handling and Logging Standards

*   **No raw `print()` statements**: Use Django's configured logger (`logging.getLogger("django")`) to log trace files and errors.
*   **Traceability**:
    *   Log all repository query execution exceptions at `ERROR` level, including query arguments.
    *   Log all successful writes/updates at `INFO` level.
*   **Service Exceptions**:
    *   Services must throw specific custom exceptions (e.g. `UserAlreadyExistsException`, `ValidationFailedException`) rather than generic `Exception` types.
    *   Controllers catch these custom domain exceptions and map them to HTTP status codes (`400 Bad Request`, `409 Conflict`, etc.).
*   **Serializer validation error interception**: Override DRF's default exception handler to wrap validation errors in our custom global API response envelope format.
