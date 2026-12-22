---
name: documentation
description: "Use when writing a README, API doc, runbook, comment, or ADR, or when a change alters how someone runs, calls, or operates the system."
---
# Documentation Playbook

Use this playbook whenever writing a README, API doc, runbook, comment, or ADR, or when a change alters how someone runs, calls, or operates the system.

## 1. Write for a Specific Reader
- Pick the audience and the job: a new teammate bootstrapping, a caller integrating the API, or an on-call engineer at 2am. One page, one job.
- Lead with the task, not the history. The first part of a README (about the first **20** lines by default) must include what the project is, how to run it, and where to go next.
- Prefer examples that can be copied (for example `curl`, a framework serve command, or `pytest`) over adjectives like "simple" or "powerful."
- Link to the source of truth (OpenAPI, Terraform, a dashboard) rather than pasting a copy that will rot.

```markdown
<!-- Example (PHP/Laravel local setup): -->
## Run locally
cp .env.example .env
composer install && php artisan migrate
php artisan serve  # http://127.0.0.1:8000
```

## 2. What Must Be Documented
- A root README: purpose, prerequisites, setup, tests, and how to ship. Keep it short (under about **200** lines by default); move deep topics to `/docs`.
- Public APIs: auth, every endpoint, request/response shapes, error codes, rate limits, and an example. Generate from the schema when you can.
- Operations: how to deploy, migrate, roll back, and where logs/metrics live. A runbook names symptoms, checks, and a first action.
- Decisions: an ADR for choices that are expensive to reverse (datastore, auth model, sync vs async). Record context, options, and why.

## 3. Keep Docs Honest
- Docs change in the same PR as the behavior. An undocumented flag does not exist. Open that PR and stop; do not leave docs for a follow-up that may never land.
- Dates and versions are explicit (`as of 2026-12-04`, for example `requires PHP 8.2+`). Avoid "soon" and "currently we might."
- Delete stale pages. A wrong doc is worse than a missing one. Search the repo for the old name after a rename.
- Code comments follow `clean-code-principles`: explain why, not what. Public function docs cover parameters, return, and thrown errors only when they are not obvious from types.

## 4. Do / Don't
- **Do:** show the unhappy path (expired token, empty list, migration failure) in API and runbook examples.
- **Do:** use the same names as the code (`chargeInvoice`, not "the billing helper").
- **Don't:** screenshot a UI as the only spec, or leave TODOs that say "document this later."
- **Don't:** duplicate a paragraph in three READMEs; one page plus links.

## 5. Verification Checklist
- A newcomer can run or call the change using only the updated docs.
- Examples were actually executed, and names match the code.
- Behavior, flags, and rollback notes landed in the same PR as the change.
