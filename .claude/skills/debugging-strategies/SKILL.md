---
name: debugging-strategies
description: "Use when a test fails, a production incident is open, or a bug report is missing a clear cause."
---
# Debugging Strategies Playbook

Use this playbook whenever a test fails, a production incident is open, or a bug report is missing a clear cause.

## 1. Reproduce Before You Change Code
- Write the failing path down in one sentence: input, environment, observed result, expected result. If you cannot reproduce it, you are not ready to patch.
- Capture raw evidence first: status code, exception type, request ID, timestamp (with timezone), log lines, and a minimal payload. Do not debug from a paraphrase.
- Reduce to a minimal case. If a large request triggers it, cut fields until only the necessary ones remain (often about **10** or fewer; adjust when justified). If only production fails, diff config, data, and versions—not just code.
- Confirm the failure is deterministic or measure its rate (for example `12/1000` requests). Flakes need a tighter loop, not a guess.

## 2. Form a Hypothesis and Isolate
- Name one hypothesis at a time ("null `user_id` after the v3 migration") and a check that would falsify it. If the check fails, drop the hypothesis; do not stack new theories on it.
- Bisect: `git bisect` across the last known-good commit, or disable half the pipeline (cache, queue, feature flag) until the half that breaks is obvious.
- Read the stack from the top frame you own. Log the exact value and branch taken at the boundary you control (for example `repr(value)` in Python). Prefer a breakpoint or a single structured log over a pile of prints.

```python
# Prove the value at the boundary, then remove the log
logger.info("charge.start", extra={"invoice_id": invoice_id, "cents": cents})
```

## 3. Fix the Cause, Then Guard It
- Patch the invariant that broke (missing validation, racy write, wrong unit) rather than catching the exception and continuing.
- Add a regression test that failed before the fix and passes after. If it is a race, write a concurrent test or a deterministic seam (injected clock, fake lock).
- Search for the same pattern elsewhere (`rg` the symbol or SQL) before closing. One typo is often a family.
- Keep debug logs behind a flag or delete them; leftover noisy logs hide the next incident.

## 4. Do / Don't
- **Do:** change one variable at a time and keep a timeline of what you tried.
- **Do:** check timezones, off-by-one ends, and encodings early—they masquerade as logic bugs.
- **Don't:** restart, redeploy, or clear caches as a "fix" without understanding why that worked.
- **Don't:** ship a retry that hides a 500 you have not explained.

## 5. Verification Checklist
- The bug is reproduced on demand or its rate is measured.
- A single root cause is named, and a test or assertion now guards it.
- Related call sites were searched; temporary debug noise is gone.
