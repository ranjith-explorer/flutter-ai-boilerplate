# CLAUDE.md — Flutter Project Boilerplate

> **Template:** Replace `[PROJECT_NAME]`, `[PROJECT_DESCRIPTION]`, and `[TARGET_USERS]` when starting a new project.
> **Cross-agent:** See `AGENTS.md` for universal instructions compatible with Codex, Gemini, Cursor, Kiro, etc.

---

## Project: [PROJECT_NAME]

[PROJECT_DESCRIPTION]

**Target users:** [TARGET_USERS]

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter (iOS, Android, Web) |
| State Management | Riverpod |
| Backend | Firebase (Auth, Firestore, Cloud Functions) |
| Local Storage | flutter_secure_storage (encrypted) |
| Testing | flutter_test, mockito, integration_test |
| Code Generation | freezed, riverpod_generator, build_runner |

---

## Project Structure

```
lib/
  core/                  # Theme, constants, shared utilities, DI setup
  features/
    <feature>/
      domain/            # Entities, UseCases, Repository interfaces (pure Dart)
      data/              # FirestoreRepository implementations, DTOs, mappers
      presentation/      # Screens, Widgets, Riverpod Providers
  shared/
    domain/              # Cross-feature entities and interfaces
    presentation/        # Shared widgets, design system components

test/
  unit/features/<name>/
  widget/features/<name>/
  integration/
```

---

## Development Principles

1. **Clean Architecture** — `domain` has zero Flutter/Firebase imports. Period.
2. **Test-First** — Write tests before implementation. 80%+ coverage minimum.
3. **Security-First** — Encrypted local storage. Firestore rules locked to owner. No secrets in code.
4. **Immutability** — `freezed` for all data models. Never mutate state directly.
5. **Offline-First** — Firestore offline persistence enabled. Handle loading/error/empty states.
6. **Privacy-First** — No PII in logs. Minimum data collection.

---

## Agents — When to Use

All agents are in `.claude/agents/`. Claude Code loads them automatically.

| Agent | When |
|---|---|
| `architect` | Before any major feature — system design, module boundaries |
| `planner` | Break down complex features into phases |
| `flutter-reviewer` | After writing any Flutter/Dart code |
| `security-reviewer` | Auth, Firestore rules, local storage, sensitive data |
| `tdd-guide` | Before implementing any business logic |
| `code-reviewer` | Before merge — general quality pass |
| `database-reviewer` | Firestore document design, query optimization |
| `e2e-runner` | Critical user flows |
| `build-error-resolver` | Dart analysis errors, dependency conflicts |

---

## Skills Reference

All skills are in `.claude/skills/`. Domain-specific skills in `.claude/domain/skills/`.

| Skill | Purpose |
|---|---|
| `flutter-dart-code-review` | Flutter/Dart code quality checklist |
| `security-review` | Security audit checklist |
| `tdd-workflow` | Test-driven development enforcement |
| `architecture-decision-records` | Document key decisions |
| `blueprint` | Plan large multi-PR features |
| `api-design` | REST/Cloud Function API design |
| `flutter-firebase-integration` | Firebase Auth, Firestore, Cloud Functions patterns |
| `firestore-patterns` | Firestore document design, security rules, offline sync |

---

## Rules

| Location | Covers |
|---|---|
| `.claude/rules/common/` | Universal: coding style, testing, security, git, patterns |
| `.claude/rules/dart/` | Dart-specific: coding-style, security, testing, patterns |

---

## Security Checklist (Every Commit)

- [ ] No hardcoded Firebase keys, API tokens, or credentials
- [ ] All user inputs validated
- [ ] Sensitive local values use `flutter_secure_storage`
- [ ] Firestore rules: users read/write only their own data
- [ ] No PII in logs or crash reports
- [ ] `flutter analyze` passes with zero warnings

---

## Testing Requirements

- **Minimum: 80%** overall coverage
- **100%** for all business logic / calculation functions
- Unit tests: domain layer (UseCases, entities, calculations)
- Widget tests: all screens and key interactive widgets
- Integration tests: Firebase Auth flow, critical Firestore operations

---

## Git Conventions

```
<type>(<scope>): <description>
```

Types: `feat` `fix` `refactor` `docs` `test` `chore` `perf`

---

## MCP Servers

Configured in `.claude/settings.json`:

| MCP | Purpose |
|---|---|
| `context7` | Live Flutter, Riverpod, Firebase, Dart docs |
| `sequential-thinking` | Complex business logic reasoning |
| `memory` | Persist architecture decisions across sessions |
| `playwright` | E2E testing for Flutter Web |

---

## Domain-Specific Context

> **Project-specific skills, entities, and rules live in `.claude/domain/`.**
> Replace this section and the domain folder contents when using as a new project template.

Current domain skills (`.claude/domain/skills/`):
- `financial-domain-patterns` — SIP, PF, tax calculations, financial health score
