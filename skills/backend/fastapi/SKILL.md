---
name: fastapi
description: FastAPI backend structure rules — modular feature layout, app factory, routers, Depends wiring, Pydantic DTOs, response schemas, middleware/CORS, streaming JSON Lines, SSE, background tasks, error boundaries. Use when building or reviewing FastAPI code.
---
# FastAPI Architecture

## Purpose
Structure FastAPI applications as a modular monolith: one self-contained folder per feature, explicit composition at the edges, and typed DTO boundaries. Persistence and other technology adapters sit behind module-owned protocols and are chosen separately.

## Agent Protocol

### Trigger
User request includes: `FastAPI structure`, `FastAPI architecture`, `FastAPI project layout`, `FastAPI modules`, `FastAPI routers`, `FastAPI dependency injection`, `FastAPI DTOs`, `FastAPI schemas`, `FastAPI middleware`, `FastAPI CORS`, `FastAPI streaming`, `FastAPI JSON Lines`, `FastAPI SSE`, `FastAPI Server-Sent Events`, `FastAPI EventSource`, `FastAPI background tasks`, `FastAPI BackgroundTasks`, `FastAPI error handling`.

### Input Context
- FastAPI 0.115+ with Pydantic v2; JSON Lines streaming requires 0.134+; SSE requires 0.135+
- Python 3.11+
- API version prefix (`/api/v1`)
- DTO validation with Pydantic `BaseModel`
- Scope is structure: persistence, auth technology, testing, and deployment are separate concerns
- Persistence adapter chosen separately — this skill defines the port, not the adapter

### Output Artifact
`app/` tree, `create_app()`, router aggregator, feature module skeleton, DTO classes, response schemas, repository protocols, dependency providers, exception handlers.

### Response Format
Produce artifact directly. No preamble, no postamble, no explanations.

### Completion Criteria
- `app/main.py` exposes `create_app()` and uses an async `lifespan`; no `@app.on_event`
- `app/router.py` includes every module router explicitly under `/api/v1`; no import-time auto-discovery
- Every feature lives in `app/modules/{feature}/`; its `__init__.py` exports `router`, the public service class, its provider, and only the domain types that appear in the service contract
- `app/common/` imports nothing from `app/modules/`
- CORS is configured once in `create_app()` from settings; `allow_credentials=True` never combines with `"*"` origins, methods, or headers
- Every feature has a `dto/` folder; every request body and multi-param query binds a DTO class from it
- DTOs are Pydantic `BaseModel` subclasses; all validation and defaults live in the DTO
- Response schemas live in `schemas.py`; DTOs and response schemas are separate classes
- Services accept DTOs and return domain objects; they never accept or return response schemas
- Write paths are atomic: no `SELECT` before a write; the `WHERE` clause or a DB constraint decides, and adapters translate ORM errors into port exceptions
- Every non-streaming route declares `response_model`; 204, JSON Lines, and SSE routes omit it
- JSON Lines routes annotate `AsyncIterable[ItemRead]`, leave `response_class` at its default, and run authorization/existence checks before streaming starts
- SSE routes are generator handlers with `response_class=EventSourceResponse`, annotate `AsyncIterable[...]`, and run authorization/existence checks before streaming starts
- Streaming routes yield one item per event and never buffer the full result
- Background task scheduling lives in the service through a scheduler port; tasks receive only plain values/IDs, open their own resources, and catch/log exceptions; no durable or long-running work runs in `BackgroundTasks`
- Services import no FastAPI/Starlette symbols
- Routers hold HTTP only: no business logic, no persistence access, no adapter imports
- Repositories are `Protocol`s; concrete adapters live in `app/modules/infrastructures/`
- Cross-module imports go through the feature barrel; no deep imports, no cycles
- Every error handler returns the shared `{detail, code}` body, preserves `HTTPException` headers, and hides internal error text
- Exception classes fix their `status_code` and `code`; handlers translate and log, they never map types to statuses

### Max Response Length
4096 tokens

## App factory

