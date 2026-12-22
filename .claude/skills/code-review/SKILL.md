---
name: code-review
description: "Use when reviewing a pull request, requesting a review, or deciding whether a change is ready to merge."
---
# Code Review Playbook

Use this playbook whenever reviewing a pull request, requesting a review, or deciding whether a change is ready to merge.

## 1. Shape the Review so It Can Succeed
- A reviewer should be able to finish in about **30 minutes**. Aim for PRs under **400** changed lines by default (excluding generated lockfiles); adjust when justified, or split into stacked or sequential PRs.
- The description states why, the risk, and how it was tested. Include a screenshot or log snippet for UI or incident fixes.
- Self-review the diff before opening or submitting the PR: no leftover debug, no unrelated files, and say whether tests were run.
- When acting as an agent: open the PR and **stop**. Do not merge and do not push to `main`. If the review is blocked or needs a judgment call, flag it and ask the user; do not wait on a human SLA.

## 2. What to Look At (in Order)
- Correctness: does it implement the agreed behavior, including errors and empty states?
- Risk: auth, data loss, migrations, concurrency, secrets, PII, and rollback. A revert plan should be obvious.
- Tests: a behavior change without a test needs a stated reason. A bug fix without a regression test is incomplete.
- Clarity and design: names, boundaries, and duplication. Ask for a split if a file now does two jobs.
- Style last, and only when the linter cannot catch it. Do not bikeshed formatting in a review that already has a formatter.

```text
Issue (blocking): chargeInvoice can run twice if the webhook retries.
The unique key is mentioned in the description but is not in the migration.
```

## 3. How to Comment
- Comment on the code, not the person. Lead with the concrete problem and a suggested direction, not a vague "this feels off."
- Label severity: **blocking**, **should**, **nit**. Do not mark nits as required.
- If you disagree on taste, defer to the owner's convention or the existing module style. Consistency in-tree beats a personal rule. If that convention is unclear, flag it and ask the user.
- If the user asked for a review, leave a clear verdict (approve or request changes) and still do not merge. Request changes when merge would be a mistake. Otherwise summarize findings, flag residual risk, and ask the user.

## 4. Do / Don't
- **Do:** check out the branch and run the failing path when the risk is high (payments, migrations, auth), or say that you could not and what you still checked.
- **Do:** praise a sharp test or a good extraction; reviews are a teaching record.
- **Don't:** approve a PR you have not opened, or merge on anyone's behalf unless the user explicitly asked.
- **Don't:** expand scope in review ("while you are here, rewrite X") unless it is a blocker; flag follow-ups instead.

## 5. Verification Checklist
- The PR has a why, a test note, and a size a reviewer can finish in about 30 minutes (or a stated reason it is larger).
- Blocking comments name a defect and a path to fix; nits are marked as nits.
- Auth, data, and migration risk were explicitly considered, or marked N/A.
- As an agent, the PR is open and unmerged, and any judgment call was flagged for the user.
