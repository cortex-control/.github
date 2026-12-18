# Cortex

A Coordinator–Executor framework for auditable AI-assisted software engineering, with Human-in-the-Loop approval gates and deterministic verification.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/cortex-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/cortex-architecture-light.svg">
  <img alt="Cortex — Isolated Coordinator–Executor Architecture with Human-in-the-Loop Gates" src="./assets/cortex-architecture-light.svg">
</picture>

### Roles and Boundaries

| Layer | Role | Responsibilities | Access and Restrictions |
|---|---|---|---|
| **Human-in-the-Loop** | **Maintainer** | Holds final approval across three gates: **Contract** (scope and acceptance criteria), **Authorization** (plans and substantive decisions), and **Preview** (deliverables and sign-off) | Full authority across contracts, repositories, and approval gates |
| **Isolated Agents** | **Coordinator** | Manages issue contracts, reads and verifies handoff artifacts, escalates approvals to the Maintainer, assigns and authorizes Executors, audits diffs and CI, and closes verified issues | Read-only access to the target repository (no local checkout); never modifies files, runs tests, or commits |
| **Isolated Agents** | **Executor (1..N)** | Reads contracts, writes handoff artifacts, implements changes in the target repository, runs tests and preflight checks, commits and pushes, and submits updates | Target repository checkout only; never edits issue contracts or closes issues |

## Design Constraints

- **Concurrency isolation:** Each issue has at most one active Executor; independent issues can run in parallel across separate checkouts or repositories.
- **Issue as single contract:** Scope, impact analysis, allowed file paths, and acceptance criteria are recorded exclusively in the issue tracker, not in chat history.
- **Deterministic gates (`assign` → `authorize` → `preflight` → `close`):** Handoff artifacts (impact inventories, questions, plans, and decision requests), contract hashes, diff bounds, and CI status are verified with `SHA-256` and CLI checks.
- **Cross-host execution:** Coordinator and Executor sessions can run on one host or across separate hosts via synced handoff artifacts.

## Reference Stack

The architectural principles are tool-agnostic. The reference
implementation uses the stack below. Adopting other tools may require
adapting integrations, operational procedures, and deterministic checks.

Automated agent orchestration is recommended so the Maintainer does
not become a meat proxy relaying prompts between the Coordinator and
Executor.

| Component | Reference | Requirement |
|---|---|---|
| **Agent orchestration** | [T3 Code](https://t3.codes/) | Isolated multi-agent sessions, automated callbacks, and optional cross-host dispatch |
| **Issue tracking** | [Linear](https://linear.app/) | Structured contracts, review comments, and status transitions via API or MCP |
| **Version control and CI** | [GitHub](https://github.com/) | Read-only diff and commit inspection with automated CI checks |
| **Handoff sync (optional)** | [Syncthing](https://syncthing.net/) | Cross-host file sync when Coordinator and Executor run on separate hosts |

## Core Repositories

- [`cortex-control/orchestration`](https://github.com/cortex-control/orchestration): shared deterministic CLI checks (`checks.gate`, `checks.artifacts`), local issue cache and dependency graph (`retrieval`), and protocol guides
- [`cortex-control/coordinator-template`](https://github.com/cortex-control/coordinator-template): template for initializing a project Coordinator workspace (`AGENTS.md`, rules, skills, operational docs, and tests)

Each project maintains its own Coordinator repository, typically private under a dedicated organization to keep it separate from target and personal repositories. To adopt Cortex on a project, install [`cortex-control/orchestration`](https://github.com/cortex-control/orchestration) and create a Coordinator repository from [`cortex-control/coordinator-template`](https://github.com/cortex-control/coordinator-template). Shared commit conventions for Coordinator and tooling repositories are defined in [`CONTRIBUTING.md`](https://github.com/cortex-control/.github/blob/main/CONTRIBUTING.md).