- `create_app()` builds and returns the `FastAPI` instance. `app = create_app()` at module level is the ASGI entrypoint.
- Pass `lifespan=lifespan`; use `@asynccontextmanager` for startup and shutdown. `@app.on_event` is deprecated.
- Register middleware, exception handlers, and the root router inside the factory. Order is explicit and reviewable.
- Lifespan owns app-scoped resources: construct adapters and pools before `yield`, dispose after.
- `main.py` holds no route handlers and no business logic.

```python
# app/main.py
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

## Routing

- `app/router.py` is the only aggregator: `api_router = APIRouter(prefix="/api/v1")`, then one explicit `include_router` per feature.
- A module router owns its resource prefix and tags: `APIRouter(prefix="/users", tags=["users"])`.
- Use `""` for the collection root so `/users` does not redirect to `/users/`.
- One module has one router. Routes live in the module that owns the resource.
- Handlers delegate to the service. They never instantiate services, touch repositories, or import adapters.
- Request bodies and multi-param queries are DTO classes from `dto/`; handlers pass the DTO to the service without re-validating it.
- Response models come from `schemas.py`, never from `dto/`.
- Declare `response_model` on every non-streaming route; set `status_code` explicitly for non-200.
- JSON Lines routes are generator handlers with no `response_model`; see Streaming JSON Lines.
- SSE routes set `response_class=EventSourceResponse`, are generator handlers, and have no `response_model`; see Streaming SSE.
- Prefer `Annotated[T, Depends(provider)]` aliases over default-value `Depends`.
- `HTTPException` is for HTTP-level failures; domain failures arrive from the service as `AppException` subclasses.

```python
# app/router.py
from fastapi import APIRouter

from app.modules.orders import router as orders_router
from app.modules.users import router as users_router

api_router = APIRouter(prefix="/api/v1")
api_router.include_router(users_router)
api_router.include_router(orders_router)
```

```python
# app/modules/users/router.py
from uuid import UUID

from fastapi import APIRouter, status

from .dependencies import UserServiceDep
from .dto import CreateUserDto
from .schemas import UserRead
from .types import User

router = APIRouter(prefix="/users", tags=["users"])


def _to_read(user: User) -> UserRead:
    return UserRead.model_validate(user)


@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
async def create_user(payload: CreateUserDto, service: UserServiceDep) -> UserRead:
    return _to_read(await service.create(payload))
```

## DTOs

- Each module has a `dto/` folder with one Pydantic `BaseModel` per input shape: `CreateUserDto`, `UpdateUserDto`, `FindUsersDto`.
- DTOs are input-only. Routers bind them from the body or query and pass them to the service; they are never used as `response_model`.
- All validation lives in the DTO: `Field`, `Annotated`, `field_validator`, `model_validator`. Services never re-validate, repair, or mutate input.
- Defaults live in the DTO. Create DTOs may default; PATCH DTOs carry no defaults and reject an empty payload.
- DTOs import only domain types/enums. They never import services, repositories, routers, adapters, or response schemas.
- Response contracts live in `schemas.py` and are separate classes.

```python
# app/modules/users/dto/create_user.py
from typing import Annotated

from pydantic import BaseModel, Field, field_validator

from ..types import UserRole


class CreateUserDto(BaseModel):
    name: Annotated[str, Field(min_length=1, max_length=255)]
    email: Annotated[str, Field(min_length=3, max_length=255)]
    role: UserRole = UserRole.USER

    @field_validator("name")
    @classmethod
    def strip_name(cls, value: str) -> str:
        stripped = value.strip()
        if not stripped:
            raise ValueError("name must not be blank")
        return stripped

    @field_validator("email")
    @classmethod
    def normalize_email(cls, value: str) -> str:
        return value.strip().lower()
