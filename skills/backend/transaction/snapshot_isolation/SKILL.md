---
name: snapshot-isolation
description: Snapshot isolation (Postgres REPEATABLE READ) rules — snapshot reads, first-committer-wins, write skew, mandatory retry on 40001, read-only transactions, long-snapshot hazards. Use when building or reviewing transactional code that needs a stable multi-statement view.
---

# Snapshot Isolation Skill

## Purpose

Write and review transactional code that runs under **Snapshot Isolation** (Postgres `REPEATABLE READ`) correctly. SI gives a stable snapshot across the whole transaction and prevents lost updates via first-committer-wins — but it does **not** prevent write skew, and every write transaction must be prepared to retry on serialization failure (SQLSTATE 40001). This skill complements `read-committed`: read that first for RC fundamentals.

## Agent Protocol

### Trigger
User request includes: `snapshot isolation`, `repeatable read`, `stable snapshot`, `first-committer-wins`, `write skew`, `serialization failure`, `40001`, `read only transaction`, `consistent read`, `long-running transaction`, `vacuum bloat`.

### Input Context
- Database: PostgreSQL, where `REPEATABLE READ` implements snapshot isolation (not the SQL-standard repeatable read).
- ORM: Prisma (classic client) or raw SQL; NestJS services pass `tx` down.
- Builds on `read-committed` skill — RC anomalies and locking basics are assumed.

### Output Artifact
Rules + retry patterns + decision guidance for SI; complement to `read-committed`.

### Response Format
Produce artifacts directly. No preamble. Prefer editing existing files. Keep examples in TypeScript/Prisma/SQL.

### Completion Criteria
- Every write transaction under SI has a retry loop on 40001 with bounded attempts.
- Write skew is addressed (SERIALIZABLE escalation or explicit locks) — not ignored.
- Long-running snapshots are bounded (timeouts, no idle-in-transaction).
- Read-only reporting transactions are marked `READ ONLY`.
- Escalation choice (RC vs SI vs SERIALIZABLE) is justified.

### Max Response Length
4096 tokens

# Rules

## Baseline: what snapshot isolation is

- In PostgreSQL, `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` enables **snapshot isolation**, not the SQL-standard repeatable read. Name it SI in code/comments to avoid confusion.
- The transaction sees a **single snapshot** of committed data as of its first query (the snapshot is taken on the first statement, not on `BEGIN`). All subsequent reads in the transaction see that same snapshot — no non-repeatable reads, no phantoms within the transaction.
- Writers do not block readers and readers do not block writers (MVCC).
- Writes are checked at commit: **first-committer-wins**. If two concurrent transactions write the same row, the second to commit fails with `could not serialize access due to concurrent update` (SQLSTATE 40001).

Implication: SI gives you a stable read view for free, but **writes can still fail at commit** — you must handle 40001.

## What SI guarantees

- **No dirty reads**, **no non-repeatable reads**, **no phantoms** within the transaction's snapshot.
- **No lost updates**: concurrent writes to the same row are detected; the loser fails rather than silently overwriting.
- A consistent multi-statement read view — ideal for reports, aggregations, and multi-step decisions that must agree.

## What SI does NOT protect against

See `references/anomalies.md`. Short list:

- **Write skew** (the SI anomaly): two transactions read overlapping data, each writes a disjoint row, both commit; a cross-row invariant is violated. SI does **not** detect this (first-committer-wins only checks rows actually written).
- **Serialization anomalies** involving predicates (phantom-like write skew across a condition).
- **Stale reads across transactions**: SI protects within one transaction; another transaction's fresh commit is invisible until you start a new transaction.

Rule: if your invariant spans multiple rows/tables and writes target different rows, SI alone is insufficient — escalate to SERIALIZABLE or add explicit locks.

## First-committer-wins & mandatory retry

Under SI, any write transaction can fail at commit. This is normal, not an error to surface:

```typescript
async function runSiTransaction<T>(fn: (tx: Tx) => Promise<T>, attempts = 5): Promise<T> {
  for (let i = 0; i < attempts; i++) {
    try {
      return await prisma.$transaction(fn, {
        isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead,
      });
    } catch (e) {
      const code = (e as any)?.code ?? (e as any)?.meta?.code ?? (e as any)?.errorCode;
      if ((code === '40001' || code === 'P2034') && i < attempts - 1) {
        await sleep(Math.min(100 * 2 ** i, 1000) + Math.random() * 50);
        continue;
      }
      throw e;
    }
  }
  throw new Error('unreachable');
}
```

Rules:

- Retry the **entire** transaction from `BEGIN`, not just the failed statement.
- Bound attempts (3–5) with exponential backoff + jitter.
- Only retry serialization failures (40001 / Prisma P2034). Never retry validation errors, not-found, unique violations (P2002), or constraint errors.
- Log retries as a metric; high retry rates signal contention → consider RC + locks or SERIALIZABLE depending on the invariant.
- Idempotency: SI retries re-run side effects. Ensure writes are idempotent or guarded (unique constraints, upserts).

## Read-only transactions

For consistent reports/aggregations, mark the transaction read-only so Postgres can optimize and so accidental writes fail fast:

```sql
BEGIN TRANSACTION READ ONLY ISOLATION LEVEL REPEATABLE READ;
SELECT ...;
COMMIT;
```

