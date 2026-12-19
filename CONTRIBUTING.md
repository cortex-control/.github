# Commit Message Convention

Repositories under `cortex-control` follow the shared
[commit message convention](https://github.com/harishartanto/.github/blob/main/CONTRIBUTING.md)
based on Conventional Commits v1.0.0.

Read and apply that guide when writing or reviewing commits.

## Agent workspace-specific rules

In agent workspaces, including Coordinator and framework management
repositories, `AGENTS.md`, `.agents/rules/**`,
`.agents/skills/**`, and procedures that govern the workflow
define system behavior. Classify changes to these files by
their operational effect, even for Markdown files.

The following mapping takes precedence over the general
type definitions for these repositories.

- `feat` — new rule, skill, workflow, or operational policy/behavior change
- `fix` — broken command, script, or incorrect operational instruction
- `refactor` — restructuring rules, skills, or procedures without changing
  workflow behavior
- `chore` — repo config, `.gitignore`, or tooling with no workflow behavior
  change
- `docs` — human-facing documentation only (e.g., `README.md`,
  `CONTRIBUTING.md`)
