---
name: refactoring
description: "Use when cleaning structure, extracting modules, renaming a concept, or preparing a messy area so a feature can land safely."
---
# Refactoring Playbook

Use this playbook whenever cleaning structure, extracting modules, renaming a concept, or preparing a messy area so a feature can land safely.

## 1. Preconditions
- Refactor only with a safety net: tests that characterize the current behavior, or a characterization suite you add first. No net means you are rewriting, not refactoring.
- Separate refactors from feature work. Two PRs or two commit series: first the structure, then the behavior change. Mixed diffs hide bugs. Open each PR and stop; do not merge.
- Scope a pass to one smell and one area (a class, a package, a service module). A "cleanup" that touches a large share of the tree (for example **20** files) is a rewrite and needs its own plan, or a split the user approves.
- Measure complexity before and after (cyclomatic complexity, file length, number of responsibilities). If those do not drop, stop.

## 2. Safe Mechanical Steps
- Stay in the catalog: extract function, extract class, rename, move, invert if, replace magic number, introduce parameter object, replace conditional with polymorphism when it truly varies.
- Keep steps green: after each extraction or rename, tests pass. Commit that step. You must be able to revert one hop without discarding the rest.
- Use the compiler and automated rename (for example an IDE rename, `rector`, or `ts-morph`) over hand-edited strings. Then search for leftover old names in docs and configs.
- Preserve public contracts or bump a version. When external callers exist, flag a deprecation (`@deprecated`, a proxy) and ask the user before a breaking removal; do not silently drop a published API.

```typescript
// Before: 80-line handler. After: orchestrator + named steps.
const invoice = await loadOpenInvoice(id);
const charge = computeCharge(invoice, now);
await persistCharge(charge);
```

## 3. When to Stop or Back Up
- Do not flatten a working abstraction to "make it cleaner" mid-feature. Opportunistic cleanup is fine; architectural swings are not casual—flag them and ask the user.
- If tests fail and you cannot explain why after a short, focused look (about **15 minutes** is a useful default), revert the last step and try a smaller cut.
- Watch for behavior drift: timestamps, sort order, error messages that clients parse, and default values. Refactors do not "improve" these quietly.
- Delete the old path once the new one is proven. Parallel implementations (`v2Service`) should not linger; flag a removal date and ask the user rather than leaving both paths indefinitely.

## 4. Do / Don't
- **Do:** rename lying identifiers as you pass them; that is refactoring, not noise.
- **Do:** leave the public API of a module smaller than you found it, when possible.
- **Don't:** reformat the entire file, upgrade a framework, and extract a service in one commit.
- **Don't:** introduce a generic `Utils` / `Helper` dumping ground as the destination of an extract.

## 5. Verification Checklist
- Tests (old or newly added characterization tests) passed after every step and still pass at the end.
- The diff is structure-only, or behavior changes are in a clearly marked follow-up.
- Complexity in the targeted area went down, and the old path was removed or scheduled with the user.