```typescript
await prisma.$transaction(async (tx) => { /* only reads */ }, {
  isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead,
  // Prisma has no readOnly option; use raw BEGIN/COMMIT or a dedicated read client
});
```

Rules:

- Use `READ ONLY` for reporting queries — prevents accidental writes and lets Postgres skip write overhead.
- Read-only SI transactions never fail with 40001 (no writes to conflict).
- Keep them short anyway (see long-snapshot hazards).

## Long-snapshot hazards

A long-lived SI transaction holds its snapshot and blocks vacuum from reclaiming dead tuples → table bloat, index bloat, and degraded performance.

Rules:

- Set `idle_in_transaction_session_timeout` (e.g., 30–60s) to kill abandoned transactions.
- Set `statement_timeout` to kill runaway queries.
- Never hold an SI transaction open across user input, external HTTP calls, or long computations — read the data, close the transaction, compute, then write in a new (short) transaction if needed.
- For large exports, paginate or use cursor-based streaming rather than one giant snapshot transaction.
- Monitor `pg_stat_activity` for `idle in transaction` and long-running snapshots; alert on age > threshold.

## Locking under SI

`SELECT ... FOR UPDATE` works under SI but with caveats:

- If the locked row was modified by a concurrent committed transaction after your snapshot, `FOR UPDATE` waits for that transaction; on its commit, Postgres may raise a serialization failure (40001) instead of locking.
- This makes locking under SI less predictable than under RC. Prefer first-committer-wins (retry) for simple conflicts; use locks only when you need to serialize a specific resource and accept the retry risk.
- Advisory locks (`pg_advisory_xact_lock`) still work and are often simpler under SI for non-row resources.

Rule: under SI, default to retry-on-conflict; reach for locks only for specific resources, and always handle 40001.

## Prisma specifics

- Classic client:
  ```typescript
  await prisma.$transaction(async (tx) => { /* ... */ }, {
    isolationLevel: Prisma.TransactionIsolationLevel.RepeatableRead,
    timeout: 5000,
    maxWait: 2000,
  });
  ```
- Prisma's `update`/`delete` of a missing row throws P2025; combine with affected-count checks for OCC-style guards (though SI already prevents lost updates on the same row).
- Handle `P2034` (serialization failure in interactive tx) with the retry wrapper above.
- Prisma has no `readOnly` option — use raw `BEGIN TRANSACTION READ ONLY` if you need it, or a separate read path.

## When to use SI vs RC vs SERIALIZABLE

| Need | Level | Notes |
|---|---|---|
| Default OLTP, single-row updates, locking/OCC in app | RC | Highest throughput; you manage races explicitly |
| Stable multi-statement read view, reports, aggregations | SI (RR) | Free consistent snapshot; writes may 40001 → retry |
| Cross-row/cross-table invariants (write skew must be prevented) | SERIALIZABLE | SSI detects; higher abort rate; must retry |
| Single statement that must see latest committed | RC | SI snapshot may be stale within a long txn |

Rules:

- Default to RC (see `read-committed`). Escalate to SI only when a stable snapshot across statements is required.
- Escalate to SERIALIZABLE when write skew would violate an invariant and you cannot express it as a lock.
- Don't use SI "just in case" — it increases abort rates and snapshot retention costs.
- SI and SERIALIZABLE both require retry-on-40001 infrastructure; RC usually doesn't (only deadlocks 40P01).

## Testing concurrency

- Run two transactions in parallel that write the same row; assert the second fails with 40001 and the retry succeeds.
- Reproduce write skew under SI (two rows, two txns) and assert it succeeds — documenting that SI does NOT prevent it; then show SERIALIZABLE prevents it.
- Test read-only transaction sees a consistent snapshot despite concurrent writes.
- Use real Postgres (Testcontainers); isolation behavior is engine-specific.

## Troubleshooting

- **"could not serialize access due to concurrent update" (40001)**: expected under SI on conflicting writes. Add retry loop; reduce contention; or switch to RC + locks if retries are frequent.
- **Bloat / slow vacuum**: long SI snapshots. Shorten transactions; set `idle_in_transaction_session_timeout`.
- **Stale report data**: SI snapshot is fixed at first query; start a new transaction for fresh data.
- **Write skew in production**: SI didn't catch it. Escalate the specific path to SERIALIZABLE or add an advisory/aggregate-row lock.
- **Unexpected serialization failures on `FOR UPDATE`**: under SI, a concurrently modified row can force 40001. Simplify: drop the lock and rely on first-committer-wins, or move to RC.

## Conventions

- Isolation level is set per transaction, never globally, and always with an explicit retry policy when writes are involved.
- Retry loops are centralized (one helper) — not copy-pasted per call site.
- Document the chosen isolation level and why in a comment at the transaction call site.
- DTO/`tx` conventions same as `read-committed`/`prisma` skills.

## References

- SI anomaly catalogue (write skew, serialization anomaly, what SI prevents vs RC): `references/anomalies.md`.
- Retry wrappers, read-only transactions, long-snapshot handling, decision guide: `references/retry-and-patterns.md`.
- RC fundamentals and locking: `read-committed` skill (`skills/backend/transaction/read_commited/`).
