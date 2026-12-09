# FastAPI Feature Module Rules

## Module layout

Each feature is a self-contained slice under `app/modules/{feature}/`:

```
app/modules/users/
├── __init__.py       # public surface (barrel)
├── dto/
│   ├── __init__.py
│   ├── create_user.py    # CreateUserDto
│   ├── update_user.py    # UpdateUserDto
│   └── find_users.py     # FindUsersDto
├── router.py         # HTTP layer
├── schemas.py        # response models for response_model
├── types.py          # domain entities, enums, value objects
├── service.py        # business logic
├── repository.py     # Protocol (port)
├── dependencies.py   # composition point (adapter -> service)
└── exceptions.py     # module-specific AppException subclasses
```

- One folder per feature. Use the plural resource name: `users/`, `orders/`, `payments/`.
- Every file keeps the name above. Do not rename `router.py` to `routes.py`, `dto/` to `dtos/`, or `dependencies.py` to `deps.py`.
- Keep one `schemas.py` and one `dependencies.py`. If either grows past what one reviewer can hold, split the feature, not the file.
- `dto/` holds input contracts; `schemas.py` holds response contracts. Never mix the two directions in one class.
- No feature code lives outside its folder, except shared code in `app/common/` and adapters in `app/modules/infrastructures/`.

## `__init__.py` — public surface

- Export exactly what another feature may use: `router`, the service class, the service provider, and domain types that appear in the service contract.
- Keep the barrel explicit with `__all__`.
- Never export DTOs, response schemas, the repository protocol, or module exceptions.
- Other features import this barrel; they never deep-import module files.

```python
# app/modules/users/__init__.py
from .dependencies import get_user_service
from .router import router
from .service import UserService
from .types import User, UserRole

__all__ = [
    "User",
    "UserRole",
    "UserService",
    "get_user_service",
    "router",
]
```

## `router.py` — HTTP layer

- Owns the resource prefix and tags.
- Binds request bodies and query groups to DTOs from `dto/`; imports response models from `schemas.py`.
- Declares `response_model` (except JSON Lines and SSE streaming), `status_code`, request DTO type, and query DTO type.
- Receives the service through a `Depends` alias.
- Passes the DTO to the service unchanged. No re-validation, no default filling.
- Maps domain objects to response schemas before returning.
- Delegates every operation to the service. No persistence, no adapter imports, no business rules.
- Raises `HTTPException` only for HTTP-level failures. Domain failures come from the service.
- Streaming routes are generator handlers; see Streaming JSON Lines and Streaming SSE below.

```python
from typing import Annotated
from uuid import UUID

from fastapi import APIRouter, Query, status

from .dependencies import UserServiceDep
from .dto import CreateUserDto, FindUsersDto, UpdateUserDto
from .schemas import UserRead
from .types import User

router = APIRouter(prefix="/users", tags=["users"])


def _to_read(user: User) -> UserRead:
    return UserRead.model_validate(user)


@router.post("", response_model=UserRead, status_code=status.HTTP_201_CREATED)
async def create_user(payload: CreateUserDto, service: UserServiceDep) -> UserRead:
    return _to_read(await service.create(payload))


@router.get("", response_model=list[UserRead])
async def list_users(
    filters: Annotated[FindUsersDto, Query()],
    service: UserServiceDep,
) -> list[UserRead]:
    users = await service.find(filters)
    return [_to_read(user) for user in users]


@router.get("/{user_id}", response_model=UserRead)
async def get_user(user_id: UUID, service: UserServiceDep) -> UserRead:
    return _to_read(await service.get(user_id))


@router.patch("/{user_id}", response_model=UserRead)
async def update_user(
    user_id: UUID,
    payload: UpdateUserDto,
    service: UserServiceDep,
) -> UserRead:
    return _to_read(await service.update(user_id, payload))


@router.delete("/{user_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_user(user_id: UUID, service: UserServiceDep) -> None:
    await service.delete(user_id)
```

Use `""` for the collection root. `"/"` produces `/users/` and a redirect from `/users`.

## `dto/` — input contracts

