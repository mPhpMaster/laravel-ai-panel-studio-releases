---
name: database-design
description: "Use when creating or altering tables, writing queries, planning migrations, or choosing how an application stores and looks up data."
---
# Database Design Playbook

Use this playbook whenever creating or altering tables, writing queries, planning migrations, or choosing how an application stores and looks up data.

## 1. Schema and Integrity
- Every table has a primary key. Prefer a surrogate `BIGINT`/`ULID` plus a unique business key (`invoice_number`) when the natural key can change.
- Normalize to **3NF** by default. Denormalize only when a measured read path requires it, and document how the copy stays in sync.
- Declare constraints in the database, not only in app code: `NOT NULL`, `UNIQUE`, `FOREIGN KEY`, and explicit `ON DELETE` (usually `RESTRICT`, or `CASCADE` with a reason). Add `CHECK` for stable invariants (for example `amount_cents >= 0`). Keep a rapidly changing status list in a lookup table, or delay a tight enum/`CHECK` until the set is stable and the migration path is clear.
- Types are precise: `TIMESTAMPTZ` not "string dates"; money as `BIGINT` minor units (cents) or `DECIMAL(19,4)`, never float and never 32-bit `INTEGER` (signed `INTEGER` cents overflow past about 21 million in major units). Store currency as a separate column (`currency = 'SAR'`).

```sql
CREATE TABLE invoices (
  id           BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id      BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  amount_cents BIGINT NOT NULL CHECK (amount_cents >= 0),
  currency     CHAR(3) NOT NULL,
  status       TEXT NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- Optional once the status set is stable: CHECK (status IN ('open','paid','void'))
-- or a statuses lookup table.
```

## 2. Access Paths and Indexes
- Design indexes for the queries you run, not for every column. A typical filter is `(tenant_id, created_at DESC)` or `(user_id, status)`.
- Every foreign key you join or filter on needs an index on the referencing side. Confirm with `EXPLAIN ANALYZE` on production-sized data.
- Avoid `SELECT *` in application SQL. Fetch columns you use.
- For list endpoints, index the sort-and-filter tuple that the cursor uses, for example `(user_id, created_at DESC, id DESC)`. Prefer keyset/cursor access over `OFFSET` once the result window can grow large. The HTTP pagination contract (cursor shape, default `limit` and max) lives in `api-design`; this playbook only covers the supporting index and query.
- Watch N+1 in ORMs (for example Eloquent's `Invoice::with('items')->limit(20)`). A request should not run a query per row.

## 3. Migrations and Operations
- Migrations are backward compatible in a expand–migrate–contract sequence: add a nullable column, backfill in batches (example default: **1,000–5,000** rows; adjust to table size and lock budget), then switch writes, then add `NOT NULL`.
- Do not wrap a long backfill in one transaction on a hot table. Avoid `ALTER` that rewrites the whole table during peak traffic; prefer online-safe patterns for your engine.
- Never drop or rename a column in the same release that still has running old code. Keep the old name until every app instance is upgraded. If you cannot confirm that, flag it and ask the user before dropping.
- Take a rollback plan: the down migration, or a feature flag that stops using the new column. Test migrations against a production-like copy.

## 4. Do / Don't
- **Do:** name tables and columns in a consistent, plural-or-singular convention already used in the database.
- **Do:** put an idempotency or uniqueness constraint where a double submit would create a duplicate charge.
- **Don't:** use a JSON blob for fields you filter or join on; promote them to columns.
- **Don't:** share one writable database across two services' schemas "temporarily."

## 5. Verification Checklist
- New tables have PKs, FKs, needed CHECKs, and indexes that match the listed queries.
- Money, time, and status fields use precise types; money is `BIGINT` minor units or `DECIMAL(19,4)`.
- The migration is expand/contract safe, batched if it backfills, and has a rollback path.
