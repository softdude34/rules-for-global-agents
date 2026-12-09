# FastAPI Project Structure Rules

## Layout

- Follow this tree exactly — no extra nesting, no renamed folders.
- `app/common/` holds shared code only — never feature-specific code.
- `app/modules/` holds `infrastructures/` plus one folder per feature.
- Every package directory has `__init__.py`. Only a feature barrel exports names; every other `__init__.py` stays empty.

```cpp
app/
├── __init__.py
├── main.py
├── router.py
├── common/
│   ├── __init__.py
│   ├── config.py
│   ├── dependencies/
│   │   ├── __init__.py
│   │   └── pagination.py
│   ├── exception/
│   │   ├── __init__.py
│   │   ├── app_exception.py
│   │   └── handlers.py
│   ├── middleware/
│   │   ├── __init__.py
│   │   └── correlation_id.py
│   └── types.py
└── modules/
    ├── __init__.py
    ├── infrastructures/
    │   ├── __init__.py
    │   └── persistence/
    │       ├── __init__.py
    │       └── users.py
    ├── users/
    │   ├── __init__.py
    │   ├── dto/
    │   │   ├── __init__.py
    │   │   ├── create_user.py
    │   │   ├── update_user.py
    │   │   └── find_users.py
    │   ├── router.py
    │   ├── schemas.py
    │   ├── types.py
    │   ├── service.py
    │   ├── repository.py
    │   ├── dependencies.py
    │   └── exceptions.py
    └── orders/
        └── ...
```

## NestJS mapping

The layout mirrors the NestJS skill. Translate concepts, not file extensions:

| NestJS | FastAPI |
|---|---|
| `{feature}.controller.ts` | `router.py` |
| `{feature}.service.ts` | `service.py` |
| `dto/` | `dto/` |
| `type.ts` | `types.py` |
| `guards/` | `Depends` providers in `dependencies.py` |
| `interceptor/` | ASGI middleware |
| `@UseGuards()` | `Annotated[T, Depends(provider)]` |
| exception filter | exception handler |
| `{feature}.module.ts` + `index.ts` | `__init__.py` barrel |
| `module/infrastructures/` | `modules/infrastructures/` |

FastAPI has no guards, interceptors, pipes, or module decorators. Dependencies replace guards and decorators; middleware replaces interceptors; Pydantic replaces pipes; the barrel plus the router aggregator replace the module class. FastAPI adds one concept NestJS does not need: a response schema in `schemas.py`, because `response_model` filters the response.

## Import direction

The dependency graph is one-way:

```text
app.main
  └── app.router
        └── app.modules.{feature}          (barrel only)
              ├── router.py                ──────► dto/ + schemas.py
              ├── dependencies.py          ──────► app.modules.infrastructures
              │                                  └── {feature}/repository.py + types.py
              └── service.py / repository.py / types.py
                    └── app.common
```

- `app.common` imports nothing from `app.modules`.
- A feature imports another feature only through its barrel.
- A service imports its own `dto/` (input contracts), `repository.py`, `types.py`, and `app.common` — never a concrete adapter.
- An adapter imports only the feature's `repository.py` and `types.py`.
- A module `dependencies.py` is the only feature file allowed to import a concrete adapter.
- The adapter back-edge imports the feature's `repository.py` and `types.py` as submodules, never through the barrel, so the package graph stays acyclic at import time.
- `app.main` and `app.router` are composition points, not domain code.

## `app/main.py`

- `create_app()` builds the app; `app = create_app()` is the ASGI entrypoint.
- Lifespan owns app-scoped resources. Startup creates them before `yield`; shutdown disposes them after.
- Register middleware, exception handlers, and the root router in the factory.
- No route handlers, no business logic, no direct feature imports.

```python
from contextlib import asynccontextmanager

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.common.config import get_settings
from app.common.exception.handlers import register_exception_handlers
from app.common.middleware.correlation_id import CorrelationIdMiddleware
from app.router import api_router


@asynccontextmanager
async def lifespan(app: FastAPI):
    # Construct app-scoped adapters here.
    yield
    # Dispose app-scoped adapters here.


def create_app() -> FastAPI:
    settings = get_settings()
    app = FastAPI(
        title=settings.name,
        version=settings.version,
        lifespan=lifespan,
    )
    app.add_middleware(CorrelationIdMiddleware)
    app.add_middleware(
        CORSMiddleware,
        allow_origins=settings.cors_origins,
        allow_credentials=settings.cors_allow_credentials,
        allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
        allow_headers=["Authorization", "Content-Type", "X-Correlation-ID"],
        expose_headers=["X-Correlation-ID"],
        max_age=600,
    )
    register_exception_handlers(app)
    app.include_router(api_router)
    return app


app = create_app()
```