- One file per input shape, one Pydantic `BaseModel` per file. Name classes by operation: `CreateUserDto`, `UpdateUserDto`, `FindUsersDto`.
- DTOs are input-only: routers bind them, services receive them. They are never returned and never used as `response_model`.
- Validation belongs to the DTO: `Field`, `Annotated`, `field_validator`, `model_validator`. Services never re-validate, repair, or mutate input.
- Defaults belong to the DTO. Create DTOs may default; PATCH DTOs carry no defaults and reject an empty payload.
- DTOs import only domain types/enums (`..types`). They import no service, repository, router, adapter, or response schema.
- `dto/__init__.py` exports only the DTO classes used by the module router, service, and repository protocol.
- A query group with three or more parameters gets its own DTO (`FindUsersDto`) and is bound with `Query()`.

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

```python
# app/modules/users/dto/update_user.py
from typing import Annotated, Self

from pydantic import BaseModel, Field, field_validator, model_validator

from ..types import UserRole


class UpdateUserDto(BaseModel):
    name: Annotated[str | None, Field(min_length=1, max_length=255)] = None
    role: UserRole | None = None

    @field_validator("name")
    @classmethod
    def strip_name(cls, value: str | None) -> str | None:
        return value.strip() if value is not None else None

    @model_validator(mode="after")
    def require_change(self) -> Self:
        if not self.model_fields_set:
            raise ValueError("at least one field is required")
        return self
```

```python
# app/modules/users/dto/find_users.py
from pydantic import BaseModel, Field, field_validator


class FindUsersDto(BaseModel):
    search: str = ""
    limit: int = Field(default=20, ge=1, le=100)
    offset: int = Field(default=0, ge=0)

    @field_validator("search")
    @classmethod
    def strip_search(cls, value: str) -> str:
        return value.strip()
```

```python
# app/modules/users/dto/__init__.py
from .create_user import CreateUserDto
from .find_users import FindUsersDto
from .update_user import UpdateUserDto

__all__ = ["CreateUserDto", "FindUsersDto", "UpdateUserDto"]
```

### Defaults and partial updates

- Create: apply defaults in the DTO (`role: UserRole = UserRole.USER`). The service receives the value already set.
- PUT: full replacement. Defaults are allowed and mean "reset to default".
- PATCH: no defaults. Omitted means "leave unchanged". A `model_validator` rejects an empty payload.
- Read a PATCH payload with `model_dump(exclude_unset=True)`. Add `exclude_none=True` only when no field is clearable with `null`.
- Never write `if payload.name is None: payload.name = "..."` in a service.
- Use `EmailStr` only when the project installs `email-validator`; otherwise validate the format in the DTO with an explicit constraint.

## `schemas.py` — response contracts

- Response models only. One class per response shape: `UserRead`, `UserList`, `UserSummary`.
- No request fields, no DTO imports, no validation of client input.
- `response_model` uses these classes. FastAPI filters the output through them, so secrets and internal fields never leave the service boundary.
- Read models set `model_config = ConfigDict(from_attributes=True)` so a domain dataclass serializes directly.
- Keep response models free of business logic and repository calls.

```python
# app/modules/users/schemas.py
from uuid import UUID

from pydantic import BaseModel, ConfigDict

from .types import UserRole


class UserRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    name: str
    email: str
    role: UserRole
```

## `types.py` — domain types

- Domain entities, enums, and value objects as plain Python.
- No Pydantic, no FastAPI, no adapter imports.
- Freeze dataclasses when the entity is a value; use `slots=True` for compact instances.
- Keep feature-private types here. Export only types that appear in the public service contract.
- Domain types never carry HTTP concerns: no status codes, no request IDs, no JSON shapes.

```python
from dataclasses import dataclass
from enum import StrEnum
from uuid import UUID


class UserRole(StrEnum):
    ADMIN = "admin"
    USER = "user"


@dataclass(frozen=True, slots=True)
class User:
    id: UUID
    name: str
    email: str
    role: UserRole
```

`types.py` describes the domain. `dto/` describes the input wire; `schemas.py` describes the output wire. Mapping happens at the router edge.

