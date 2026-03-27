# Flutter AI Boilerplate

A production-ready Flutter project template with a fully configured AI coding assistant setup — Claude Code, Codex CLI, and Cursor IDE all pre-wired and ready to go.

## What's Inside

```
.claude/
  agents/        9 Flutter-relevant AI agents (flutter-reviewer, architect, security-reviewer...)
  skills/        8 Flutter + Firebase skills (flutter-dart-code-review, tdd-workflow, firestore-patterns...)
  rules/
    common/      9 universal coding rules (style, testing, security, git, patterns...)
    dart/        4 custom Dart rules (coding-style, security, testing, patterns)
  contexts/      dev.md, review.md — context-switching for Claude Code
  commands/      /flutter-review, /security-audit, /new-feature slash commands
  domain/        ← Replace with your project's domain-specific skills
  settings.json  MCPs: context7, sequential-thinking, memory, playwright

.codex/          Codex CLI config with 3 Flutter agent roles + MCPs
.cursor/         Cursor IDE rules, hooks, skills, opencode integration

CLAUDE.md        Full project guide for Claude Code
AGENTS.md        Universal cross-agent instructions (Claude, Codex, Gemini, Kiro, Cursor)
```

## Slash Commands (Claude Code)

| Command | What it does |
|---|---|
| `/flutter-review` | Full Flutter/Dart code review + security check on changed files |
| `/security-audit` | Fintech/production-grade security audit |
| `/new-feature <name>` | Scaffold + TDD plan for a new feature module |

## Using This as a Template

### 1. Use this template (GitHub button) or clone

```bash
git clone https://github.com/YOUR_USERNAME/flutter-ai-boilerplate.git my-app
cd my-app
```

### 2. Replace placeholders in CLAUDE.md, AGENTS.md, and team config

```
[PROJECT_NAME]        → Your app name
[PROJECT_DESCRIPTION] → One-line description
[TARGET_USERS]        → Who will use this app
```

Files to update:
- `CLAUDE.md` — main Claude Code guide
- `AGENTS.md` — universal cross-agent instructions
- `.claude/team/flutter-team-config.json` — team/project metadata
- `pubspec.yaml` — `name` and `description` fields

### 3. Add your domain skills

Replace `.claude/domain/skills/` with your project-specific skills:

```
.claude/domain/
  README.md                    ← Update with your domain rules
  skills/
    your-domain-patterns/
      SKILL.md                 ← Your domain calculation/business logic patterns
```

### 4. Update .claude/domain/README.md

Describe your domain rules — e.g., monetary conventions, business logic constraints, regulatory requirements.

### 5. Start building

```bash
# Claude Code loads all agents, skills, rules, MCPs automatically
claude

# Then use slash commands:
# /new-feature user-auth
# /flutter-review
# /security-audit
```

## AI Stack

| Tool | Config | What it does |
|---|---|---|
| Claude Code | `CLAUDE.md` + `.claude/` | Primary AI coding assistant with 9 agents + 8 skills |
| Codex CLI | `.codex/` | OpenAI Codex with 3 Flutter agent roles |
| Cursor | `.cursor/` | AI-native IDE with auto-loaded rules + hooks |
| context7 MCP | `.claude/settings.json` | Live Flutter/Firebase/Dart docs |
| sequential-thinking MCP | `.claude/settings.json` | Complex reasoning chains |
| memory MCP | `.claude/settings.json` | Cross-session architectural memory |

## Tech Stack Assumptions

- **Frontend:** Flutter (iOS, Android, Web)
- **State Management:** Riverpod
- **Backend:** Firebase (Auth, Firestore, Cloud Functions)
- **Local Storage:** flutter_secure_storage
- **Testing:** flutter_test, mockito, integration_test
- **Code Gen:** freezed, riverpod_generator

> The rules, agents, and skills are written for this stack. If you use a different backend or state management, update `.claude/rules/dart/` and the relevant skills accordingly.

## Agents Reference

| Agent | When to use |
|---|---|
| `architect` | System design, module structure, Firebase integration |
| `planner` | Break down complex features into phases |
| `flutter-reviewer` | After writing any Flutter/Dart code |
| `security-reviewer` | Auth, Firestore rules, local storage, sensitive data |
| `tdd-guide` | Before implementing business logic |
| `code-reviewer` | General quality pass before merge |
| `database-reviewer` | Firestore schema and query optimization |
| `e2e-runner` | Critical user flow testing |
| `build-error-resolver` | Dart errors, pub dependency conflicts |

## License

MIT
