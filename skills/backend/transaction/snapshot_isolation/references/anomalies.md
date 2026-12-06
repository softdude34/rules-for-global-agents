# Anomalies under snapshot isolation

SI (Postgres `REPEATABLE READ`) removes several RC anomalies via a stable snapshot and first-committer-wins, but keeps one important one. This file focuses on what SI **allows**; for RC anomalies, see the `read-committed` skill.

## What SI prevents (vs RC)

- **Non-repeatable read**: prevented — the snapshot is fixed for the whole transaction.
- **Phantom read**: prevented within the transaction's snapshot (same snapshot for every statement).
- **Lost update**: prevented via first-committer-wins — the second writer fails with 40001 instead of silently overwriting.
- **Read skew**: prevented — all reads come from one consistent snapshot.

## Write skew (the SI anomaly) — STILL ALLOWED

**Definition**: two transactions read overlapping data, each writes a **disjoint** row (or a row the other didn't write), both commit successfully, and a cross-row invariant is violated. First-committer-wins doesn't trigger because they wrote different rows.

**Scenario (on-call doctors)**: constraint "at least one doctor on call". Alice and Bob both on call. Under SI, Alice's transaction reads (Alice on, Bob on) and sets Alice off; Bob's reads (Alice on, Bob on) and sets Bob off. Neither write conflicts (different rows), so both commit. Result: zero on call. **SI does not prevent this.**

**Why SI allows it**: first-committer-wins only detects writes to the *same* row. Disjoint writes never conflict.

**Fix** (pick one):
- Escalate to **SERIALIZABLE** (SSI detects the rw-dependency cycle) + retry on 40001.
- Add an **advisory lock** or an **aggregate-row lock** that both transactions acquire before deciding (e.g., `pg_advisory_xact_lock(hashtext('oncall:dept:42'))`, or `SELECT ... FROM department_oncall FOR UPDATE`).
- Restructure so the invariant is enforced by a single-row counter both transactions update (then first-committer-wins applies).

Row-level locks alone cannot fix write skew when writes target different rows.

## Serialization anomaly (predicate write skew)

**Definition**: a transaction's write depends on a predicate (e.g., "no existing row with X"), but a concurrent transaction inserts a matching row. Under SI the insert may be invisible to the first transaction's snapshot, so its write proceeds, violating the predicate.

**Scenario**: uniqueness-ish invariant enforced in app code: "only one active session per user". Two transactions both see zero active sessions for user U, both insert a session row. Both commit (different rows) → two active sessions.

**Why SI allows it**: the snapshot predates the concurrent insert.

**Fix**:
- Enforce via a **unique partial index** / DB constraint (best — DB rejects the second insert with P2002).
- Or SERIALIZABLE + retry.
- Or advisory lock on the user.

## Read-only snapshot staleness

**Definition**: a long-running SI transaction keeps its original snapshot; committed changes by others remain invisible. Not an anomaly per se, but a hazard.

**Scenario**: a report transaction runs for 10 minutes; new orders committed during that time aren't in the report. Usually acceptable for reports, dangerous if the code assumes "current" data.

**Fix**: start a new transaction for fresh data; document that reports are point-in-time.

## Lost update — prevented, but note

SI prevents lost updates on the **same row** via first-committer-wins. However:
- If writes target **different rows** that together represent one logical value (e.g., two counters), lost update can still happen at the logical level → write skew territory.
- Retry must be implemented or the user sees a 40001 error.

## Summary table

| Anomaly | SI allows? | Fix |
|---|---|---|
| Dirty read | No | — |
| Non-repeatable read | No | — |
| Phantom (within txn) | No | — |
| Lost update (same row) | No (fails 40001) | retry |
| Write skew (different rows) | Yes | SERIALIZABLE or locks |
| Predicate write skew | Yes | DB constraint or SERIALIZABLE |
| Long-snapshot staleness | Yes (by design) | new transaction |