## `service.py` — business logic

- Holds business rules and orchestration. No HTTP, no FastAPI imports, no `HTTPException`.
- Receives the repository through the constructor, typed as the protocol.
- Accepts DTOs from `dto/` (`CreateUserDto`, `UpdateUserDto`, `FindUsersDto`) — they arrive already validated.
- Returns domain objects or lists of domain objects. Never returns a response schema.
- Raises module exceptions (`AppException` subclasses), never raw `Exception` or `HTTPException`.
- Does not apply defaults, re-validate DTOs, or mutate the input.
- Runs independent async work in parallel. Keeps multi-step writes inside one transaction boundary.
- No adapter imports. Persistence details stay behind the protocol.

### Atomic writes

- Never `SELECT` before a write to decide whether to write (check-then-act). Attempt the write; the `WHERE` clause or a database constraint decides.
- A write that needs an existing row does not pre-read it: the adapter raises `RecordNotFound` (404) when the statement matches no row.
- Uniqueness is enforced by the database: the adapter raises `UniqueViolation`, and the service maps `exc.constraint` to the module exception (`EmailAlreadyRegistered`); an unknown constraint becomes a generic 409 `Conflict`. No `get_by_email`-then-`add`.
- A business condition belongs in the write (`WHERE status = ...`) or in the locking/OCC patterns of `read-committed` / `snapshot-isolation`. A Python `if` around a read is not a guard.
- Read-only lookups may return `None` and raise `UserNotFound`; only the write path skips the pre-check.
- A rowcount check on one statement (`delete(...) -> bool`) is atomic and allowed.
- One write statement needs no explicit transaction. Multi-step invariants stay inside one service-owned transaction boundary.

```python
from uuid import UUID, uuid4

from .dto import CreateUserDto, FindUsersDto, UpdateUserDto
from .exceptions import EmailAlreadyRegistered, UserNotFound
from .repository import UniqueViolation, UserRepository
from .types import User


class UserService:
    def __init__(self, repository: UserRepository) -> None:
        self._repository = repository

    async def create(self, payload: CreateUserDto) -> User:
        user = User(
            id=uuid4(),
            name=payload.name,
            email=payload.email,
            role=payload.role,
        )
        try:
            return await self._repository.add(user)
        except UniqueViolation as exc:
            raise EmailAlreadyRegistered(payload.email) from exc

    async def get(self, user_id: UUID) -> User:
        user = await self._repository.get(user_id)
        if user is None:
            raise UserNotFound(user_id)
        return user

    async def find(self, filters: FindUsersDto) -> list[User]:
        return await self._repository.find(
            filters.search,
            limit=filters.limit,
            offset=filters.offset,
        )

    async def update(self, user_id: UUID, payload: UpdateUserDto) -> User:
        return await self._repository.update(user_id, payload)

    async def delete(self, user_id: UUID) -> None:
        deleted = await self._repository.delete(user_id)
        if not deleted:
            raise UserNotFound(user_id)
```

Transaction boundaries belong to the service. The adapter exposes unit-of-work primitives; the service decides which business operation is atomic. Database isolation and locking rules live in the transaction skills, not here.

## `repository.py` — port

- One `Protocol` per aggregate.
- Read methods speak domain types and return `Domain | None`; write methods may accept input DTOs from `dto/` and return domain objects.
- No ORM models, SQL strings, sessions, response schemas, or HTTP objects in the protocol.
- Declare the exceptions an adapter may raise next to the methods (`UniqueViolation`). `RecordNotFound` lives in `app/common/exception/` because every feature's adapter raises it.
- The adapter translates ORM errors into these exceptions. ORM error codes and messages never leave the adapter.
- No business rules. A method answers a data question; the service decides what it means.
- Keep the protocol small: only the operations the service actually uses.

