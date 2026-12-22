# General Skills

Language-agnostic playbooks for an AI assistant doing general software work. Each `<name>/SKILL.md` is markdown with portable YAML frontmatter (`name` and a one-line `description` of when to use it), numbered directives, Do/Don't, and a verification checklist.

## How to use

Load or attach a playbook when the task matches its `description` or the topic in the table below. Follow the numbered directives in order, honor Do/Don't, and run the verification checklist before considering the work done. Examples in TypeScript, Python, PHP/Laravel, or SQL are labeled as examples; apply the same rule in whatever language the project uses.

When a playbook would require a human decision (a merge, a breaking change, a taste call), flag it, ask the user, and if the work is in a repo, open a pull request and stop. Do not merge or push to `main`.

| Skill | Topic |
| --- | --- |
| `api-design` | Resource-oriented HTTP APIs, status codes, pagination, and versioning |
| `clean-code-principles` | Small functions, honest names, and comments that explain why |
| `code-review` | Review for correctness and risk; keep PRs reviewable |
| `database-design` | Keys, constraints, indexes, and production-safe migrations |
| `debugging-strategies` | Reproduce, isolate with evidence, and fix the root cause |
| `documentation` | Docs for the next reader: why, how, and what must not change |
| `error-handling` | Typed failures, bounded retries, and actionable errors |
| `git-version-control` | Atomic commits, conventional messages, and protected main |
| `performance-optimization` | Measure first, then fix hot-path I/O and complexity |
| `prompt-engineering` | Task-shaped prompts, tool contracts, and evaluation hooks |
| `refactoring` | Behavior-preserving steps behind tests, in small commits |
| `security-best-practices` | Validation, least privilege, secrets, and safe defaults |
| `system-architecture` | Boundaries, explicit dependencies, and failure-aware design |
| `testing-strategies` | Unit, integration, and thin E2E tests at the right layer |
