---
name: read-committed
description: READ COMMITTED isolation rules — what it guarantees, anomalies it allows (lost update, write skew, non-repeatable/phantom reads), and how to write correct read-modify-write code under it (atomic updates, locking, optimistic concurrency, deadlock retry). Use when building or reviewing transactional code on Postgres/Prisma.
---

# Read Committed Skill

## Purpose

Write and review transactional code that runs under **READ COMMITTED** (Postgres default) without subtle race-condition bugs. The skill's core job: make sure you never assume stronger guarantees than RC provides, and that every read-modify-write path is either atomic, locked, or optimistically guarded.

## Agent Protocol

### Trigger
User request includes: `transaction`, `isolation level`, `read committed`, `lost update`, `write skew`, `non-repeatable read`, `phantom read`, `FOR UPDATE`, `optimistic locking`, `version column`, `deadlock retry`, `advisory lock`, `race condition`.

### Input Context
- Database: PostgreSQL (READ COMMITTED is the default and the assumed baseline).
- ORM: Prisma (classic client) or raw SQL; NestJS services pass `tx` down.
- Concurrency: multiple processes/requests; per-row and per-resource contention expected.

### Output Artifact
Rules + mitigation patterns + code snippets for safe read-modify-write under RC; escalation guidance to stronger isolation levels.

### Response Format
Produce artifacts directly. No preamble. Prefer editing existing files. Keep examples in TypeScript/Prisma/SQL.

### Completion Criteria
- No read-modify-write happens in application code without atomic statement, lock, or OCC guard.
- Lock ordering is consistent across code paths to avoid deadlocks.
- Deadlocks and write conflicts are retried with bounded backoff.
- Transactions are short: no external calls, no user input waits.
- Escalation to REPEATABLE READ / SERIALIZABLE is justified and retried on 40001.

### Max Response Length
4096 tokens

# Rules

## Baseline: what READ COMMITTED guarantees

- PostgreSQL's default isolation level. Assume every query runs under it unless a transaction explicitly sets another.
- A statement sees a snapshot of **committed** data as of the moment that statement begins. No dirty reads.
- Each statement in a transaction gets its **own** snapshot. Two `SELECT`s in the same transaction can return different values if another transaction committed in between.
- RC does **not** detect conflicts on reads. It provides no repeatable-read, no phantom-free, no serializability. Two transactions can read the same row and both update it; the second overwrites the first (last-write-wins) unless you add locking or OCC.

Implication you must internalize: **a transaction is not a consistent snapshot across its statements.** If you need one, escalate isolation level or restructure.

## What RC does NOT protect against

See `references/anomalies.md` for scenarios and fixes. Short list:

- **Non-repeatable read**: re-reading a row returns a different committed value.
- **Phantom read**: re-running a query returns a different set of rows.
- **Lost update**: two transactions read the same row, both compute a new value, both write; the first write is silently lost.
- **Write skew**: two transactions read overlapping data, each writes a disjoint row, and a cross-row invariant is violated.
- **Read-modify-write races**: any "read then decide then write" without a guard.

## Core principle: never read-modify-write in app code

Under RC, this is the #1 bug:

```typescript
// BUG: lost update under concurrency
const user = await tx.user.findUnique({ where: { id } });
await tx.user.update({ where: { id }, data: { balance: user.balance - amount } });
```

Pick one of:

1. **Atomic single statement** — push the computation into SQL.
2. **Pessimistic lock** — `SELECT ... FOR UPDATE` then modify.
3. **Optimistic concurrency control** — version column + conditional update + affected-rows check.

If none fits, escalate isolation level (see below).

## Mitigation patterns

### 1. Atomic single-statement updates

Prefer one statement that reads and writes atomically. Postgres locks the row during the update.

```typescript
// Prisma
await tx.account.update({
  where: { id },
  data: { balance: { decrement: amount } },
});

// or conditional atomic
await tx.inventory.updateMany({
  where: { id, stock: { gte: qty } },
  data: { stock: { decrement: qty } },
});
// check affected count === 1
```