```python
from typing import Protocol
from uuid import UUID

from .dto import UpdateUserDto
from .types import User


class UniqueViolation(Exception):
    def __init__(self, constraint: str) -> None:
        super().__init__(constraint)
        self.constraint = constraint


class UserRepository(Protocol):
    async def add(self, user: User) -> User: ...  # raises UniqueViolation

    async def get(self, user_id: UUID) -> User | None: ...

    async def find(
        self, search: str, *, limit: int, offset: int
    ) -> list[User]: ...

    async def update(
        self, user_id: UUID, payload: UpdateUserDto
    ) -> User: ...  # raises RecordNotFound

    async def delete(self, user_id: UUID) -> bool: ...
```

## Streaming JSON Lines

Use JSON Lines only when the client consumes a sequence incrementally. For a fixed list, return a normal list with `response_model`.

### Router

- The path operation is an async generator; annotate it `AsyncIterable[ItemRead]`.
- Omit `response_model` entirely (do not pass `response_model=None`) and leave `response_class` at its default.
- Declare static stream paths before `/{id}` routes; FastAPI matches in declaration order.
- Yield one response schema per item; map domain objects at the edge.
- Run authorization and existence checks in a dependency, not inside the generator.

```python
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

### Service and repository

```python
# service.py
from collections.abc import AsyncIterator

class UserService:
    ...
    async def ensure_stream_allowed(self) -> None:
        # Authorization/existence rule; raise an AppException subclass on failure.
        return None

    async def stream_all(self) -> AsyncIterator[User]:
        async for user in self._repository.stream_all():
            yield user
```

```python
# repository.py
from collections.abc import AsyncIterator

class UserRepository(Protocol):
    ...
    def stream_all(self) -> AsyncIterator[User]: ...
```

```python
# dependencies.py
async def require_stream_access(service: UserServiceDep) -> None:
    await service.ensure_stream_allowed()
```

- The protocol method is a regular `def` returning an async iterator; the adapter implements it as an async generator.
- Add `stream_all` to the protocol only when a service actually streams; do not give every repository a streaming method.
- The adapter chooses the mechanism (server-side cursor, batched reads); it never materializes the full result.
- Keep write transactions short. A request-scoped `yield` dependency stays open until the stream finishes.
- Close cursors and sessions in `finally`; a client disconnect cancels the generator.

### Errors

- `StreamingResponse` sends the status and headers before the first item. An exception before or during iteration cannot become a normal 4xx/5xx `{detail, code}` response.
- Pre-stream checks belong in a dependency. Mid-stream failures abort the stream and are logged.
- If the protocol must carry errors in-band, define an explicit error item schema; never yield a domain error object that clients cannot distinguish from data.
- A truncated stream is a failure; document that the client must detect it.

## Streaming SSE

Use SSE when the client consumes `text/event-stream` events: chat tokens, notifications, progress. Use JSON Lines for plain item streams; return a normal list for a fixed small result. SSE requires FastAPI 0.135+.

### Router

- Set `response_class=EventSourceResponse`; the path operation must be a generator.
- Omit `response_model` entirely (do not pass `response_model=None`). FastAPI derives the item type from the return annotation only when `response_model` is not passed.
- Annotate `AsyncIterable[ServerSentEvent]` when yielding named events, or `AsyncIterable[ItemRead]` when yielding plain items. A sync generator uses `Iterable[...]`.
- `EventSourceResponse` sets `Content-Type: text/event-stream`; do not set it manually.
- Do not add cache or heartbeat headers: FastAPI sets `Cache-Control: no-cache`, `X-Accel-Buffering: no`, and sends a `: ping` comment every 15 seconds of idleness.
- Declare static stream paths before `/{id}` routes; FastAPI matches in declaration order.
- Run authorization and existence checks in a dependency, not inside the generator.

```python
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

### DTO and service

- A POST body binds a DTO from `dto/`; FastAPI validates it before the generator starts, so invalid input gets the normal 422 `{detail, code}` response.
- The service accepts the DTO and yields domain objects. It imports neither `ServerSentEvent` nor `EventSourceResponse`.
- The router maps each domain object to a response schema and wraps it in an event.

```python
# dto/chat_prompt.py
from typing import Annotated

from pydantic import BaseModel, Field


class ChatPromptDto(BaseModel):
    text: Annotated[str, Field(min_length=1, max_length=4000)]
```

