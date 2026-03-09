# CLAUDE.md — AI Assistant Guide for Nintex-Migration

> **Last updated:** 2026-03-09
> **Repository state:** Initial / bootstrapping phase

---

## Project Overview

**Nintex-Migration** is a repository dedicated to migrating workflows, forms, and automation processes built on the [Nintex](https://www.nintex.com/) platform. The goal is to extract, transform, and re-deploy Nintex-based business automation into a target system (to be defined as development progresses).

As of this writing the repository is in its **bootstrapping phase** — only a `README.md` exists. All architectural decisions, tooling choices, and source structure are yet to be established.

---

## Repository Structure

```
Nintex-Migration/
├── CLAUDE.md          # This file — AI assistant guide
└── README.md          # Project introduction
```

When the project matures, the expected top-level structure is:

```
Nintex-Migration/
├── CLAUDE.md
├── README.md
├── docs/              # Architecture decisions, migration guides
├── src/               # Source code
├── tests/             # Test suites
├── scripts/           # Utility / one-off migration scripts
├── config/            # Environment and tool configuration
├── .github/
│   └── workflows/     # CI/CD pipeline definitions
└── .env.example       # Required environment variables template
```

---

## Development Workflow

### Branching Strategy

| Branch pattern | Purpose |
|---|---|
| `master` | Stable, reviewed code |
| `claude/<task-id>` | AI-generated work (auto-created per session) |
| `feature/<name>` | Human-driven feature branches |
| `fix/<name>` | Bug-fix branches |

**Current active branch:** `claude/claude-md-mmiynry9im1ztlf7-7P5FY`

### Git Conventions

- **Commit messages:** Use the imperative mood and be specific.
  Good: `Add Nintex workflow XML parser`
  Bad: `updated stuff`
- **Branch names** for AI sessions must start with `claude/` and end with the session ID, e.g. `claude/claude-md-<session-id>`.
- **Never force-push** to `master`.
- **Always** use `git push -u origin <branch-name>` when pushing a new branch.
- Prefer small, focused commits over large monolithic ones.

### Git Push Protocol

1. Use `git push -u origin <branch-name>`.
2. If the push fails due to a network error, retry up to **4 times** with exponential back-off: wait 2 s, 4 s, 8 s, 16 s between attempts.
3. Do **not** retry on 403 / authentication errors — check the branch name and credentials instead.

---

## Coding Conventions

Because no language or framework has been chosen yet, these are the baseline standards to adopt once the stack is decided:

### General

- Prefer explicit over implicit — name things clearly.
- Keep functions/methods small and single-purpose.
- Write code for the next developer (human or AI) who will read it.
- Delete dead code rather than commenting it out.
- Do not add error handling, fallbacks, or validation for scenarios that cannot realistically happen.

### Naming

| Element | Convention |
|---|---|
| Files | `kebab-case` |
| Classes | `PascalCase` |
| Functions / variables | `camelCase` (JS/TS) or `snake_case` (Python) |
| Constants | `UPPER_SNAKE_CASE` |
| Test files | `<subject>.test.<ext>` or `test_<subject>.<ext>` |

### Configuration & Secrets

- **Never commit secrets.** Use `.env` files locally and environment variables in CI.
- Always provide a `.env.example` that lists required keys with placeholder values.
- All configurable values (API URLs, thresholds, credentials) belong in environment variables, not hardcoded in source.

---

## Testing

No test infrastructure is set up yet. When tests are added:

- Tests live in a top-level `tests/` directory mirroring `src/`.
- Every new feature or bug fix must include a corresponding test.
- Run tests before committing; CI must be green before merging.
- Document the test command here once it is established (e.g., `npm test`, `pytest`, `cargo test`).

---

## CI/CD

No pipelines exist yet. When GitHub Actions workflows are added, place them under `.github/workflows/`. Typical expected jobs:

- `lint` — Static analysis and formatting checks
- `test` — Full test suite
- `build` — Compile / bundle artefacts
- `deploy` — (Gated on `master`) Deploy to target environment

---

## Key Domains (Nintex Context)

When building out the migration tooling, expect to work with these Nintex concepts:

| Concept | Notes |
|---|---|
| **Workflow definitions** | Usually exported as XML or JSON packages (`.nwp` files) |
| **Forms** | Nintex Forms exported as XML — map to target UI components |
| **Actions / Activities** | Nintex-specific steps that need re-mapping to equivalent target steps |
| **Variables** | Workflow-scoped variables — preserve types and default values |
| **Connectors / Integrations** | Third-party connections configured in Nintex that must be re-wired |
| **Permissions** | Nintex workflow permissions tied to SharePoint groups or AD roles |

Migration tasks typically fall into three phases:

1. **Extract** — Pull workflow and form definitions from the source Nintex environment via API or export files.
2. **Transform** — Parse and map Nintex constructs to the target platform's equivalents.
3. **Load / Deploy** — Push transformed definitions to the target system and validate execution.

---

## Working with AI Assistants (Claude)

### What Claude should do

- Read existing files before modifying them.
- Prefer editing existing files over creating new ones.
- Keep changes minimal and scoped to what was requested.
- Commit work on the designated `claude/` branch and push when complete.
- Ask for clarification rather than guessing at unstated requirements.

### What Claude should avoid

- Pushing to `master` without explicit instruction.
- Adding unnecessary abstractions, helpers, or boilerplate "for future use".
- Adding comments that restate what the code clearly shows.
- Introducing external dependencies without checking existing alternatives first.
- Force-pushing or rewriting shared history.

### Session branch mapping

Each Claude session is assigned a unique branch (`claude/<task-id>`). All work for that session must stay on that branch until reviewed and merged by a human maintainer.

---

## Contacts & Resources

- **Repository owner:** asijitgiri
- **Remote origin:** `http://local_proxy@127.0.0.1:41433/git/asijitgiri/Nintex-Migration`
- Nintex developer documentation: https://help.nintex.com/
- Nintex REST API reference: https://help.nintex.com/en-US/sdks/

---

*This file should be kept up to date as the project evolves. Update it whenever the stack, structure, or conventions change.*
