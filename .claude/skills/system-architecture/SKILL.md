---
name: system-architecture
description: "Use when starting a service, splitting a module, adding a queue or cache, or deciding how two parts of the system may talk."
---
# System Architecture Playbook

Use this playbook whenever starting a service, splitting a module, adding a queue or cache, or deciding how two parts of the system may talk.

## 1. Boundaries and Dependencies
- Draw the domain first: a bounded context owns its data and publishes a contract. Billing does not reach into Identity tables; it calls an Identity API or consumes events.
- Dependencies point inward: domain logic does not import HTTP or framework controllers, or SQL drivers. Adapters implement ports; the core stays testable without a container.
- One deployable has one reason to scale or fail. If "the API box" also runs long PDF jobs, extract a worker before it blocks request threads.
- Prefer a modular monolith until a split has a concrete reason (independent deploy, different SLOs, a team boundary). A new repo is not an architecture. If a split is tempting but the reason is soft, flag it and ask the user.

## 2. Sync vs Async and Failure
- Synchronous calls are for requests that must finish in the user path. Use the same example default budgets as `performance-optimization` (adjust to the service's SLO): API p95 under **300ms**, with edge user-path budgets often in the **200–500ms** range. Use async (queue, outbox) for email, webhooks, and fan-out.
- Every remote call has a timeout (example default: **3–10s**, depending on the dependency), bounded retries, and a defined fallback (fail, cached value, or degraded mode). Never wait forever. Retry timing follows `error-handling` (example default: **1s, 2s, 4s, 8s**, give up after **5** attempts).
- Design for partial failure: if Payments is down, the app still lists invoices. Record the inconsistency and recover with a retry or outbox, do not pretend the write succeeded.
- Idempotency and at-least-once delivery are the default for consumers. Process a message twice and the state must stay correct.

```text
Client -> API  (sync, example 300ms p95 / 200–500ms edge budget)
       -> Outbox -> Queue -> Worker -> Payments
                   (retry 1s, 2s, 4s, 8s; give up after 5)
```

## 3. Data, Coupling, and Change
- A single writer owns each piece of data. Other services get a copy or a query API; they do not share a writeable database.
- Contracts are versioned. Events are additive (`InvoiceVoided v1` gains optional fields; it does not rename `invoice_id` in place).
- Put cross-cutting concerns in one place: authn/z, logging with a request ID, rate limits, feature flags. Do not reimplement them per controller.
- Document the operational shape: what runs, what it talks to, and how to degrade. An architecture that exists only in someone's head will drift.

## 4. Do / Don't
- **Do:** start with the simplest topology that meets today's load and SLOs, and write down the trigger that would justify the next split.
- **Do:** keep a request ID across process and queue boundaries.
- **Don't:** add a microservice, Kubernetes, or an event bus to decorate a CRUD app with three screens.
- **Don't:** let two services join across each other's tables "just this once."

## 5. Verification Checklist
- Each module or service has a stated owner, data it may write, and a contract it publishes.
- Timeouts, retries, and degradation are defined for every outbound dependency.
- No new cross-database writes or hidden synchronous chains were introduced on the user path.
