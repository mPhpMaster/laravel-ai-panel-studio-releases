---
name: security-best-practices
description: "Use when designing auth, handling user input, storing secrets, writing API endpoints, or reviewing a change that touches money, PII, or permissions."
---
# Security Best Practices Playbook

Use this playbook whenever designing auth, handling user input, storing secrets, writing API endpoints, or reviewing a change that touches money, PII, or permissions.

## 1. Trust Boundaries and Input
- Everything outside the process is untrusted: request bodies, headers, cookies, webhooks, files, and third-party JSON. Validate type, length, range, and encoding at the edge.
- Use parameterized queries or an ORM; never interpolate user text into SQL, shell, or LDAP. For example, in Laravel use `DB::select('... ?', [$id])` or Eloquent—never `"WHERE id = $id"`. The same rule applies in every language: bind parameters, do not concatenate.
- Encode on output for the context (HTML, URL, JS). Treat stored content as untrusted every time you render it.
- File uploads: allowlist extensions and MIME types, cap size (example default: **5 MB**; adjust to the product), store outside the web root, and serve with a safe `Content-Type`.

```python
# Wrong: cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```

## 2. Authentication, Authorization, and Sessions
- Authenticate with a proven library (session + CSRF, or signed tokens). Store passwords with a slow hash (Argon2id or bcrypt, cost calibrated so a hash takes on the order of **300ms** or more on your hardware; adjust to a measured budget).
- Authorize on every request, on the server, using the resource's owner or policy (for example a policy check such as Laravel's `$this->authorize('update', $invoice)`). Do not hide buttons and call that access control.
- Sessions: `HttpOnly`, `Secure`, `SameSite=Lax` (or `Strict` when possible), short idle timeout, rotate ID on login. Tokens are scoped and expiring; no eternal JWTs with `alg=none`.
- Rate-limit login, reset, and OTP endpoints (example default: **5** attempts / **15 min** / identity; adjust when justified). Log failures without leaking whether the email exists, if that is a product requirement.

## 3. Secrets, Data, and Supply Chain
- Secrets live in the environment or a vault, never in git, images, or frontend bundles. Rotate anything that was committed. If a secret appears in a diff, stop, flag it, and ask the user; do not push it.
- Encrypt sensitive columns at rest when required; TLS for data in motion. Minimize PII you store, and do not log tokens, passwords, or full card numbers.
- Dependency and image updates are part of security. Pin versions, run the ecosystem's audit command (for example `npm audit` or `composer audit`), and drop packages you do not use.
- Default deny: CORS allowlists, no open redirects, no directory listings, error pages that do not include stack traces in production.

## 4. Do / Don't
- **Do:** assume a client can replay, skip, or forge any field, including `user_id` and `role`.
- **Do:** add security tests for authz (access another user's invoice must be **403/404**).
- **Don't:** roll your own crypto, or disable TLS verification "temporarily."
- **Don't:** paste production secrets into tickets, prompts, or chat.

## 5. Verification Checklist
- Every new endpoint has validation, authn, and a policy or gate.
- SQL, shell, and HTML are parameterized or encoded; no secrets are in the diff.
- Rate limits and cookie flags are set on auth paths, and a cross-user access test exists.
