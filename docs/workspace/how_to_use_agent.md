# Working with a coding agent on Polaris.js

Agents that load the repository's root [AGENTS.md](../../AGENTS.md) get the workflow directions automatically. For tools that need an explicit pointer, include `Start with AGENTS.md` in the prompt.

## Documentation

Use the [documentation workflow](../documentation-workflow.md) alongside the original guides. Its instructions take precedence where documentation guidance conflicts. Start with [ref/](../../ref/), the [reference guide](../reference-guide.md), and the current implementation.

```text
Update the Polaris.js setup documentation using AGENTS.md and the documentation workflow.
Verify the commands from the repository root and report their actual outcomes.
```

## Feature work

The root instructions route feature additions, maintenance, and polish through the original [agent entry point](.agent/agent.md) and [feature workflow](.agent/workflow.md). The planning step starts with the [requirements index](.agent/requirements.md) and active application code. The documentation step updates affected guides using both sets of instructions.

```text
Polish the student invitation flow for requirement 29.
Verify the accept and decline paths and check what changes after a reload.
```

For team history, see [academic provenance and branch records](../project-history.md). For available verification commands, see the [setup guide](SETUP_GUIDE.md#check-code-quality).