```

## Streaming JSON Lines

- Use JSON Lines only when the client consumes items incrementally (exports, feeds, LLM output). For a small fixed list, return a normal list with `response_model`.
- FastAPI 0.134+ streams JSON Lines when a path operation is a generator (`yield`) and its return annotation is `AsyncIterable[ItemRead]` (or `Iterable[ItemRead]` for a sync generator).
- Leave `response_class` at its default. `StreamingResponse` is for raw strings and bytes, not JSON Lines.
- Omit `response_model` entirely. Passing `response_model` (even `None`) prevents FastAPI from deriving the item type from the annotation, so it falls back to `jsonable_encoder` and loses per-item validation, filtering, and the OpenAPI item schema.
- Always annotate the return type. Without it, the same `jsonable_encoder` fallback applies.
- Yield response schemas from `schemas.py`, not domain objects or ORM rows. Services expose `AsyncIterator[Domain]`; the router maps each item at the edge.
- Never buffer: iterate the source and yield one item at a time. Do not `list(...)`, `gather(...)`, or collect all rows first.
- The status line and headers are sent before the first item. Authorization, existence checks, and input validation must run in a dependency (or before streaming starts); an exception inside the generator cannot become a `{detail, code}` response.
- A mid-stream failure cannot change the status code. Abort and log, or yield an explicit error item only if the stream protocol defines one.
- Close cursors and sessions in `finally`. A client disconnect cancels the generator, and a request-scoped `yield` dependency stays open until the stream ends — do not hold a long transaction.
- Use an async generator for async I/O. A sync generator is advanced in a threadpool; blocking reads consume worker threads, so keep it for genuinely blocking sources.
- Declare static stream paths before `/{id}` routes; FastAPI matches routes in declaration order.
- FastAPI sets `Content-Type: application/jsonl`; do not set it manually.

```python
# app/modules/users/router.py
from collections.abc import AsyncIterable
from uuid import UUID

from fastapi import APIRouter, Depends

from .dependencies import UserServiceDep, require_stream_access
from .schemas import UserRead

router = APIRouter(prefix="/users", tags=["users"])


@router.get("/stream", dependencies=[Depends(require_stream_access)])
async def stream_users(service: UserServiceDep) -> AsyncIterable[UserRead]:
    async for user in service.stream_all():
        yield UserRead.model_validate(user)


@router.get("/{user_id}", response_model=UserRead)
async def get_user(user_id: UUID, service: UserServiceDep) -> UserRead:
    return UserRead.model_validate(await service.get(user_id))
```

`require_stream_access` is a normal `Depends` provider in `dependencies.py`; it runs before the generator and raises `AppException` for a regular error response.

## Streaming SSE

- Use SSE for `text/event-stream` consumed by browsers or SSE clients: chat tokens, progress, notifications. Use JSON Lines for plain item streams; return a normal list for a fixed small result.
- SSE requires FastAPI 0.135+ and imports `EventSourceResponse` / `ServerSentEvent` from `fastapi.sse`.
- Set `response_class=EventSourceResponse` and make the handler a generator (`async def` with `yield`). Without the response class FastAPI treats the generator as JSON Lines; without `yield` nothing streams.
- Omit `response_model` entirely. Passing it (even `None`) disables item-type extraction from the return annotation.
- Annotate the return type: `AsyncIterable[ServerSentEvent]` when yielding events with metadata, `AsyncIterable[ItemRead]` when yielding plain items. A sync generator uses `Iterable[...]`.
- Yield one event at a time; never `list(...)`, `gather(...)`, or buffer the full result.
- Plain yielded items are JSON-encoded into `data:` and validated against the annotation. `ServerSentEvent` is a transport wrapper: its `data` is always JSON-encoded, including strings. Use `raw_data=` for verbatim text and sentinels such as `[DONE]`; `data` and `raw_data` are mutually exclusive.
- `event=` selects the client event name; omit it for the default `message`. `id=` enables `Last-Event-ID` resume, must be single-line with no null bytes, and should increase monotonically. `retry=` is a non-negative reconnect delay in milliseconds.
- Do not add a heartbeat loop: FastAPI sends a `: ping` comment every 15 seconds of idleness. It also sets `Content-Type: text/event-stream`, `Cache-Control: no-cache`, and `X-Accel-Buffering: no`; do not set them manually.
- FastAPI does not derive an item schema from `ServerSentEvent`; document the payload or yield plain response schemas when the item schema matters.
- SSE is UTF-8 text. Base64-encode binary payloads or choose another transport.
- SSE works with any method, including POST, which fits body-carrying protocols such as MCP and chat. The POST body is a DTO validated before streaming; pass the DTO to the service.
- Native browser `EventSource` only issues GET and cannot set `Authorization` or custom headers. A POST SSE route needs a `fetch` streaming client that parses `text/event-stream`; document that client constraint.
- `EventSource` sends cookies only with `withCredentials: true`; that requires `allow_credentials=True` and an exact origin, never `"*"`.
- A cross-origin browser `fetch` POST with a JSON body triggers CORS preflight; the CORS allowlist must include `Content-Type` and `Authorization`.
- `EventSource` reconnects automatically and sends `Last-Event-ID`; a POST fetch client must implement reconnect and resend the header itself. A retried POST can repeat work: use an idempotency key or resumable `id` when that matters.
- Status and headers are sent before the first event. Authorization, existence checks, and body validation must finish before the generator runs; put checks in dependencies. An exception inside the generator cannot become a `{detail, code}` response.
- A mid-stream failure cannot change the status. If the protocol defines an error event, emit one with a safe payload and stop; otherwise abort and log. Never leak exception details.
- Close cursors and sessions in `finally`; a client disconnect cancels the generator and a request-scoped `yield` dependency stays open until the stream ends.
- Declare static stream paths before `/{id}` routes; FastAPI matches in declaration order.
- Services import no `fastapi.sse` symbols; they yield domain objects, and the router wraps them in events.

```python
# app/modules/chat/router.py
from collections.abc import AsyncIterable

