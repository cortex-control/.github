# Commit Message Convention (Brain Repositories)

Repositories under `harishartanto-brains` follow the shared Conventional Commits
convention in [`harishartanto/.github/CONTRIBUTING.md`](https://github.com/harishartanto/.github/blob/main/CONTRIBUTING.md),
with the following override for Brain repositories.

## Brain-specific rule: operational files are not `docs`

In Brain repositories, `AGENTS.md`, `.agents/rules/**`, `.agents/skills/**`,
and operational procedure files that govern agent workflow define system
behavior rather than passive documentation. Map changes as follows:

- `feat` — new rule, skill, workflow, or operational policy/behavior change
- `fix` — broken command, script, or incorrect operational instruction
- `refactor` — restructuring rules, skills, or procedures without changing
  workflow behavior
- `chore` — repo config, `.gitignore`, or tooling with no workflow behavior
  change
- `docs` — human-facing documentation only (e.g., `README.md`,
  `CONTRIBUTING.md`)

Examples:

- `feat(skills): add plan review skill`
- `fix(review): align gate command flags in review skill`
- `docs: clarify human overview in README.md`

```text
refactor(rules)!: replace phase validator with four-gate CLI

The nine-phase manual JSON validator duplicated state already tracked in git
and Linear. Moving checks to four focused gates removes redundant handoff
steps.

BREAKING CHANGE: `checks.phase` is removed; call `checks.gate` instead.
```
