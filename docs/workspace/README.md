# Polaris.js workspace

The CSEN 603 Software Engineering course project used `.agent/` for requirements, design references, and implementation guidance. This directory preserves that internal structure and groups the original working notes with the current maintenance guides. Run application commands from the repository root.

## Active guidance

| Resource | Use it for |
| --- | --- |
| [Repository instructions](.agents.md) and [setup guide](SETUP_GUIDE.md) | Naming conventions, local setup, and verification. |
| [Agent entry point](.agent/agent.md) and [feature workflow](.agent/workflow.md) | Planning, implementation, review, and testing. |
| [Requirements index](.agent/requirements.md) and [page blueprint](.agent/pages.md) | Course stories, dependencies, and screen design. |
| [Design library](.agent/Design/) and [agent skills](.agent/skills/) | Page mock-ups, UI tokens, accessibility, and review procedures. |
| [Project data](.agent/project_data/) | Architecture, shared components and hooks, and decisions. |
| [Working with a coding agent](how_to_use_agent.md) | Starting feature and documentation tasks. |

Keep each current feature plan at `docs/workspace/plans/<topic>/PLAN.md` so the plans can be browsed alongside the workflow.

[Root AGENTS.md](../../AGENTS.md) directs feature requests to the original agent process. During the DOCUMENT step, use the [documentation workflow](../documentation-workflow.md) to update the affected guides. Its instructions take precedence on documentation conflicts.

## Original references and archive

[RequiredData.md](reference/RequiredData.md) and [demi_relation.md](reference/demi_relation.md) explain the course data design. Use [the current types](../../src/types.ts) and [seed data](../../src/store/initialData.ts) to confirm the active implementation. The [demo data guide](../demo-data.md) lists the current accounts and reset steps. The original source documents stay in [ref/](../../ref/), with a [reference guide](../reference-guide.md) that maps course requirements to code.

The [workspace archive](archive/README.md) contains completed plans, fixture notes, past audits, and the original workspace snapshots. It includes the original versions of the setup, agent usage, and architecture guides alongside their current counterparts.

## Tool configuration

[Vite](../../vite.config.ts), [TypeScript](../../tsconfig.json), [ESLint](../../eslint.config.js), and the [npm manifest](../../package.json) live at the repository root. The TypeScript project references keep browser and Vite configuration checks separate. The repository's [editor ignore rules](../../.gitignore) keep local VS Code settings out of Git and allow shared extension recommendations when present.