from fastapi import APIRouter, Depends
from fastapi.sse import EventSourceResponse, ServerSentEvent

from .dependencies import ChatServiceDep, require_chat_access
from .dto import ChatPromptDto
from .schemas import ChatTokenRead

router = APIRouter(prefix="/chat", tags=["chat"])


@router.post(
    "/stream",
    response_class=EventSourceResponse,
    dependencies=[Depends(require_chat_access)],
)
async def stream_chat(
    prompt: ChatPromptDto,
    service: ChatServiceDep,
) -> AsyncIterable[ServerSentEvent]:
    async for token in service.stream_reply(prompt):
        yield ServerSentEvent(
            data=ChatTokenRead.model_validate(token),
            event="token",
        )
    yield ServerSentEvent(raw_data="[DONE]", event="done")
```

`require_chat_access` runs before the generator and raises `AppException` for a regular error response. `[DONE]` uses `raw_data` because `data` would JSON-quote it.

## Background tasks

- `BackgroundTasks` is for small, best-effort work after the response: notifications, emails, audit entries, cache invalidation. It is not a job queue.
- Heavy, long-running, retryable, or durable work goes to a queue and worker (Celery, ARQ, Dramatiq, RQ): the service enqueues and the route returns. In-process tasks die with the process and are never retried.
- Work that must not be lost is persisted first (transactional outbox or job row, in the same transaction as the domain write) and consumed by a worker. Never rely on `BackgroundTasks` for guaranteed delivery.
- The route only calls the service. Scheduling is the service's job: the service calls a `TaskScheduler` port, and an adapter wrapping `BackgroundTasks` implements it in `app/modules/infrastructures/`, bound in the module `dependencies.py`.
- Services import no FastAPI symbols; `BackgroundTasks` appears only in the adapter and in the provider that builds it.
- The task function lives in the feature module (`tasks.py`), takes plain values, and is module-level: never pass a bound method of the request-scoped service, which would carry its closed DB session into the task.
- Pass IDs and primitives only - never a request-scoped object: no DB session, ORM entity, `Request`, `Response`, or the `BackgroundTasks` object itself. Since FastAPI 0.106, `yield` dependencies (`scope="request"`, the default) are not kept open for tasks; open a fresh resource inside the task.
- A sync task runs in a threadpool; an `async def` task runs on the event loop. Use async only for non-blocking async I/O; a blocking call in an async task stalls every request on that worker.
- Tasks run after the response: they cannot change status, headers, or body, and their exceptions never reach the client. Wrap the body in `try/except`, log with context, and never fail silently.
- Tasks of one request run sequentially in the order added; tasks from different requests run concurrently. Do not rely on cross-request ordering; guard shared state.
- Keep tasks short - they share the process with live requests. The same task added twice runs twice: make it idempotent when duplicates matter.
- Nothing awaits the task and its return value is discarded: report progress through logs or persisted state, never through the request.

```python
# app/common/tasks.py
from typing import Any, Callable, Protocol


