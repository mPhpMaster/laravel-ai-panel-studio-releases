---
name: api-design
description: "Use when adding or changing an HTTP/JSON API or any contract that another service or frontend will call."
---
# API Design Playbook

Use this playbook whenever adding or changing an HTTP/JSON API, or any contract that another service or frontend will call.

## 1. Resources, URLs, and Verbs
- Model nouns, not verbs: `GET /invoices/{id}`, `POST /invoices`. Avoid `/getInvoice` and `/doVoid`.
- Exception: state-transition actions that are not a full resource replace become `POST` sub-resources, for example `POST /invoices/{id}/void` or `POST /invoices/{id}/publish`. Use this when the transition has its own rules or side effects; do not hide it behind `PATCH` with a magic field, and do not invent a verb-only path such as `/doVoid`.
- Collection names are plural and stable. Path parameters are opaque IDs, never bare emails or file paths.
- Use HTTP verbs for meaning: GET is read-only and cacheable, POST creates (or, as above, performs a named transition), PUT replaces, PATCH updates a subset, DELETE removes. Do not hide a write behind GET.
- Nest only one level deep (`/users/{id}/invoices`). Deeper trees become query filters on a collection.

## 2. Status Codes, Errors, and Idempotency
- Success: `200` for reads and in-place updates, `201` with `Location` for creates, `204` for deletes with no body, `202` for accepted async work.
- Client errors: `400` for malformed input, `401` unauthenticated, `403` forbidden, `404` missing, `409` conflict, `422` for semantic validation, `429` when rate-limited.
- Error body is consistent: `{ "error": { "code": "INVOICE_ALREADY_VOIDED", "message": "...", "details": [] } }`. `code` is stable; `message` is for humans.
- Mutating endpoints accept an `Idempotency-Key` header (UUID). Retain keys at least **24 hours** by default; adjust when justified. A replay returns the original status and body, never a second side effect.

```php
// Example (Laravel): reject unknown fields and return 422, not 500
$request->validate(['email' => 'required|email|max:255']);
```

## 3. Pagination, Filtering, and Versioning
- Prefer cursor pagination over `offset` once a list can grow large (example default: more than **100** rows): `?cursor=...&limit=50`. Example defaults: `limit` **20**, max **100**; adjust when the API documents a different budget.
- Never return unbounded arrays. Always include `{ "data": [], "next_cursor": null }`.
- Breaking changes go to a new version (`/v2/...` or `Accept: application/vnd.myapp.v2+json`). Additive fields are compatible; renamed or removed fields are not.
- Document required vs optional fields and default values. Dates are ISO-8601 in UTC (`2026-12-04T04:14:00Z`).

## 4. Do / Don't
- **Do:** keep request and response shapes symmetric and typed (OpenAPI or a shared schema).
- **Do:** make PUT and DELETE idempotent by design; include ETags or `updated_at` for lost-update protection.
- **Don't:** overload one endpoint with a `?action=` switch, or return `200` with `{ "success": false }`.
- **Don't:** leak stack traces, SQL, or internal IDs in error payloads.

## 5. Verification Checklist
- Every new route has a verb, status table, and error code list.
- List endpoints are bounded and cursor-paginated; writes declare idempotency behavior.
- A client can be written from the contract alone, with no hidden side effects on GET.
