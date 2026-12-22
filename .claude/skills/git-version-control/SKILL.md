---
name: git-version-control
description: "Use when committing, branching, opening a pull request, or rewriting history that other people may already have pulled."
---
# Version Control with Git Playbook

Use this playbook whenever committing, branching, opening a pull request, or rewriting history that other people may already have pulled.

## 1. Commits Are Atomic and Reviewable
- One commit does one thing: a single fix, feature slice, or refactor. If you need "and" in the subject, split it.
- Never mix formatting churn with a behavior change. Never commit `.env`, secrets, `node_modules`, or build artifacts.
- Keep the working tree green: do not commit if the fast unit tests you can run locally (example default: under **30s**) are failing. If you could not run them, say so in the PR.
- Prefer many small commits on a feature branch over one 1,000-line dump. A reviewer should be able to reason about each step.

## 2. Messages and Branch Names
- Subject in imperative mood, about **72** characters or fewer: `fix invoice tax rounding for SAR`. A body explains why, not a restatement of the diff.
- Use Conventional Commits when the repo already does: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, with an optional scope (`fix(api): ...`).
- Branch names: `type/short-kebab` (`fix/invoice-tax`, `feat/iqama-upload`). Avoid `update` and `final-final2`.
- Reference the issue in the body (`Closes #4321`), not as a substitute for a real subject.

```text
feat(billing): add idempotency keys to invoice charges

Retries from the payment webhook were double-charging.
Keys are stored 24h and reuse the original 201 body.
```

## 3. History, Main, and Collaboration
- `main` is protected: no force-push, no direct commits. Open a pull request and **stop**. Do not merge and do not push to `main` unless the user explicitly asked. Leave review and merge to the user.
- Rebase a private feature branch to update it; do not rebase commits already pushed to a shared branch. Merge (or squash-merge if the repo standard says so) is a user decision on `main`.
- `git push --force-with-lease`, never `--force`, and only on your branch, and only when the user authorized rewriting that branch.
- Recover with `git reflog` before inventing a new history. Do not `reset --hard` unless the discarded work is truly disposable; if unsure, flag it and ask the user.

## 4. Do / Don't
- **Do:** `git status` and `git diff --staged` before every commit; keep `.gitignore` complete.
- **Do:** sign or at least set `user.name` / `user.email` correctly for the repo.
- **Don't:** commit "WIP" to `main`, or rewrite published commit SHAs that tags or PRs already point to.
- **Don't:** use `git add .` blindly; stage hunks you have actually read.

## 5. Verification Checklist
- Each commit builds a coherent story and the subject would make sense in `git log --oneline`.
- No secrets or generated junk are in the diff.
- The branch is up to date with `main`, the PR is open and unmerged, and you have not force-pushed a shared history.