Rule: if the new value is a pure function of old columns (+ constants), do it in SQL. Never fetch, compute in JS, write back.

### 2. Pessimistic locking

When logic must read then decide (e.g., state machine transitions), lock the row first.

```sql
SELECT id, status, version FROM orders WHERE id = $1 FOR UPDATE;
```

```typescript
// Prisma: raw lock then ORM write inside same tx
const [order] = await tx.$queryRaw<Order[]>`
  SELECT id, status FROM orders WHERE id = ${id} FOR UPDATE
`;
// ... decide ...
await tx.order.update({ where: { id }, data: { status: 'PAID' } });
```

Lock modes (choose the weakest that suffices):

- `FOR UPDATE` — exclusive; blocks other `FOR UPDATE`/`FOR NO KEY UPDATE`/updates/deletes.
- `FOR NO KEY UPDATE` — exclusive but allows `FOR SHARE`/`FOR KEY SHARE`; use for updates that don't change key columns (default for Prisma/ORM updates).
- `FOR SHARE` — shared; blocks updates but allows other shares.
- `FOR KEY SHARE` — weakest; blocks key changes only.

Rules:

- Acquire locks in a **consistent global order** across all code paths to prevent deadlocks (e.g., always lock parent before child, lower id before higher id).
- Lock for the shortest time: decide, write, commit. No external calls while holding.
- Use `SKIP LOCKED` for queue/worker claiming: `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1`.
- Use `NOWAIT` when you'd rather fail fast than wait: handle lock-not-available error and retry/return conflict.

### 3. Optimistic concurrency control (OCC)

When contention is low and you want no locks held during reads:

```prisma
model Order {
  id      String @id
  status  String
  version Int    @default(0)
}
```

```typescript
const res = await tx.order.updateMany({
  where: { id, version: expectedVersion },
  data: { status: 'PAID', version: { increment: 1 } },
});
if (res.count !== 1) throw new ConflictException('Order was modified concurrently');
```

Rules:

- Always check affected row count; `update` (single) throws P2025 on miss — prefer `updateMany` + count check for OCC.
- Retry the whole transaction on conflict (bounded, with jitter) or surface 409 to the client.
- OCC guards a single row well; for multi-row invariants, combine with locking or escalate isolation.

### 4. Advisory locks

For resources that aren't rows (e.g., "create order for ticket X"):

```sql
SELECT pg_advisory_xact_lock(hashtext($1));  -- transaction-scoped, auto-released on commit
```

- Prefer `pg_advisory_xact_lock` (transaction-scoped) over session-scoped `pg_advisory_lock` to avoid leaks.
- Use a stable, namespaced key (e.g., `hashtext('order:create:' || ticketId)`).
- Combine with idempotency keys (see payment skill) for retry safety.

### 5. Idempotent upserts

For "create if not exists" under concurrency, use `INSERT ... ON CONFLICT` (or Prisma `upsert`) rather than find-then-create:

```typescript
await tx.order.upsert({
  where: { ticketId },
  create: { ticketId, status: 'PENDING', expiresAt },
  update: {}, // no-op if exists
});
```

Note: Prisma `upsert` is not atomic under all isolation levels for the read part; under RC + unique constraint it's safe for the create race (P2002 handling). Always handle P2002 → conflict.

### 6. Deadlock handling & retry

Deadlocks (SQLSTATE 40P01) are normal under contention. Retry the whole transaction:

```typescript
async function runWithRetry<T>(fn: () => Promise<T>, attempts = 3): Promise<T> {
  for (let i = 0; i < attempts; i++) {
    try { return await fn(); }
    catch (e) {
      const code = (e as any)?.code ?? (e as any)?.meta?.code;
      if ((code === '40P01' || code === 'P2034') && i < attempts - 1) {
        await sleep(10 * 2 ** i + Math.random() * 10);
        continue;
      }
      throw e;
    }
  }
  throw new Error('unreachable');
}
```

Rules:

- Retry the **entire** transaction (re-run from BEGIN), not just the failed statement.
- Bound attempts (3–5) with exponential backoff + jitter.
- Fix lock ordering to reduce deadlock frequency; don't rely on retry as the primary fix.
- Don't retry non-transient errors (validation, not-found, constraint violations other than serialization/deadlock).