class TaskScheduler(Protocol):
    def schedule(
        self, func: Callable[..., Any], /, *args: object, **kwargs: object
    ) -> None: ...
```

`app/modules/infrastructures/tasks/scheduler.py` implements it: `schedule` forwards to `BackgroundTasks.add_task`. `dependencies.py` builds it from the injected `BackgroundTasks` and passes it to the service provider.

```python
# app/modules/users/service.py
class UserService:
    def __init__(
        self, repository: UserRepository, scheduler: TaskScheduler
    ) -> None:
        self._repository = repository
        self._scheduler = scheduler

    async def create(self, payload: CreateUserDto) -> User:
        user = await self._repository.add(
            User(name=payload.name, email=payload.email)
        )
        self._scheduler.schedule(send_welcome_email, user.id)
        return user
```

```python
# app/modules/users/router.py
@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
async def create_user(payload: CreateUserDto, service: UserServiceDep) -> UserRead:
    return _to_read(await service.create(payload))
```

```python
# app/modules/users/tasks.py
import logging
from uuid import UUID

logger = logging.getLogger(__name__)


async def send_welcome_email(user_id: UUID) -> None:
    try:
        async with unit_of_work() as uow:  # task-owned resource, not the request's
            user = await uow.users.get(user_id)
            if user is not None:
                await uow.mailer.send_welcome(user.email)
    except Exception:
        logger.exception("welcome email failed", extra={"user_id": str(user_id)})
```

## common/config.py

- One `Settings(BaseSettings)` in `app/common/config.py`; environment variables are the only source.
- `get_settings()` is cached with `@lru_cache`; inject it, never call it deep in business code.
- No `os.getenv` scattered across features.
- Required secrets have no defaults; startup fails fast when missing.
- Never log settings or secrets.

```python
# app/common/config.py
from functools import lru_cache

from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="APP_", extra="ignore")

    name: str = "api"
    version: str = "0.1.0"
    debug: bool = False
    cors_origins: list[str] = []
    cors_allow_credentials: bool = False


@lru_cache
def get_settings() -> Settings:
    return Settings()
```

## common/dependencies

- Shared providers only: current user/authorization, pagination, request context. Feature-specific providers live in module `dependencies.py`.
- A dependency may parse input or decide access; it performs no business writes.
- Unauthorized raises 401, forbidden raises 403. Never return `None` to mean "not allowed".
- Use `Annotated` aliases; never call a dependency function manually from a handler.
- When a shared provider needs an external system, define its port in `app/common/` and inject the adapter at a composition point; `app/common/` never imports a concrete adapter.
- Promote a provider to `common/dependencies/` when a second feature needs it.

```python
# app/common/dependencies/pagination.py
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

## common/middleware

- Middleware is for transport-level concerns: correlation ID, access logging, timing.
- Use `Depends` when the concern needs route/service context; use middleware when it needs the raw request/response.
- One responsibility per middleware; register it in `create_app()`.
- No business logic, no persistence, no schema imports.

```python
# app/common/middleware/correlation_id.py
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

## CORS

- CORS is app-level: register `CORSMiddleware` once in `create_app()`; never in a module router, service, or dependency.
- Origins come from settings, never from a hardcoded list in code.
- `allow_credentials=True` forbids `"*"` in `allow_origins`, `allow_methods`, and `allow_headers`; list every origin, method, and header explicitly.
- Without credentials, `"*"` is allowed for methods and headers; still prefer explicit origins.
- Register CORS last so it wraps the other application middleware and adds headers to their responses, including error responses.
- Do not add an `OPTIONS` route for preflight; `CORSMiddleware` answers it.
- CORS is a browser relaxation, not authorization. Non-browser clients ignore it; pair it with auth and CSRF protection.
- `expose_headers` only for response headers the browser must read; do not expose everything.

```python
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

