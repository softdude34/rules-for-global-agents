# Anomalies under READ COMMITTED

Each entry: definition, concrete scenario, why RC allows it, and the fix. Cross-reference the locking patterns in `locking-patterns.md`.

## Non-repeatable read

**Definition**: within one transaction, reading the same row twice returns different committed values because another transaction committed an update in between.

**Scenario**: a billing job reads `order.total`, then (after some processing) re-reads it to confirm; a concurrent update changed it. The two reads disagree.

**Why RC allows it**: each statement gets its own snapshot.

**Fix**:
- If you need a stable value, read once and keep it in a local variable (don't re-query).
- If you need a stable view across many rows, escalate to REPEATABLE READ, or re-read under `FOR UPDATE` to pin the row.
- Don't "refresh" a row mid-transaction expecting the same value.

## Phantom read

**Definition**: re-running the same query returns a different set of rows (new rows appeared / disappeared) due to concurrent inserts/deletes/updates changing which rows match.

**Scenario**: a report transaction counts `orders WHERE status='PENDING'` twice; a concurrent insert adds a pending order in between → counts differ.

**Why RC allows it**: predicate snapshots are per-statement.

**Fix**:
- For consistent reports, use REPEATABLE READ (snapshot for whole transaction) or SERIALIZABLE.
- For "process all pending" workers, use `FOR UPDATE SKIP LOCKED` claiming so newly inserted rows are picked up by the next run; don't assume a fixed set.
- Avoid logic that assumes "the set of rows I saw first is the complete set."

## Lost update

**Definition**: two transactions read the same row, both compute a new value from it, both write; the first write is overwritten and lost. Classic RC hazard.

**Scenario**: two requests decrement `inventory.stock` from 10 by 1 and 2. Both read 10, write 9 and 8; final is 8 (should be 7). One decrement lost.

**Why RC allows it**: RC doesn't detect that the write depended on a stale read.

**Fix** (pick one):
- Atomic statement: `UPDATE inventory SET stock = stock - $qty WHERE id = $id AND stock >= $qty` (single statement, no read first). Check affected rows.
- Pessimistic lock: `SELECT ... FOR UPDATE` then update.
- OCC: `UPDATE ... WHERE id=$id AND version=$v` + check affected rows.

## Write skew

**Definition**: two transactions read overlapping data, each writes a **disjoint** row (so row locks don't conflict), and a cross-row invariant is violated. The hardest RC anomaly.

**Scenario**: on-call doctors. Constraint: at least one doctor on call. Alice and Bob are both on call. Alice reads (Alice on, Bob on) and goes off call (updates her row). Bob reads (Alice on, Bob on) and goes off call (updates his row). Both commits succeed. Result: zero on call. No row lock conflicted because they updated different rows.

**Why RC allows it**: no read locks; writes target different rows.

**Fix**:
- Escalate to SERIALIZABLE (SSI detects the rw-dependency cycle) + retry on 40001.
- Or use an explicit predicate lock / advisory lock on the shared resource (e.g., `pg_advisory_xact_lock(hashtext('oncall:department:42'))`) around the read-decide-write.
- Or restructure: maintain a counter/aggregate row that both transactions lock (`SELECT ... FROM department_oncall_counter FOR UPDATE`).
- Row-level locks alone cannot fix write skew when writes are on different rows.

## Read-modify-write race (general)

**Definition**: any "read → decide in app → write" sequence where a concurrent transaction can change the preconditions between read and write.

**Scenario**: approve a refund only if `status = 'PAID'`. Two requests read PAID, both set REFUNDED; second might double-refund or violate a one-refund invariant.

**Why RC allows it**: the write's WHERE doesn't re-check the precondition unless you make it.

**Fix**:
- Make the write conditional: `UPDATE orders SET status='REFUNDED' WHERE id=$id AND status='PAID'`; check affected rows === 1. This is the single most effective RC defense.
- Or lock the row with `FOR UPDATE` before deciding.
- Combine with state-machine `ALLOWED_TRANSITIONS` checks inside the conditional update.

## Dirty read (not possible under RC)

Postgres RC never exposes uncommitted writes, even though the SQL standard allows it at this level. Don't rely on this for other engines (e.g., SQL Server RC can dirty-read unless `READ_COMMITTED_SNAPSHOT` is on; MySQL InnoDB RC does not dirty-read). If you target multiple engines, assume no dirty reads only where guaranteed.

## Summary table

| Anomaly | RC allows? | Typical fix |
|---|---|---|
| Dirty read | No (Postgres) | — |
| Non-repeatable read | Yes | read once; RR if needed |
| Phantom read | Yes | RR/SERIALIZABLE; SKIP LOCKED for workers |
| Lost update | Yes | atomic stmt / FOR UPDATE / OCC |
| Write skew | Yes | SERIALIZABLE + retry, or advisory/predicate lock |
| Read-modify-write race | Yes | conditional update + affected-rows check |
