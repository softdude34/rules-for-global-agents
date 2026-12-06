# NestJS Module Structure Rules

## Layout

- Follow this tree exactly — no extra nesting, no renamed folders.
- `src/common/` holds shared code only — never feature-specific code.
- `src/module/` holds `infrastructures/` + one folder per feature.

```
src/
├── common/
│   ├── guards/
│   ├── interceptor/
│   ├── decorator/
│   ├── exception/
│   ├── middleware/
│   └── type.ts
└── module/
    ├── infrastructures/
    │   ├── TypeOrm/
    │   └── message/
    └── {features}/
        ├── dto/
        ├── guards/
        ├── type.ts
        ├── index.ts
        ├── {features}.service.ts
        ├── {features}.controller.ts
        └── {features}.module.ts
```

## common/type.ts (shared)

- Put only cross-feature types in `src/common/type.ts` — enums, interfaces, aliases used by 2+ features.
- Never put feature-private types in `src/common/type.ts` — they belong in `module/{features}/type.ts`.
- Never import from `module/{features}/type.ts` into `src/common/type.ts` — `common` never depends on `module/`.
- Use `enum` for shared constants — no hardcoded strings in business logic.

## Global setup (lives in `../SKILL.md`)

- `common/interceptor`, `common/decorator`, `common/exception`, `common/middleware`, global `ValidationPipe`, and `module/infrastructures/` rules are global — see `../SKILL.md`, not here.

## module/{features}

- One folder per feature (e.g., `users/`, `auth/`, `orders/`) — self-contained slice.
- Never place feature code outside its folder — except shared code in `src/common/` and adapters in `infrastructures/`.
- Never import deep paths across features (e.g., `../orders/type`) — import via the feature barrel (see `index.ts` below).

### dto/

- DTOs are `class-validator` + `class-transformer` classes — one class per request shape, no business logic.
- Every POST/PUT/PATCH handler that reads a body types it with a DTO — never `@Body() body: any` or an inline object type.
- GET/DELETE handlers may use `@Param` directly; if query params need validation or defaults, use a query DTO with the same rules. A bodyless POST (logout, refresh, sync) needs no DTO.
- Required fields use definite assignment (`name!: string`) + validators.
- Optional fields without a default use `?` + `@IsOptional()`; optional fields with a default use a non-optional initializer (`limit: number = 10`) + `@IsOptional()`.
- Optional fields with a meaningful default declare a property initializer (`limit: number = 10`) — the global `ValidationPipe({ transform: true })` applies it. Never assign the fallback in a service or controller.
- Defaults apply only when the field is absent. Explicit invalid values (`0`, `''`) must fail validation, not become defaults — never write `if (!dto.limit) dto.limit = 10`.
- `@IsOptional()` skips validation for both `undefined` and `null`. If `null` is invalid, use `@ValidateIf((_, value) => value !== undefined)` and keep the validator.
- PATCH DTOs carry no defaults — omitted means "leave unchanged". PUT is full replacement, so defaults are allowed and mean "reset to default".
- Never let a PATCH DTO inherit defaults via `PartialType(CreateDto)`; property initializers are inherited. Omit the defaulted fields or declare the update DTO explicitly.
- Use `@Type(() => Number)` for numeric fields, `@Transform` for trimming; nested objects need `@ValidateNested({ each: true })` + `@Type(() => ChildDto)`.
- No response DTOs — return feature types. Swagger `@ApiPropertyOptional({ default: 10 })` documents the default but does not apply it; keep it in sync with the initializer.
- Keep shared types/constants out of `dto/` — they belong in `type.ts`; DTO classes are the types, so services import the class directly.

```typescript
// module/users/dto/create-user.dto.ts
import {
  IsEmail,
  IsEnum,
  IsNotEmpty,
  IsOptional,
  IsString,
  MaxLength,
} from 'class-validator';
import { UserRole } from '../type';

export class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(255)
  name!: string;

  @IsEmail()
  email!: string;

  @IsOptional()
  @IsEnum(UserRole)
  role: UserRole = UserRole.USER;
}
```

```typescript
// module/users/dto/find-users.dto.ts
import { Type } from 'class-transformer';
import { IsInt, IsOptional, IsString, Max, Min } from 'class-validator';

export class FindUsersDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit: number = 10;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page: number = 1;

  @IsOptional()
  @IsString()
  search: string = '';
}
```

```typescript
// module/users/dto/update-user.dto.ts
import { IsEnum, IsOptional, IsString, MaxLength } from 'class-validator';
import { UserRole } from '../type';

// PATCH: no initializers — omitted means "leave unchanged".
export class UpdateUserDto {
  @IsOptional()
  @IsString()
  @MaxLength(255)
  name?: string;

  @IsOptional()
  @IsEnum(UserRole)
  role?: UserRole;
}
```

### guards/

- Put feature-specific guards here — guards used by one feature only.
- Promote to `src/common/guards/` the moment a second feature needs it.
- Same guard rules as global (`../SKILL.md`): access decisions only, applied via `@UseGuards()`.

### type.ts + index.ts (private + barrel)

