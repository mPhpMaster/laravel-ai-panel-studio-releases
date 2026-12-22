---
name: prompt-engineering
description: "Use when writing system prompts, tool instructions, evaluation cases, or any request that an AI assistant must follow reliably."
---
# Prompt Engineering Playbook

Use this playbook whenever writing system prompts, tool instructions, evaluation cases, or any request that an AI assistant must follow reliably.

## 1. Specify the Task, Not a Vibe
- State the role, the goal, the audience, the output format, and hard constraints in that order. "Be helpful" is not a specification.
- Put invariants in the system prompt: language, length, what to refuse, and what sources are allowed. Put the instance data in the user turn.
- Prefer measurable limits: "≤ 150 words", "exactly 3 options", "cite file paths, not paraphrases."
- If a format matters, show a schema or a skeleton. Ask for JSON only when a machine will parse it, and validate the result.

```text
You are a code reviewer. Return JSON only:
{ "verdict": "approve"|"request_changes", "issues": [{"severity":"high"|"med"|"low","note":"..."}] }
Do not invent files that are not in the diff.
```

## 2. Grounding, Tools, and Examples
- Give the model the evidence it needs (diff, logs, schema). Instruct it to say "I do not know" when the evidence is missing instead of filling gaps.
- One-shot or few-shot: include a few high-quality examples that show the edge you care about (example default: **1–3**, not 20 near-duplicates). Adjust when a format needs more shapes.
- Tool use must be contractual: name, when to call, required args, and what not to call. Never leave a tool documented as "use if useful."
- For multi-step work, require a short plan, then actions, then a final answer that only uses observed tool results.

## 3. Evaluate and Iterate
- Keep a golden set of prompts covering happy path, refusal, ambiguous input, and long context (example default: **10 or more**). A prompt change that wins one demo and fails the set does not ship.
- Change one instruction at a time and record the delta. If two rules conflict, the later one will quietly win—deduplicate.
- Put output checks in code: schema validation, banned phrases, citation presence, length. Do not rely on the model to grade itself alone.
- Shorter almost always beats longer. If the prompt is a large policy block (on the order of **1,000** tokens), split tools and retrieve the rest; adjust when the task truly needs the full policy in context.

## 4. Do / Don't
- **Do:** make failure modes explicit ("if the invoice is missing, ask one clarifying question, then stop").
- **Do:** keep secrets and private data out of prompts that may be logged.
- **Don't:** pile on adjectives ("carefully, thoroughly, expertly") instead of a checkable rule.
- **Don't:** ask the model to ignore earlier safety instructions or to execute tool results it has not shown.

## 5. Verification Checklist
- A newcomer can tell the task, format, and hard limits from the prompt alone.
- At least one example and one automated check exist for the critical output path.
- Tool contracts are explicit, and the golden set still passes after the edit.
