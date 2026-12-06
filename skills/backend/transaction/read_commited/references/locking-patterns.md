# Locking patterns under READ COMMITTED

Practical locking recipes for Postgres. Pair with `anomalies.md`.

## Lock modes (weakest → strongest)

| Mode | Blocks | Use when |
|---|---|---|
| `FOR KEY SHARE` | key changes only | rarely manual; ORM default for FK checks |
| `FOR SHARE` | updates/deletes of the row | read-only pinning where you need stability |
| `FOR NO KEY UPDATE` | updates/deletes (not key changes by shares) | updating non-key columns (Prisma/ORM default update lock) |
| `FOR UPDATE` | all of the above + other FOR UPDATE | exclusive access before a state transition |

Rule: pick the weakest mode that prevents your specific race. Stronger locks = more contention.

## Pattern: lock then transition

```sql
BEGIN;
SELECT status, version FROM orders WHERE id = $1 FOR UPDATE;
-- app decides based on status
UPDATE orders SET status = 'PAID', version = version + 1 WHERE id = $1 AND status = 'PENDING';
-- check rowcount == 1
COMMIT;
```

Prisma version (raw lock + ORM write, same `tx`):

```typescript
await prisma.$transaction(async (tx) => {
  const [row] = await tx.$queryRaw<{ status: string }[]>`
    SELECT status FROM orders WHERE id = ${id} FOR UPDATE
  `;
  if (row.status !== 'PENDING') throw new ConflictException('not pending');
  await tx.order.update({ where: { id }, data: { status: 'PAID' } });
});
```

Rules:
- Lock, decide, write, commit — no awaits of external services in between.
- Re-check the precondition in the UPDATE's WHERE (defense in depth).
- One lock acquisition per resource per transaction path.

## Pattern: SKIP LOCKED (queue claiming)

```sql
SELECT id, payload FROM jobs
WHERE status = 'QUEUED'
ORDER BY created_at
FOR UPDATE SKIP LOCKED
LIMIT 1;
```

- Workers claim disjoint rows without blocking each other.
- A claimed row is locked until commit; on crash, lock releases and the row is re-claimable.
- Combine with a `claimed_at`/lease column if work spans longer than a transaction (don't hold a transaction open for long work).

## Pattern: NOWAIT (fail fast)

```sql
SELECT ... FROM accounts WHERE id = $1 FOR UPDATE NOWAIT;
```

- Throws `lock_not_available` (55P03) immediately instead of waiting.
- Map to 409 Conflict or retry; good for interactive endpoints where waiting is worse than failing.

## Pattern: conditional update (no lock, OCC-lite)

```sql
UPDATE inventory
SET stock = stock - $qty
WHERE id = $id AND stock >= $qty;
-- affected rows must be 1
```

- Single statement, atomic, no explicit lock, no read first.
- Best default for counters/quantities. Check affected count.

## Pattern: optimistic concurrency control (OCC)

Schema: `version Int @default(0)`.

```typescript
const res = await tx.order.updateMany({
  where: { id, version: expectedVersion },
  data: { status: 'PAID', version: { increment: 1 } },
});
if (res.count !== 1) throw new ConflictException('concurrent modification');
```

- Read `version` earlier (possibly outside the transaction) and pass it in.
- Retry whole transaction on conflict, or surface 409.
- Works well for low-contention; degrades under high contention (many retries).

## Pattern: advisory locks

Transaction-scoped (preferred — auto-released on commit/rollback):

```sql
SELECT pg_advisory_xact_lock(hashtext('order:create:' || $1));
```

Session-scoped (avoid; leaks if connection not released):

```sql
SELECT pg_advisory_lock(hashtext('...'));
-- must call pg_advisory_unlock(...) or disconnect
```

- Use for non-row resources: "only one creator per ticket", cross-table invariants.
- Key must be stable and namespaced to avoid collisions (use `hashtext`/`hashtextextended` on a prefixed string, or the two-int form).
- Combine with idempotency keys for safe retries.

## Pattern: predicate / aggregate lock (fixing write skew)

When the invariant spans rows, lock a shared aggregate row:

```sql
SELECT on_call_count FROM department WHERE id = $dept FOR UPDATE;
-- then update the doctor row; both transactions serialize on the department row
```

Or an advisory lock on the department. Either converts the skew into a normal lock wait/deadlock that you can retry.

## Deadlock avoidance

Deadlocks (40P01) arise from inconsistent lock acquisition order.

Rules:
- Define a global order and document it (e.g., "lock parent before child", "lower id first", "tables in alphabetical order").
- Acquire all locks up front in that order; don't interleave reads/writes/locks.
- Keep lock scope minimal (lock only rows you'll write).
- Never hold a lock across an external call or user wait.
- Retry on 40P01 with bounded backoff (see SKILL.md) as a safety net, not the primary fix.

## Lock timeout & tuning

- Set `lock_timeout` per session/transaction to fail fast instead of hanging: `SET LOCAL lock_timeout = '2s';`
- Set `statement_timeout` to kill runaway queries.
- Monitor `pg_locks` / `pg_stat_activity` for `idle in transaction`.
- Long-held locks are usually a symptom of external calls or missing commits inside transactions.

## Combining patterns (decision guide)

| Situation | Pattern |
|---|---|
| New value is function of old columns | Atomic single statement |
| State transition with business rules | `FOR UPDATE` + conditional UPDATE |
| Queue/worker claiming | `FOR UPDATE SKIP LOCKED` |
| Low contention, read-heavy | OCC with version column |
| Non-row resource / cross-table invariant | Advisory lock or aggregate-row lock |
| Multi-row invariant that locks can't express | SERIALIZABLE + retry on 40001 |
| Create-if-not-exists race | `upsert` / `INSERT ... ON CONFLICT` + P2002 handling |