## `app/router.py`

- The aggregator owns the version prefix; module routers own resource prefixes.
- Include every feature router explicitly. Import-time discovery hides import errors and include order.
- One line per feature keeps the public API surface reviewable.

```python
from fastapi import APIRouter

from app.modules.orders import router as orders_router
from app.modules.users import router as users_router

api_router = APIRouter(prefix="/api/v1")
api_router.include_router(users_router)
api_router.include_router(orders_router)
```

## `app/common/config.py`

- One settings class per app. Environment variables are the source of truth.
- Cache the settings object; inject it where needed.
- Required values have no default, so a missing env var fails at startup rather than at request time.
- Keep secrets out of logs, exception messages, and OpenAPI output.

```python
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="APP_", extra="ignore")

    name: str = "api"
    version: str = "0.1.0"
    debug: bool = False
    cors_origins: list[str] = []
    cors_allow_credentials: bool = False
    internal_api_token: str


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

`internal_api_token` has no default on purpose: startup fails when `APP_INTERNAL_API_TOKEN` is missing.

## `app/common/dependencies/`

- Shared dependency providers only: current user, authorization, pagination, request context.
- A provider may read headers, parse query params, or reject access. It performs no domain writes.
- Return a typed value or raise 401/403. Never return `None` as an authorization result.
- When a shared provider needs an external system, define its port in `app/common/` and inject the adapter at a composition point. `app/common/` never imports a concrete adapter.
- Use `Annotated` aliases so handlers read as types, not as dependency plumbing.

```python
from typing import Annotated

from fastapi import Depends, Query
from pydantic import BaseModel, Field


class Pagination(BaseModel):
    limit: int = Field(default=20, ge=1, le=100)
    offset: int = Field(default=0, ge=0)


def get_pagination(
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    offset: Annotated[int, Query(ge=0)] = 0,
) -> Pagination:
    return Pagination(limit=limit, offset=offset)


PaginationDep = Annotated[Pagination, Depends(get_pagination)]
```

An authorization provider follows the same shape:

```python
from typing import Annotated

from fastapi import Depends, HTTPException, status


async def get_current_user_id(
    authorization: Annotated[str | None, Depends(get_bearer_token)],
) -> str:
    if authorization is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Not authenticated",
        )
    return decode_subject(authorization)


CurrentUserId = Annotated[str, Depends(get_current_user_id)]
```

`get_bearer_token` and `decode_subject` belong to an auth port defined under `app/common/`; the concrete adapter lives in `app/modules/infrastructures/` and is bound at a composition point. This skill defines the boundary, not the auth technology.

## `app/common/middleware/`

- Middleware handles transport concerns that need the raw ASGI request/response: correlation IDs, access logs, timing.
- If the concern needs the route, the service, or the authenticated user, write a dependency instead.
- Register middleware inside `create_app()` so the stack is explicit.
- Keep each middleware single-purpose and free of domain imports.

```python
from uuid import uuid4

from starlette.types import ASGIApp, Message, Receive, Scope, Send


class CorrelationIdMiddleware:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        headers = dict(scope["headers"])
        incoming = headers.get(b"x-correlation-id")
        correlation_id = incoming.decode() if incoming else str(uuid4())
        scope.setdefault("state", {})["correlation_id"] = correlation_id

        async def send_with_header(message: Message) -> None:
            if message["type"] == "http.response.start":
                message.setdefault("headers", []).append(
                    (b"x-correlation-id", correlation_id.encode())
                )
            await send(message)

        await self.app(scope, receive, send_with_header)
