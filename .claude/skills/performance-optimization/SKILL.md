---
name: performance-optimization
description: "Use when a page, query, or job is slow, when setting latency budgets, or before optimizing code that has not been profiled."
---
# Performance Optimization Playbook

Use this playbook whenever a page, query, or job is slow, when setting latency budgets, or before "optimizing" code that has not been profiled.

## 1. Measure First
- Define the metric and the budget up front. "It feels slow" is not a baseline. Example defaults (adjust to the service's SLO): API p95 under **300ms**, with edge user-path budgets often in the **200–500ms** range; page TTFB under **200ms**; job throughput as a stated **N/min**. Use the same defaults in `system-architecture`.
- Profile in a production-like environment with realistic data volume. A 10-row table will not show the missing index.
- Find the hot path: flame graph, `EXPLAIN ANALYZE`, a query log, or a browser performance panel. Optimize the top frames that own a meaningful share of the time (often about **20%** or more).
- Record before/after with the same fixture. A change without numbers did not ship an optimization.

## 2. Fix Complexity and I/O Before Micro-Tweaks
- Drop accidental O(n²): N+1 queries, per-row HTTP calls, loops that re-parse the same JSON. Batch and cache at the correct layer.
- Push work to the database only when it is set-based. Do not load a huge result (for example **100k** rows) into the application process to filter in memory what SQL can filter with an index.
- Cache what is expensive and stable, with a TTL and a key that includes every input that changes the result. Invalidate on write; do not invent a cache that can be stale forever.
- Move non-user-path work to a queue. Do not hash images or send email on the request thread.

```sql
-- Before: 1 + N queries. After: one indexed lookup.
SELECT * FROM invoices
WHERE user_id = :user_id AND status = 'open'
ORDER BY created_at DESC
LIMIT 20;
-- INDEX (user_id, status, created_at DESC)
```

## 3. Budgets, Pagination, and Restraint
- Every list is bounded. Follow the cursor-pagination contract and example `limit` defaults in `api-design` unless the endpoint documents a different budget. Unbounded serialization is a latency and memory bug.
- Watch allocations and payload size. A JSON response over about **200 KB** for a screen usually means over-fetching; adjust the budget when the payload is intentionally large (exports, media metadata).
- Connection pools, timeouts, and concurrency limits are part of performance. A fast handler that deadlocks the pool is still an outage.
- Stop when the budget is met. Micro-optimizing a small helper while a query still dominates the time is waste.

## 4. Do / Don't
- **Do:** add a regression metric (test, benchmark, or dashboard alert) for anything you just made fast.
- **Do:** treat p95/p99 as more honest than the mean.
- **Don't:** sprinkle caches everywhere without a key design and eviction plan.
- **Don't:** denormalize, shard, or rewrite in a "faster" language before fixing N+1 and missing indexes.

## 5. Verification Checklist
- A baseline and a post-change measurement exist for the same scenario.
- The change targets a profiled hot path or I/O issue, not a guess.
- Lists are bounded, and a budget or alert will catch a regression.
