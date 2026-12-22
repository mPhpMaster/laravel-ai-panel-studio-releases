---
name: testing-strategies
description: "Use when adding features, fixing bugs, or deciding what to test and at which layer."
---
# Testing Strategies Playbook

Use this playbook whenever adding features, fixing bugs, or deciding what to test and at which layer.

## 1. Choose the Right Layer
- Unit tests cover pure logic and domain rules (pricing, validation, state machines). They do not boot a database or the network. Example defaults: under **100ms** per test, under **30s** for the unit suite; adjust when the suite is larger but still a fast local loop.
- Integration tests cover adapters: an HTTP layer plus the database (for example a framework feature test), a repository against Postgres, a queue worker. Use a real engine (or a close testcontainer), not a lie-filled mock of your ORM.
- End-to-end tests cover a thin set of critical user paths only (sign in, pay, refund). Example default: about **3–8** paths. They are slow and brittle; do not duplicate unit cases there.
- The pyramid holds: many unit, fewer integration, very few E2E. If a bug can be caught one layer down, move the test down.

## 2. Test Behavior, Not Implementation
- Name tests as facts: `it('rejects a voided invoice with 409')`. Assert outputs and side effects, not private methods or call counts unless the collaboration is the contract.
- Follow Arrange–Act–Assert. One logical assertion per test (multiple `expect`s on the same outcome are fine).
- Cover the interesting edges: zero, empty, max length, timezone boundaries, duplicate submits, missing auth. Happy path alone is not enough.
- Every production bug gets a regression test that failed before the fix.

```typescript
test("rejects a voided invoice with 409", async () => {
  const invoice = await seedInvoice({ status: "void" });
  const res = await api.post(`/invoices/${invoice.id}/charge`, { cents: 1000 });
  expect(res.status).toBe(409);
});
```

## 3. Determinism and Doubles
- Tests must be isolated and repeatable: no shared wall-clock, no leftover rows, no test order dependence. Use a fake clock, fixed UUIDs, and transactions or truncates between cases.
- Mock only at the true boundary (HTTP client, mailer, clock). Do not mock the system under test or the database you claim to be testing.
- Flakes are failures. Quarantine a flake within **one** CI cycle by default, then fix or delete it; never retry away a race. If you cannot fix it in this change, flag it and ask the user; do not leave it silent on `main`.
- Aim for meaningful coverage on changed domain code, not a vanity **100%**. New branches in billing and auth should not ship untested.

## 4. Do / Don't
- **Do:** write the failing test first when the expected behavior is clear (bug or well-specified feature).
- **Do:** keep fixtures small and explicit; a 200-row factory dump hides the important field.
- **Don't:** assert on full HTML snapshots or exact error wording that is not part of the contract.
- **Don't:** skip tests with `xit` / `@disabled` and leave them in `main`.

## 5. Verification Checklist
- A new behavior has a test at the lowest reliable layer, including at least one edge case.
- The unit suite is deterministic and stays near the time budget above locally.
- No new mocks wrap code you are supposedly testing, and no skipped tests were added.