```

Handlers read the value through `request.state.correlation_id`; services receive it as an argument, never through a global.

## CORS

- `CORSMiddleware` is registered once in `create_app()`; never in a module router, service, or dependency.
- Read allowed origins from settings. The allowlist is per environment; production never inherits a development `localhost` entry.
- `allow_credentials=True` forbids `"*"` in `allow_origins`, `allow_methods`, and `allow_headers`. List every value explicitly.
- Without credentials, `"*"` is valid for methods and headers; still prefer explicit origins.
- Register CORS last so it wraps the other application middleware and adds headers to their responses, including error responses.
- Preflight is handled by the middleware; do not write `OPTIONS` routes.
- CORS is not authorization: non-browser clients ignore it, and it does not replace auth or CSRF protection.
- `expose_headers` only for headers the browser must read, such as the correlation ID.

```python
# inside create_app(), after the other add_middleware calls
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.cors_origins,
    allow_credentials=settings.cors_allow_credentials,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-Correlation-ID"],
    expose_headers=["X-Correlation-ID"],
    max_age=600,
)
```

The `CORSMiddleware` import comes from `fastapi.middleware.cors`. Allowed origins are data, not code: changing an environment never edits `main.py`.

## `app/common/exception/`

- `AppException` is the domain error base. Each subclass fixes `status_code` and `code`.
- Register four handlers: `AppException`, `RequestValidationError`, `StarletteHTTPException`, `Exception`.
- The response body is always `{ "detail": str, "code": str }`, plus optional `details`.
- The catch-all logs the exception and returns a generic 500. Clients never see tracebacks, SQL, hostnames, or adapter messages.
- Handlers translate and log only; no business logic.

```python
# app/common/exception/app_exception.py
class AppException(Exception):
    status_code: int = 500
    code: str = "INTERNAL_ERROR"

    def __init__(self, detail: str, *, details: object | None = None) -> None:
        super().__init__(detail)
        self.detail = detail
        self.details = details
```

```python
# app/common/exception/handlers.py
import logging

from fastapi import FastAPI, Request
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

from app.common.exception.app_exception import AppException

logger = logging.getLogger(__name__)


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppException)
    async def handle_app_exception(
        request: Request, exc: AppException
    ) -> JSONResponse:
        content: dict[str, object] = {"detail": exc.detail, "code": exc.code}
        if exc.details is not None:
            content["details"] = jsonable_encoder(exc.details)
        return JSONResponse(status_code=exc.status_code, content=content)

    @app.exception_handler(RequestValidationError)
    async def handle_validation_error(
        request: Request, exc: RequestValidationError
    ) -> JSONResponse:
        return JSONResponse(
            status_code=422,
            content={
                "detail": "Validation failed",
                "code": "VALIDATION_ERROR",
                "details": jsonable_encoder(exc.errors()),
            },
        )

    @app.exception_handler(StarletteHTTPException)
    async def handle_http_exception(
        request: Request, exc: StarletteHTTPException
    ) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"detail": str(exc.detail), "code": "HTTP_ERROR"},
        )

    @app.exception_handler(Exception)
    async def handle_unhandled_exception(
        request: Request, exc: Exception
    ) -> JSONResponse:
        logger.error(
            "Unhandled exception",
            exc_info=exc,
            extra={"path": request.url.path},
        )
        return JSONResponse(
            status_code=500,
            content={"detail": "Internal server error", "code": "INTERNAL_ERROR"},
        )
```

## `app/common/types.py`

- Put only cross-feature types here — enums, aliases, pagination wrappers used by two or more features.
- Feature-private types belong in `module/{feature}/types.py`.
- Domain types are plain Python: dataclasses, enums, `TypedDict` when a mapping is genuinely structural. No Pydantic, no FastAPI, no adapter imports.
- `app/common/types.py` never imports from `app/modules/`.

```python
from dataclasses import dataclass
from typing import Generic, TypeVar

T = TypeVar("T")


@dataclass(frozen=True, slots=True)
class Page(Generic[T]):
    items: list[T]
    total: int
```

## `app/modules/infrastructures/`

- Adapters only: database repositories, message producers/consumers, external API clients.
- One folder per external system (`persistence/`, `messaging/`, `payments/`). No cross-imports between adapters.
- An adapter implements a protocol owned by the feature. It may import `{feature}/repository.py` and `{feature}/types.py`; it imports no router, DTO, schema, service, dependency, or exception.
- Import those two files as submodules (`app.modules.users.repository`), never through the feature barrel — the barrel imports `dependencies.py`, which imports the adapter, and going back through it creates a package cycle.
- Adapters make no domain decisions. They translate between the protocol and the external system.
- Bind adapters at composition points: app-scoped resources in `main.py` lifespan, feature providers in `dependencies.py`.
- Never instantiate an adapter inside a service or router.
- Do not build a placeholder adapter before the technology is chosen.

```python
# app/modules/infrastructures/persistence/users.py
from uuid import UUID

