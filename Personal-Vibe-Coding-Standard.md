These standards are designed for proper vibe coding with agents.

Since we have ai agents like Claude Code, we need to standardize how we use AI agents to improve cost efficiency and maximize the benefits of these tools.

## Table of Contents

| Page | What it covers |
| --- | --- |
| [Working Principles](#Working-Principles) | Seven rules for everyday work with AI agents |
| [AI Context Files](#Context-Files) | The standard project structure for agent context |
| [CLAUDE.md Guide](#CLAUDE-md-Guide) | What to put in `CLAUDE.md`, and what to leave out |
| [CLAUDE.md Refactor Prompt](CLAUDE-md-Refactor-Prompt) | A prompt to fix a long, outdated, or contradictory `CLAUDE.md` |
| [Recommended Skills](#Recommended-Skills) | Skills worth installing |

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

## CLAUDE.md Guide

`CLAUDE.md` is the map of the project for your agent. It is loaded in every session, so every line uses context, even when it is not relevant to the task.

#### Rules

1. **Keep it short.** Stay under 200 lines, shorter is better.
2. **Write only what the agent can't find in the project files.** Leave out anything it can read from the code, config files, or folder structure.
3. **Use [progressive disclosure](https://www.aihero.dev/a-complete-guide-to-agents-md#use-progressive-disclosure).** Keep only the rules that apply to every task in `CLAUDE.md`. Move the rest to separate files and link to them, so the agent reads them only when needed.
4. **Keep one source of truth.** Write each rule in one place only. Rules that contradict other `.md` or project files fill the context window and make the agent's output inconsistent.

#### What goes where

| Keep in `CLAUDE.md` | Move to a linked file | Leave out |
| --- | --- | --- |
| One-sentence project description | Coding conventions per language or area | Folder listings and dependency lists |
| Non-standard build, test, or run commands | Testing, API, and database guidelines | Generic advice such as "write clean code" |
| Constraints and gotchas that affect every task | Deployment and release steps | Rules already enforced by a linter or formatter |

#### Example link

```markdown
When writing or changing tests, read [docs/agents/testing.md](docs/agents/testing.md).
```

#### Fixing an existing file

Use this prompt when your `CLAUDE.md` is too long, outdated, or contradictory. Commit your current files first, then run it from the project root in a new session.
```text
Refactor this project's CLAUDE.md to follow progressive disclosure: the root
file holds only what every task needs, and links to everything else.

Step 1 - Analyze. Do not edit any file yet.
- Read CLAUDE.md, every nested CLAUDE.md, and every file they reference.
- Detect the tech stack, commands, and conventions from the project files.
  Do not assume a language, framework, or package manager.
- Assign every existing instruction to exactly one group:
  - ROOT: needed for every task and not discoverable from the project files.
  - MOVE: needed only for some tasks. Name the topic it belongs to.
  - DELETE: duplicated, outdated, vague, discoverable from the project files,
    already enforced by tooling, or something you would do by default.
  - CONFLICT: contradicts another instruction or the actual project files.

Step 2 - Report, then wait for my approval.
- Show each instruction with its group and a short reason.
- For each CONFLICT, quote both sides with their file paths and ask me which
  one is correct. Do not choose for me.
- Show the proposed file structure.

Step 3 - Apply after I approve.
- Rewrite CLAUDE.md with a one-sentence project description, non-standard
  commands, rules for every task, and links. Stay well under 200 lines.
- Create one file per topic in docs/agents/, or in the project's existing docs
  folder. Create only the topics this project needs.
- Write each link as a plain Markdown link that says when to read the file, for
  example: "When changing the API, read [docs/agents/api.md](docs/agents/api.md)."
  Do not use @ imports, because they load the file in every session.
- Preserve the meaning of every rule you keep. Do not invent new rules.

Step 4 - Verify and report.
- Every original instruction is kept, moved, or deleted with my approval.
- Every link resolves, every listed command exists in the project, and no rule
  appears in more than one file.
- Show the line count of CLAUDE.md before and after.
```

## Recomended Skills

| No | Skill | Function |
| --- | --- | --- |
| 1 | [Matt Pocock Skills](https://github.com/mattpocock/skills), especially [grill-me](https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me) | A set of engineering skills covering work such as TDD, debugging, and code review. `grill-me` interviews you about a plan or design to sharpen it before you build. |
| 2 | [frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic's skill for building or reshaping UI with a deliberate visual direction, typography, and layout instead of templated defaults. |
| 3 | [antislop](https://github.com/miqdadbadjuber/anti-slop) | Rules that filter generic AI-generated patterns out of UI designs, text, and code. |
