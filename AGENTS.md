# AGENTS.md — Flutter Project Boilerplate

Universal agent instructions for all AI coding agents (Claude Code, Codex, Gemini, Cursor, Kiro, etc.).

> **Claude Code users:** See `CLAUDE.md` for the full project guide with agent orchestration, skills, and MCP details.

---

## Project: [PROJECT_NAME]

[PROJECT_DESCRIPTION]
**Stack:** Flutter · Riverpod · Firebase/Firestore · flutter_secure_storage

---

## Core Principles

1. **Clean Architecture** — `domain` layer: zero Flutter/Firebase imports. Pure Dart only.
2. **Test-First** — 80%+ coverage. Business/calculation logic: 100%.
3. **Security-First** — Firestore rules lock data to owner. Encrypted local storage. No secrets in code.
4. **Immutability** — `freezed` for all models. Never mutate state.
5. **Offline-First** — Firestore offline persistence. UI handles loading/error/empty.

---

## Project Structure

```
lib/features/<name>/
  domain/        # Entities, UseCases, Repository interfaces (pure Dart)
  data/          # FirestoreRepository implementations, DTOs
  presentation/  # Screens, Widgets, Riverpod Providers
```

---

## Security Checklist (Before Every Commit)

- [ ] No hardcoded Firebase keys or credentials in `.dart` files
- [ ] All user inputs validated
- [ ] Sensitive local values use `flutter_secure_storage` (not SharedPreferences)
- [ ] Firestore rules: users read/write only their own documents
- [ ] No PII in logs, crash reports, or error messages
- [ ] `flutter analyze` passes with zero warnings

---

## Testing Requirements

- 80%+ overall coverage; 100% for business logic
- Unit tests: all UseCases, calculations, domain entities
- Widget tests: all screens, key widgets
- Integration tests: Firebase Auth, critical Firestore ops

---

## Git Conventions

```
<type>(<scope>): <description>
```
Types: `feat` `fix` `refactor` `docs` `test` `chore` `perf`

---

## Available Agents

Agent files: `.claude/agents/`

| Agent | Purpose |
|---|---|
| `architect` | System design, module boundaries, Firebase integration |
| `planner` | Break features into phased implementation |
| `flutter-reviewer` | Flutter/Dart code quality, Riverpod patterns, performance |
| `security-reviewer` | Auth flows, Firestore rules, local storage, input validation |
| `tdd-guide` | Test-driven development — write tests first |
| `code-reviewer` | General code quality before merge |
| `database-reviewer` | Firestore document design, query optimization |
| `e2e-runner` | End-to-end testing for critical user flows |
| `build-error-resolver` | Dart analysis errors, pub dependency conflicts |

---

## Available Skills

Skill files: `.claude/skills/` and `.claude/domain/skills/`

| Skill | Type | Purpose |
|---|---|---|
| `flutter-dart-code-review` | Generic | Flutter/Dart review checklist |
| `security-review` | Generic | Security audit checklist |
| `tdd-workflow` | Generic | TDD enforcement |
| `architecture-decision-records` | Generic | Document architectural decisions |
| `blueprint` | Generic | Plan multi-PR features |
| `api-design` | Generic | REST/Cloud Function API design |
| `flutter-firebase-integration` | Flutter+Firebase | Auth, Firestore, Cloud Functions in Flutter |
| `firestore-patterns` | Flutter+Firebase | Firestore document design, security rules |
| *(domain skills)* | Project-specific | See `.claude/domain/skills/` |

---

## Slash Commands

| Command | Purpose |
|---|---|
| `/flutter-review` | Run Flutter code review + security check on changed files |
| `/security-audit` | Run security audit for current project |
| `/new-feature [name]` | Scaffold + TDD plan for a new feature module |

---

## Agent-Specific Notes

### Claude Code
Full guide in `CLAUDE.md`. All agents auto-loaded from `.claude/agents/`.
MCPs: `context7`, `sequential-thinking`, `memory`, `playwright` — see `.claude/settings.json`.

### Codex CLI
See `.codex/AGENTS.md` for Codex-specific instructions and MCP config.
Multi-agent roles: `flutter-explorer`, `flutter-reviewer`, `security-reviewer` (`.codex/agents/`).

### Cursor
Rules auto-loaded from `.cursor/rules/`. Skills in `.cursor/skills/`.

### Other Agents (Kiro, Gemini, etc.)
Read `CLAUDE.md` for full project context. Use `.claude/agents/` and `.claude/skills/` as reference.

---

## Domain Context

> Project-specific skills and domain rules are in `.claude/domain/`.
> Replace these when using this as a template for a new project.