```python
# service.py
from collections.abc import AsyncIterator

from .dto import ChatPromptDto
from .types import ChatToken


class ChatService:
    async def stream_reply(self, prompt: ChatPromptDto) -> AsyncIterator[ChatToken]:
        for word in prompt.text.split():
            yield ChatToken(text=word)
```

### Event fields

- Plain yielded items are JSON-encoded into `data:` and validated against the return annotation; FastAPI documents the item schema.
- `ServerSentEvent(data=...)` always JSON-encodes, including strings: `data="hi"` becomes `data: "hi"` on the wire.
- `raw_data=` writes the string verbatim. Use it for plain text tokens and sentinels such as `[DONE]`.
- `data` and `raw_data` are mutually exclusive; setting both raises `ValueError` when the event is constructed.
- `event=` selects the client event name (`addEventListener("token", ...)`); omit it for the default `message` event.
- `id=` enables resume via `Last-Event-ID`; it must be single-line, contain no null bytes, and increase monotonically. `retry=` is a non-negative reconnect delay in milliseconds.
- `ServerSentEvent` is a transport wrapper, not a data model: FastAPI does not derive an item schema from it. If the payload schema matters, yield plain response schemas or document the payload in the route description.
- SSE is UTF-8 text. Base64-encode binary payloads or use another transport.

### POST and browsers

- SSE works with any HTTP method. POST fits body-carrying protocols such as MCP and chat.
- Native `EventSource` only issues GET and cannot set `Authorization` or custom headers. A POST SSE route needs a `fetch` client that reads `response.body` and parses `text/event-stream`; document that constraint.
- `EventSource` sends cookies only with `withCredentials: true`; that requires `allow_credentials=True` and an exact origin, never `"*"`.
- A cross-origin browser `fetch` POST with a JSON body triggers CORS preflight; the CORS allowlist must include `Content-Type` and `Authorization`.
- `EventSource` reconnects automatically and sends `Last-Event-ID`; a POST fetch client must implement reconnect and resend the header itself.
- A retried POST can repeat work; use an idempotency key or resumable `id` when retries matter.

### Errors

- Status and headers are sent before the first event. An exception inside the generator cannot become a normal 4xx/5xx `{detail, code}` response.
- Pre-stream checks belong in a dependency. Body validation happens before the generator and keeps the normal 422 response.
- A mid-stream failure cannot change the status. Emit an explicit `event: error` with a safe payload if the protocol defines it, then stop; otherwise abort and log.
- Never put exception text, SQL, or adapter errors into an error event.
- Close cursors and sessions in `finally`; a client disconnect cancels the generator.
- A truncated stream is a failure; document how the client detects it (EOF/reader error, missing `done` event).

## `dependencies.py` — composition point

- The only feature file allowed to import a concrete adapter.
- Builds the repository adapter and the service.
- Exports `Annotated` aliases for routers and for other features.
- App-scoped adapters use `@lru_cache`; request-scoped resources use a `yield` dependency that closes them.
- Provider names follow `get_<thing>`; aliases follow `<Thing>Dep`.
- Never perform I/O at import time.

```python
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

For a request-scoped adapter:

```python
async def get_user_repository() -> AsyncIterator[UserRepository]:
    async with build_repository() as repository:
        yield repository
```

Do not cache that provider.

## `exceptions.py` — module errors

- Subclass `AppException`. Fix `status_code` and `code` as class attributes.
- Codes are uppercase snake case: `USER_NOT_FOUND`, `EMAIL_ALREADY_REGISTERED`.
- Messages are safe for clients: no SQL, no hostnames, no stack traces, no internal IDs beyond the resource identifier.
- No exception handlers here. Handlers live in `app/common/exception/handlers.py`.

```python
from uuid import UUID

from app.common.exception.app_exception import AppException


class UserNotFound(AppException):
    status_code = 404
    code = "USER_NOT_FOUND"

    def __init__(self, user_id: UUID) -> None:
        super().__init__(f"User {user_id} not found")


class EmailAlreadyRegistered(AppException):
    status_code = 409
    code = "EMAIL_ALREADY_REGISTERED"

    def __init__(self, email: str) -> None:
        super().__init__(f"Email {email} is already registered")
