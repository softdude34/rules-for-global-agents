# Retry & patterns under snapshot isolation

## Retry wrapper (mandatory for write transactions)

```typescript
import { Prisma } from '@prisma/client';

function isSerializationFailure(e: unknown): boolean {
  const code = (e as any)?.code ?? (e as any)?.meta?.code ?? (e as any)?.errorCode;
  return code === '40001' || code === 'P2034';
}

async function withSiRetry<T>(fn: () => Promise<T>, attempts = 5): Promise<T> {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (e) {
      if (isSerializationFailure(e) && i < attempts - 1) {
        await sleep(Math.min(100 * 2 ** i, 1000) + Math.random() * 50);
        continue;
      }
      throw e;
    }
  }
  throw new Error('unreachable');
}

// usage
const result = await withSiRetry(() =>
  prisma.$transaction(async (tx) => {
    // reads + writes; snapshot is stable
  }, { isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead, timeout: 5000 }),
);
```

Rules:
- Retry the **whole** transaction (re-run from BEGIN), since the snapshot and all reads must be re-established.
- Bound attempts (3–5) with exponential backoff + jitter.
- Only retry serialization failures; surface everything else immediately.
- Make writes idempotent (unique constraints, upserts) so retries are safe.
- Centralize the wrapper — don't duplicate at call sites.

## Pattern: consistent report (read-only SI)

```typescript
await prisma.$transaction(async (tx) => {
  const orders = await tx.order.findMany({ where: { status: 'PAID' } });
  const total = orders.reduce((s, o) => s + o.amount, 0);
  // ... aggregate; all reads share one snapshot
  return { count: orders.length, total };
}, { isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead });
```

- All reads share one snapshot → aggregates are internally consistent.
- No writes → no 40001; but still keep it short (snapshot retention).

## Pattern: read-only transaction (raw, for strictness)

```sql
BEGIN TRANSACTION READ ONLY ISOLATION LEVEL REPEATABLE READ;
SELECT ...;
COMMIT;
```

- Use when you want the DB to reject accidental writes.
- Prisma has no `readOnly` option; use a raw client or a dedicated read path.

## Pattern: decision-then-write under SI

```typescript
await withSiRetry(() =>
  prisma.$transaction(async (tx) => {
    const order = await tx.order.findUnique({ where: { id } });
    if (order.status !== 'PENDING') throw new ConflictException('not pending');
    // decide based on snapshot-stable data
    await tx.order.update({ where: { id }, data: { status: 'PAID' } });
  }, { isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead }),
);
```

- The snapshot is stable, so the decision is consistent.
- If another transaction updated the same row concurrently, the update fails with 40001 → retry re-reads under a fresh snapshot.

## Pattern: advisory lock for write skew

```typescript
await withSiRetry(() =>
  prisma.$transaction(async (tx) => {
    await tx.$executeRaw`SELECT pg_advisory_xact_lock(hashtext('oncall:dept:${deptId}'))`;
    const onCall = await tx.doctor.findMany({ where: { deptId, onCall: true } });
    // decide & update; serialized by the advisory lock
  }, { isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead }),
);
```

- Converts write skew into lock contention (retry on deadlock if needed).
- Transaction-scoped lock auto-releases on commit/rollback.

## Long-snapshot management

- Set session/transaction timeouts:
  ```sql
  SET LOCAL idle_in_transaction_session_timeout = '30s';
  SET LOCAL statement_timeout = '10s';
  ```
- Paginate large exports; avoid one giant snapshot transaction.
- Monitor `pg_stat_activity` for `idle in transaction` and long snapshot age.
- Never hold a snapshot across user input or external calls.

## Locking caveats under SI

- `SELECT ... FOR UPDATE` may raise 40001 if the row changed concurrently (see SKILL.md).
- Prefer first-committer-wins + retry for simple conflicts.
- Use advisory locks for non-row resources; they don't have the FOR UPDATE re-evaluation caveat.

## Decision guide: RC vs SI vs SERIALIZABLE

| Situation | Level |
|---|---|
| Default OLTP, single-row writes with app-level locking/OCC | RC |
| Stable multi-statement read view (reports, aggregations, decisions) | SI |
| Cross-row/cross-table invariants that must hold (write skew prevention) | SERIALIZABLE |
| High contention on same rows with frequent 40001 | RC + locks (fewer aborts) |

Rules:
- Default to RC; escalate to SI only for snapshot stability.
- Escalate to SERIALIZABLE only when an invariant can't be expressed as a lock.
- SI and SERIALIZABLE both need retry-on-40001; budget for it.

## Testing concurrency

- Two transactions writing the same row under SI → second fails 40001; assert retry succeeds and final state is correct.
- Write-skew scenario under SI → assert it succeeds (documenting SI's limitation); then under SERIALIZABLE → assert it fails with 40001.
- Read-only report sees consistent snapshot despite concurrent writes.
- Use Testcontainers with real Postgres.

## Troubleshooting

- **Frequent 40001**: high contention on same rows. Consider RC + row locks, or reduce transaction scope / retry with jitter.
- **Bloat / slow vacuum**: long snapshots. Shorten transactions; set `idle_in_transaction_session_timeout`.
- **Stale reads in reports**: expected point-in-time view; start a new transaction for fresh data.
- **Write skew in production**: escalate that path to SERIALIZABLE or add an advisory/aggregate-row lock.
- **`FOR UPDATE` raising 40001 unexpectedly**: drop the lock and rely on first-committer-wins, or move to RC.