from app.modules.users.repository import UserRepository
from app.modules.users.types import User


class InMemoryUserRepository(UserRepository):
    def __init__(self) -> None:
        self._users: dict[UUID, User] = {}

    async def add(self, user: User) -> User:
        self._users[user.id] = user
        return user

    async def get(self, user_id: UUID) -> User | None:
        return self._users.get(user_id)

    async def get_by_email(self, email: str) -> User | None:
        return next(
            (user for user in self._users.values() if user.email == email),
            None,
        )

    async def find(
        self, search: str, *, limit: int, offset: int
    ) -> list[User]:
        users = list(self._users.values())
        if search:
            users = [user for user in users if search.lower() in user.name.lower()]
        return users[offset : offset + limit]

    async def update(self, user: User) -> User:
        self._users[user.id] = user
        return user

    async def delete(self, user_id: UUID) -> bool:
        return self._users.pop(user_id, None) is not None
```

`InMemoryUserRepository` is a structural example. Replace it with the chosen persistence adapter; the protocol and the wiring stay the same.

## Wiring adapters

- App-scoped adapter: construct once in lifespan, expose through a provider, reuse across requests.
- Request-scoped resource: create per request, close in a `yield` dependency.
- Feature provider: `dependencies.py` chooses the adapter and returns the service.
- Never cache a request-scoped resource in a module-level variable.

```python
# app/modules/users/dependencies.py
from functools import lru_cache
from typing import Annotated

from fastapi import Depends

from app.modules.infrastructures.persistence.users import InMemoryUserRepository

from .repository import UserRepository
from .service import UserService


@lru_cache
def get_user_repository() -> UserRepository:
    return InMemoryUserRepository()


UserRepositoryDep = Annotated[UserRepository, Depends(get_user_repository)]


def get_user_service(repository: UserRepositoryDep) -> UserService:
    return UserService(repository)


UserServiceDep = Annotated[UserService, Depends(get_user_service)]
```

`@lru_cache` makes the adapter app-scoped. For a request-scoped adapter, drop the cache and use a `yield` dependency that closes the resource.

## Cross-module composition

- The consuming feature imports the provider and service contract from the provider's barrel.
- The provider feature never imports the consumer.
- If both directions are needed, extract the shared behavior into a third feature or `app/common/`.
- Do not share mutable adapter state between features.

```python
# app/modules/orders/dependencies.py
from typing import Annotated

from fastapi import Depends

from app.modules.users import UserService, get_user_service

from .repository import OrderRepository
from .service import OrderService


def get_order_service(
    repository: Annotated[OrderRepository, Depends(get_order_repository)],
    users: Annotated[UserService, Depends(get_user_service)],
) -> OrderService:
    return OrderService(repository, users)
```

`get_order_repository` follows the same pattern as `get_user_repository`.

## Project review checklist

- `main.py` contains no routes and no feature imports.
- `router.py` lists every feature explicitly.
- `app/common/` has no import from `app/modules/`.
- `CORSMiddleware` is registered once in `create_app()`; no CORS in module code.
- `allow_credentials=True` is never combined with `"*"` origins, methods, or headers.
- No deprecated `@app.on_event`.
- No concrete adapter import outside `main.py` and module `dependencies.py`.
- No feature imports another feature's internals.
- No cycles between feature packages.
- Every feature has `dto/`; DTOs are Pydantic `BaseModel` subclasses with validation.
- DTOs are input-only; response schemas live in `schemas.py`.
- Every non-streaming route declares `response_model`; 204, JSON Lines, and SSE routes omit it.
- JSON Lines routes leave `response_class` default and annotate `AsyncIterable[ItemRead]`; SSE routes set `response_class=EventSourceResponse` and annotate `AsyncIterable[...]`.
- Streaming routes declare static paths before `/{id}`.
- Services import no FastAPI/Starlette symbols, including `fastapi.sse`.