```

## Cross-module imports

- A consuming feature imports only the provider's barrel: `from app.modules.users import UserService, get_user_service`.
- The provider never imports the consumer. Keep the graph one-way.
- Do not import `app.modules.users.dto`, `repository`, `schemas`, `router`, or `exceptions` from another feature.
- If two features need the same behavior, extract a third feature or move shared code to `app/common/`.
- A circular import is a design error; do not fix it with a local import inside a function unless the cycle is provably at the type-only edge and documented.

```python
# app/modules/orders/service.py — depends on the users contract, never its internals
from uuid import UUID, uuid4

from app.modules.users import UserService

from .dto import CreateOrderDto
from .repository import OrderRepository
from .types import Order


class OrderService:
    def __init__(self, repository: OrderRepository, users: UserService) -> None:
        self._repository = repository
        self._users = users

    async def create(self, payload: CreateOrderDto) -> Order:
        user = await self._users.get(payload.user_id)
        order = Order(id=uuid4(), user_id=user.id, total=payload.total)
        return await self._repository.add(order)
```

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

## Module review checklist

| Violation | Fix |
|---|---|
| Module has no `dto/` folder | Add `dto/` with one `BaseModel` per input shape |
| Router calls a repository or adapter | Move the operation into the service |
| Service imports `fastapi`, `starlette`, or `fastapi.sse`, or raises `HTTPException` | Raise an `AppException` subclass and return domain objects |
| DTO used as `response_model` | Split it into a DTO and a response schema |
| Default applied inside the service | Move it into the DTO |
| PATCH DTO carries defaults | Remove them; omitted means unchanged |
| DTO imports a service, repository, or router | Keep it to domain types only |
| Service re-validates or mutates the DTO | Move validation into the DTO |
| Service reads a row before writing to decide whether to write | Attempt the write; let `WHERE` or the constraint decide |
| Service pre-checks uniqueness (`get_by_email` then `add`) | Map `UniqueViolation` from the adapter |
| Adapter leaks an ORM error code or message | Translate it to `UniqueViolation` or `RecordNotFound` |
| `update` reads, merges, then writes without OCC | Single conditional `UPDATE`, or lock/OCC per transaction skills |
| Repository protocol accepts a response schema, ORM model, or session | Keep to input DTOs, domain types, and protocol exceptions |
| Response returned as a domain object without `response_model` | Declare `response_model` and map at the router |
| JSON Lines route sets `response_model` or `response_class=StreamingResponse` | Omit `response_model`, keep the default response class, annotate `AsyncIterable[ItemRead]` |
| SSE route sets `response_class=StreamingResponse` or leaves the default | Set `response_class=EventSourceResponse` and annotate `AsyncIterable[...]` |
| SSE route passes `response_model` | Omit it; rely on the return annotation |
| SSE service imports `fastapi.sse` | Yield domain objects and build events in the router |
| `ServerSentEvent` sets both `data` and `raw_data` | Choose one; use `raw_data` for verbatim text |
| `data=` used for plain text or `[DONE]` | Use `raw_data` to avoid JSON quoting |
| Manual heartbeat loop or manual SSE headers | Remove them; FastAPI sends pings and sets the headers |
| POST SSE consumed with native `EventSource` | Use a `fetch` streaming client |
| Streaming route buffers with `list(...)` or `gather(...)` | Iterate the source and yield one item at a time |
| Authorization or existence check runs inside the generator | Move it to a dependency that runs before streaming |
| Streaming writes hold a long transaction | Close cursors/sessions in `finally` and keep write transactions short |
| Static stream path declared after `/{id}` | Declare `/stream` before the parameterized route |
| Another feature deep-imports `dto/` or `repository.py` | Import the service provider from the barrel |
| `app/common/` imports a feature | Move the shared piece into `common/` or invert the dependency |
| Adapter imports a router, DTO, schema, or service | Keep it to the protocol and domain types |
| Provider creates an app-scoped adapter per request | Cache the adapter or manage it in lifespan |