### 7. Keep transactions short

- No external HTTP calls, no email, no file I/O inside `$transaction`.
- No waiting for user input.
- Compute outside, write inside: prepare data, then a short transaction for the writes.
- Long transactions hold locks and snapshots, causing contention and bloat (dead tuples, vacuum pressure).

### 8. Pass `tx` down; keep `$transaction` callback thin

Same as prisma/payment skills: service methods own validation and accept `tx` as a separate parameter; the `$transaction` callback only orchestrates. No re-validation in the caller.

## Prisma specifics

- Classic client interactive transaction:
  ```typescript
  await prisma.$transaction(async (tx) => { /* ... */ }, {
    isolationLevel: Prisma.TransactionIsolationLevel.ReadCommitted, // default; be explicit only when documenting intent
    timeout: 5000,
    maxWait: 2000,
  });
  ```
- Default isolation is RC on Postgres; setting it explicitly is fine for clarity but changes nothing.
- Prisma `update`/`delete` of a missing row throws P2025; for OCC use `updateMany` + count.
- Locking isn't exposed in the ORM API — use `tx.$queryRaw` for `FOR UPDATE`/advisory locks, then ORM writes in the same `tx`.
- Atomic counters: `data: { n: { increment: 1 } }` (avoids read-modify-write).
- Handle `P2034` (write conflict/deadlock in interactive tx) and raw `40P01` with retry.
- `P2002` (unique violation) → treat as conflict/idempotent success depending on intent.

## When to escalate isolation level

RC is the right default for OLTP with proper locking. Escalate deliberately:

- **REPEATABLE READ** — when a transaction must see a stable snapshot across multiple statements (reports, multi-step reads that must agree). Postgres implements RR via MVCC snapshot; writes still may fail with serialization errors on conflict.
- **SERIALIZABLE** — when invariants span multiple rows/tables that locking can't easily express (e.g., "no two doctors on call"). Postgres uses SSI; expect serialization failures (40001) and **must** retry the whole transaction.
- Never escalate to "fix" a missing lock — fix the lock. Escalation trades throughput for safety and requires retry infrastructure.

Rule of thumb: prefer RC + explicit locks/OCC. Escalate only when the invariant can't be expressed as a lock on a specific row.

## Testing concurrency

- Write tests that run two transactions in parallel against the same row and assert no lost update.
- Use a real Postgres (Testcontainers), not mocks — isolation behavior is DB-specific.
- Reproduce deadlocks by locking in opposite order in two transactions; assert retry succeeds.
- Test OCC conflict path returns 409 and leaves data unchanged.

## Troubleshooting

- **Lost update / wrong totals**: search for fetch-then-update patterns; convert to atomic increment or OCC.
- **Deadlocks (40P01)**: log lock order; standardize acquisition order; add retry. Check for cross-table lock cycles.
- **Lock wait timeout / contention**: shorten transactions; check for external calls holding locks; tune `lock_timeout`.
- **Stale reads mid-transaction**: expected under RC; if unacceptable, escalate to RR or re-read under lock.
- **Bloat/vacuum pressure**: long transactions; shorten them and avoid idle-in-transaction.

## Conventions

- Every POST/PUT/PATCH handler that reads a body types it with a DTO class; bodyless POST and GET/DELETE params may stay positional.
- DTO defaults live in the DTO property initializer (e.g. `limit: number = 10`); never apply or mutate them in a service.
- PATCH DTOs carry no defaults — omitted means unchanged; PUT may default because it replaces the resource.
- The Prisma transaction client (`tx`) is always passed as a separate parameter, never folded into a DTO.
- DTOs live in `dto/` and are validated with `class-validator`/`class-transformer`.
- Lock acquisition order is documented in code comments at each lock site.

## References

- Anomaly catalogue with scenarios and fixes: `references/anomalies.md`.
- Locking patterns (FOR UPDATE modes, SKIP LOCKED, advisory locks, OCC, deadlock avoidance): `references/locking-patterns.md`.
