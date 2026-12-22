---
name: error-handling
description: "Use when writing try/catch, designing API errors, adding retries, or deciding what happens when a dependency fails."
---
# Error Handling Playbook

Use this playbook whenever writing `try/catch`, designing API errors, adding retries, or deciding what happens when a dependency fails.

## 1. Make Failures Explicit
- Distinguish programmer errors (bugs: violated invariants) from operational failures (network, 429, user input). Crash or fail loud on bugs; handle operations.
- Use typed results or typed exceptions consistently in a module. In TypeScript, prefer a `Result<T, E>` or a thrown domain error—not both in the same function.
- Do not catch and ignore. An empty `except: pass`, `catch (e) {}`, or a catch-and-return-null (for example Laravel's `catch (\Throwable $e) { return null; }`) is a defect unless the next line explains why and logs.
- Map errors at the edge: domain `InvoiceAlreadyVoided` becomes HTTP **409** with a stable code. Do not leak raw SQLSTATE or a language traceback to clients.

```python
class InvoiceAlreadyVoided(Exception):
    code = "INVOICE_ALREADY_VOIDED"

# At the HTTP edge: 409 + {"error": {"code": ..., "message": ...}}
```

## 2. Retries, Timeouts, and Transactions
- Every outbound call has a timeout. Retries are only for idempotent or safely retryable failures (network, **429**, **503**), with exponential backoff and jitter. Example default: **1s, 2s, 4s, 8s**, cap **5** attempts; adjust when the dependency's SLO or idempotency window requires it.
- Do not retry **400**, **401**, **403**, **404**, or **422**. Fix the request or fail.
- Partial success must be visible: if step 2 of 3 fails, do not report success. Use a transaction for one database, and an outbox or compensation for cross-system work.
- Surface cancellation and deadlines to callees. A job that already exceeded its SLA should stop, not start another long call.

## 3. Logging and User-Facing Messages
- Log at the right level: `info` for expected business declines, `warn` for recoverable dependency issues, `error` for unexpected failures that need a person.
- Structured logs include a request or correlation ID, the error code, and resource IDs—not the full payload if it may contain PII.
- User-facing text is specific and actionable ("Invoice 1842 is already voided") and never a stack trace. Operators get the stack in logs, not in the JSON.
- Alert on unexpected error rate, not on every handled 404. If a new `error` log would fire at a high rate (for example **100×/min**), flag it and name an owner; do not leave it unowned.

## 4. Do / Don't
- **Do:** wrap a third-party exception once, with context (`raise PaymentGatewayError(...) from err`).
- **Do:** test the failure path: timeout, 409, and a mid-transaction crash.
- **Don't:** use exceptions for normal control flow (found vs not found in a hot loop) when a return value is clearer.
- **Don't:** retry forever, or sleep in a tight loop without a cap and jitter.

## 5. Verification Checklist
- Caught exceptions are logged or remapped; none are swallowed.
- Outbound calls have timeouts, a retry policy for retryable errors only, and a final failure path.
- Client error codes are stable, and a test covers at least one failure case you added.