## common/exception

- `AppException` is the base for domain failures: `status_code`, `code`, `detail`, optional `details`.
- Module exceptions subclass it in the module's `exceptions.py`; handlers stay global in `app/common/exception/`.
- Every exception class fixes `status_code` and `code` as class attributes; handlers never map exception types to status codes with `isinstance` chains.
- `code` is a stable machine-readable constant in `SCREAMING_SNAKE_CASE`: clients branch on it, never on `detail`. `detail` is a short human-readable message and may change.
- 4xx for client faults, 5xx for server faults. Never return a 2xx with an error body.
- `details` carries only safe structured data (validation errors, allowed alternatives). No traceback, SQL, table name, adapter message, secret, or internal host in `detail` or `details`.
- Register handlers for `AppException`, `RequestValidationError`, `StarletteHTTPException`, and `Exception` in `register_exception_handlers(app)`, called once from `create_app()`; no handler is registered anywhere else.
- Register `StarletteHTTPException`, not FastAPI's `HTTPException`: FastAPI's subclasses it, and Starlette internals raise the Starlette one.
- Error body is always `{ "detail": str, "code": str }`; `details` is optional. The same shape covers Starlette's own 404 and 405, not just domain errors.
- `HTTPException` responses keep `exc.headers`: `WWW-Authenticate` on 401, `Allow` on 405, `Retry-After` on 429/503. Dropping them breaks the HTTP contract.
- `HTTPException` is for HTTP-level failures only (auth, unknown route, method). Domain code raises `AppException` subclasses; domain exceptions never subclass `HTTPException`.
- `RecordNotFound` (`app/common/exception/`) is the generic 404 an adapter raises when a write matches no row; it subclasses `AppException`, so the shared handler covers it. Module-specific 404 codes stay on the read path.
- `RequestValidationError` returns 422 with sanitized `details`: keep `loc`, `msg`, `type`; drop `input` and `ctx`, which can echo passwords or PII. Never return `exc.body`.
- Log by severity: 5xx with `exc_info`, correlation ID, method, and path; 4xx at most a warning without a stack trace. Never log bodies, headers, or tokens.
- The catch-all `Exception` handler logs server-side and returns a fixed generic 500 message. Never put `str(exc)` in the response.
- A handler always returns a `Response` and never raises: it runs outside the route, so its own failure cannot be handled.
- Handlers contain no business logic; they translate and log.
- After a stream starts, an exception cannot become an error body; abort and log (see Streaming JSON Lines and Streaming SSE).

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
# app/modules/users/exceptions.py
from uuid import UUID

from app.common.exception.app_exception import AppException


class UserNotFound(AppException):
    status_code = 404
    code = "USER_NOT_FOUND"

    def __init__(self, user_id: UUID) -> None:
        super().__init__(f"User {user_id} not found")
```

```python
# app/common/exception/record_not_found.py
from app.common.exception.app_exception import AppException


class RecordNotFound(AppException):
    status_code = 404
    code = "RECORD_NOT_FOUND"
```

```python
# app/common/exception/handlers.py
import logging
from typing import Any

from fastapi import FastAPI, Request
from fastapi.encoders import jsonable_encoder
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

from app.common.exception.app_exception import AppException

logger = logging.getLogger(__name__)


def _context(request: Request) -> dict[str, str]:
    return {
        "method": request.method,
        "path": request.url.path,
        "correlation_id": getattr(request.state, "correlation_id", "-"),
    }


