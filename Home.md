These standards are designed for proper vibe coding with agents.

Since we have ai agents like Claude Code, we need to standardize how we use AI agents to improve cost efficiency and maximize the benefits of these tools.

## Table of Contents

| Page | What it covers |
| --- | --- |
| [Working Principles](#Working-Principles) | Seven rules for everyday work with AI agents |
| [AI Context Files](#Context-Files) | The standard project structure for agent context |
| [CLAUDE.md Guide](CLAUDE-md-Guide) | What to put in `CLAUDE.md`, and what to leave out |
| [CLAUDE.md Refactor Prompt](CLAUDE-md-Refactor-Prompt) | A prompt to fix a long, outdated, or contradictory `CLAUDE.md` |
| [Recommended Skills](Recommended-Skills) | Skills worth installing |

## Working Principles

1. **Plan First.** Any task touching more than 1 file starts with plan mode or a short spec (goal, acceptance criteria, constraints).
2. **One Task, one session.** `/clear` between tasks; after 3 failed prompts, start a new session with clearer context.
3. **Tests as proof.** Fix a bug only after a failing test exists; new features ship with tests.
4. **Small commits.** Commit every successful step; revert through git.
5. **Humans stay accountable.** Understand every change before merging; human review is mandatory.
6. **Data hygiene.** Never paste credentials, production data, or client data into prompts.
7. **Pick the Model.** The strongest model for planning and hard problems, a fast model for routine tasks.

## Context Files
This structure is adapted from the Claude documentation and [GitHub Spec Kit](https://github.github.io/spec-kit/).

```text
project-name/
├── .claude/
│   ├── skills/
│   └── hooks/
├── .specify/
│   ├── memory/
│   │   └── constitution.md
│   ├── scripts/
│   └── templates/
├── CLAUDE.md
├── docs/
│   ├── testing.md
│   ├── database.md
│   ├── design-system.md
│   └── security.md
├── specs/
│   ├── 001-feature-1/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── task.md
│   ├── 002-feature-2/
│   │   ├── spec.md
│   │   ├── plan.md
│   │   └── task.md
│   └── 003-feature-3/
│       ├── spec.md
│       ├── plan.md
│       └── task.md
├── public/
│   ├── assets/
│   └── .builds/
└── package.json
```

To write the `CLAUDE.md` file, see the [CLAUDE.md Guide](CLAUDE-md-Guide).