- `module/{features}/type.ts` holds feature-private types — enums, interfaces, return types for this feature only.
- Every feature must re-export its private types from its own `index.ts` barrel.
- External features import via the barrel — never via a deep `type.ts` path.
- Internal files import from `./type` — avoid self-importing through `./index` to prevent cycles.

```typescript
// module/users/type.ts
export enum UserRole { ADMIN = 'admin', USER = 'user' }
export interface User { id: string; name: string; }
```

```typescript
// module/users/index.ts
export * from './type';
export * from './users.service';
export * from './users.module';
```

### {features}.service.ts

- Services hold business logic only — no HTTP, no req/res, no raw adapter imports.
- Inject dependencies via constructor — never instantiate manually.
- Services receive DTOs already parsed by the global pipe — never re-validate or apply defaults inside a service.
- Never mutate a DTO (`dto.limit = 10`) — fix the DTO initializer instead.
- Id-only operations may take a primitive id; no DTO wrapper required.
- Run independent async work in parallel — never `await` sequentially when parallel is possible.
- Use transactions for multi-step writes — no partial writes, keep scope small, no external calls inside.

```typescript
// module/users/users.service.ts
import { Injectable } from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { FindUsersDto } from './dto/find-users.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import type { User } from './type';

@Injectable()
export class UsersService {
  async create(dto: CreateUserDto): Promise<User> {
    /* dto.role is already UserRole.USER when omitted */
    void dto;
    throw new Error('not implemented');
  }

  async update(id: string, dto: UpdateUserDto): Promise<User> {
    /* PATCH: omitted fields are undefined — do not fill defaults here */
    void id;
    void dto;
    throw new Error('not implemented');
  }

  async find(dto: FindUsersDto): Promise<User[]> {
    /* dto.limit/page/search are already normalized */
    void dto;
    throw new Error('not implemented');
  }

  async getById(id: string): Promise<User> {
    /* id-only operation: primitive is fine */
    void id;
    throw new Error('not implemented');
  }
}
```

### {features}.controller.ts

- Controllers handle HTTP only — routing, status codes, delegation to the service.
- No business logic, no DB access, no adapter imports in controllers.
- Every POST/PUT/PATCH handler that reads `@Body()` types it with a DTO class.
- A POST with no body (logout, refresh, sync) needs no DTO — use `@Req()`/`@Res()` directly.
- GET/DELETE may bind `@Param` directly with a pipe such as `ParseUUIDPipe`; query params that need validation/defaults use a DTO.
- No response DTO — return the service result.
- Controllers never validate or apply defaults — the global `ValidationPipe` does it before the handler runs.

```typescript
// module/users/users.controller.ts
import {
  Body,
  Controller,
  Get,
  Param,
  ParseUUIDPipe,
  Patch,
  Post,
} from '@nestjs/common';
import { CreateUserDto } from './dto/create-user.dto';
import { FindUsersDto } from './dto/find-users.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.users.create(dto);
  }

  @Post('find')
  find(@Body() dto: FindUsersDto) {
    return this.users.find(dto);
  }

  @Patch(':id')
  update(@Param('id', ParseUUIDPipe) id: string, @Body() dto: UpdateUserDto) {
    return this.users.update(id, dto);
  }

  @Get(':id')
  getById(@Param('id', ParseUUIDPipe) id: string) {
    return this.users.getById(id);
  }
}
```

### {features}.module.ts

- Modules wire only — `imports`, `providers`, `controllers`, `exports`, no logic.
- Register feature providers here; export what other features need via the barrel.
- Import direction is one-way — the sample below depends on users, never the reverse.

```typescript
// module/users/users.module.ts
import { Module } from '@nestjs/common';
import { UsersController } from './users.controller';
import { UsersService } from './users.service';

@Module({
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

```typescript
// module/orders/orders.module.ts — depends on users, never the reverse
import { Module } from '@nestjs/common';
import { UsersModule } from '../users';
import { OrdersController } from './orders.controller';
import { OrdersService } from './orders.service';

@Module({
  imports: [UsersModule],
  controllers: [OrdersController],
  providers: [OrdersService],
})
export class OrdersModule {}
```

### Cross-module imports (no circular DI)

- Keep the import graph one-way — if A imports B, B never imports A.
- Code needed by both sides moves to a third module (or `src/common/`) that both import.
- Import the dependency's barrel (`../users`), never reach into its internals.
- `forwardRef` only as last resort — wrap both module imports and both injections, and comment why the cycle cannot be broken.

```typescript
// module/orders/orders.service.ts — consumes the exported provider, no cycle
import { Injectable } from '@nestjs/common';
import { UsersService } from '../users';

@Injectable()
export class OrdersService {
  constructor(private readonly users: UsersService) {}

  async create(userId: string) {
    const user = await this.users.getById(userId);
    /* ... */
  }
}

// last resort only — avoid if possible:
// @Module({ imports: [forwardRef(() => BModule)] }) on BOTH modules, and
// constructor(@Inject(forwardRef(() => BService)) ...) on BOTH sides, with a comment why.
```
