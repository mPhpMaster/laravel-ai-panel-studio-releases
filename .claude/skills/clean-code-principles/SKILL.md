---
name: clean-code-principles
description: "Use when writing or editing application code, reviewing a messy module, or deciding how to name, split, or comment a change."
---
# Clean Code Principles Playbook

Use this playbook whenever writing or editing application code, reviewing a messy module, or deciding how to name, split, or comment a change.

## 1. Names That Reveal Intent
- A name is wrong if a reader still needs a comment to know what it holds or does. Prefer `elapsedMs` over `t`, `isExpired` over `flag`, `chargeInvoice` over `handle()`.
- Use a verb phrase for functions (`fetchUserById`) and a noun for types and values (`UserProfile`, `retryLimit`). Booleans start with `is`, `has`, `can`, or `should`.
- Match domain language already in the codebase. If the product says "iqama", do not invent `residencePermit` beside it.
- Avoid encodings in names (`strName`, `arrUsers`, `objData`). The type system already says that.

## 2. Functions Stay Small and Single-Purpose
- Keep a function small and focused. Example defaults: about **30 lines** and **4 parameters**; a 5th argument becomes a typed options object. Adjust when justified (a tight algorithm, a generated block), and say why.
- One function does one thing at one abstraction level. If a body both talks to the database and formats a PDF, split it.
- Prefer early returns over deep nesting. More than **2 levels** of `if/for/try` is a split signal by default; flatten or extract when it goes deeper without a clear reason.

```typescript
function discount(totalCents: number, isMember: boolean): number {
  if (totalCents <= 0) return 0;
  if (!isMember) return totalCents;
  return Math.round(totalCents * 0.9);
}
```

## 3. Structure, Comments, and Dead Weight
- Keep related code adjacent: types, then constants, then public API, then private helpers. Files over about **300 lines** usually hide a second module; split when justified, rather than growing a second responsibility in place.
- Comments explain *why* (a constraint, a bug, a trade-off), never what the next line already says. Delete restating comments. Update or remove any comment you just made stale. Other playbooks defer to this rule; see `documentation` for user-facing docs and API references.
- No leftover debug (for example `console.log` or `dd()`) or commented-out blocks in a finished change. Delete unused imports and unreachable `else` branches.

## 4. Consistency Beats Cleverness
- Follow the project's formatter and linter (for example Prettier, Pint, Black, or phpcs). Do not hand-format against them.
- Do not mix error styles in one module (exceptions in one function, `null` in the next, tuples in a third).
- Magic numbers get a named constant once they appear twice or carry meaning (`MAX_LOGIN_ATTEMPTS = 5`, not `if (n > 5)`).

## 5. Do / Don't
- **Do:** rename on the way past a misleading identifier; extract a helper when a block needs its own title.
- **Do:** keep functions pure when they can be—input in, value out, no hidden I/O.
- **Don't:** abbreviate into riddles (`mgr`, `tmp2`, `data1`) or write a "Util" dumping ground.
- **Don't:** copy-paste a 15-line block; parameterize it or you will fix only one of the copies.

## 6. Verification Checklist
- Every new public name is searchable and unambiguous in this repo.
- Functions you touched stay near the size and parameter defaults above, or the PR says why they do not.
- Nesting is shallow, and no commented-out code remains.
- A teammate can read the diff and explain the behavior without asking what a name means.