def _validation_details(exc: RequestValidationError) -> list[dict[str, Any]]:
    return [
        {"loc": error["loc"], "msg": error["msg"], "type": error["type"]}
        for error in exc.errors()
    ]


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppException)
    async def handle_app_exception(
        request: Request, exc: AppException
    ) -> JSONResponse:
        if exc.status_code >= 500:
            logger.error("Application error", exc_info=exc, extra=_context(request))
        content: dict[str, object] = {"detail": exc.detail, "code": exc.code}
        if exc.details is not None:
            content["details"] = jsonable_encoder(exc.details)
        return JSONResponse(status_code=exc.status_code, content=content)

    @app.exception_handler(RequestValidationError)
    async def handle_validation_error(
        request: Request, exc: RequestValidationError
    ) -> JSONResponse:
        logger.warning("Validation failed", extra=_context(request))
        return JSONResponse(
            status_code=422,
            content={
                "detail": "Validation failed",
                "code": "VALIDATION_ERROR",
                "details": jsonable_encoder(_validation_details(exc)),
            },
        )

    @app.exception_handler(StarletteHTTPException)
    async def handle_http_exception(
        request: Request, exc: StarletteHTTPException
    ) -> JSONResponse:
        return JSONResponse(
            status_code=exc.status_code,
            content={"detail": str(exc.detail), "code": f"HTTP_{exc.status_code}"},
            headers=exc.headers,
        )

    @app.exception_handler(Exception)
    async def handle_unhandled_exception(
        request: Request, exc: Exception
    ) -> JSONResponse:
        logger.error("Unhandled exception", exc_info=exc, extra=_context(request))
        return JSONResponse(
            status_code=500,
            content={"detail": "Internal server error", "code": "INTERNAL_ERROR"},
        )
```

## common/types.py

- Shared types only when two or more modules use them; feature-private types live in the module's `types.py`.
- Domain types are plain dataclasses and enums. They import no Pydantic, FastAPI, or adapter code.
- `common/types.py` imports nothing from `app/modules/`.
- Use enums for shared constants; no raw string comparisons in business logic.

```python
# app/common/types.py
from dataclasses import dataclass
from typing import Generic, TypeVar

T = TypeVar("T")


@dataclass(frozen=True, slots=True)
class Page(Generic[T]):
    items: list[T]
    total: int
```

## modules/infrastructures

- `app/modules/infrastructures/` holds adapters only: persistence, messaging, external APIs.
- One folder per external system; no cross-imports between adapters.
- An adapter implements a protocol from a module's `repository.py`; it may import that module's `repository.py` and `types.py` only.
- Adapters contain no business rules and no domain decisions.
- Composition points bind adapters: `main.py` for app-scoped resources, module `dependencies.py` for module providers. Services and routers never import concrete adapters.
- App-scoped adapters live with the app lifespan; request-scoped resources are created per request. Do not share mutable state across adapters.
- Choose the technology first; no placeholder adapter before the decision.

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

## modules/{features}

- One folder per feature (`users/`, `orders/`): a self-contained modular slice.
- `dto/` holds input contracts with Pydantic validation; `schemas.py` holds response contracts.
- Public surface is the barrel `__init__.py`: `router`, the service class, the service provider, and the domain types that appear in the service contract. Everything else is private.
- No feature code outside its folder; shared code moves to `app/common/`.
- Import direction is one-way. If `orders` imports `users`, `users` never imports `orders`.
- Import another feature only through its barrel; deep imports of `dto/`, `repository.py`, `types.py`, `schemas.py`, `router.py`, or `exceptions.py` are forbidden.
- A cycle means the boundary is wrong: extract shared behavior into a third module or `app/common/`.
- Module anatomy, DTOs, response schemas, services, and provider patterns: `references/fastapi-module.md`.

## Related skills

- READ COMMITTED anomalies, locking, and deadlock retry: `read-committed`.
- Snapshot isolation and serialization-failure retry: `snapshot-isolation`.
- Postgres leader-follower read replica integration: `postgresql-replicate`.

## References

- Root tree, app factory, router aggregation, config, middleware, exceptions, infrastructure wiring: `references/fastapi-project.md`.
- Feature module anatomy, DTOs, response schemas, service, repository, dependencies, exceptions, cross-module example: `references/fastapi-module.md`.
