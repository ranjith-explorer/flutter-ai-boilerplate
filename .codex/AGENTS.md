# NambaCash — Codex-Specific Agent Instructions

Supplements the root `AGENTS.md` with Codex CLI guidance.
For full project context, read `AGENTS.md` and `CLAUDE.md` in the project root.

---

## Project: NambaCash (Flutter · Riverpod · Firebase)

Personal finance advisor for IT professionals in India.
Key rule: **all monetary values in paise (int), never double.**

---

## Codex Multi-Agent Roles

| Role | Config | Purpose |
|---|---|---|
| `flutter-explorer` | `agents/flutter-explorer.toml` | Read-only codebase exploration — widget trees, provider graphs, arch violations |
| `flutter-reviewer` | `agents/flutter-reviewer.toml` | Flutter/Dart code quality — Riverpod, clean arch, performance |
| `security-reviewer` | `agents/security-reviewer.toml` | Fintech security — Firestore rules, auth, encrypted storage, input validation |

Use `/agent` to inspect and steer child agents.

---

## MCP Servers (this project)

| Server | Purpose |
|---|---|
| `context7` | Live Flutter, Riverpod, Firebase, Dart docs |
| `sequential-thinking` | Tax regime logic, SIP/PF calculations, financial projections |
| `memory` | Persist architecture decisions across sessions |
| `playwright` | E2E testing for Flutter Web |
| `filesystem` | Project file operations |

---

## ECC Skills (cross-harness)

Available in `./everything-claude-code/skills/` and `./everything-claude-code/.agents/skills/`:

- `flutter-dart-code-review` — Flutter code quality checklist
- `security-review` — Fintech security checklist
- `tdd-workflow` — Test-first for financial logic
- `architecture-decision-records` — Document key decisions

---

## Security (Codex — no hooks, instruction-based)

1. Never hardcode Firebase config, API tokens, or credentials in Dart files
2. Validate all monetary inputs: non-negative integer paise, reasonable upper bound
3. Firestore rules must restrict data to the document owner
4. Use flutter_secure_storage for sensitive local values — never SharedPreferences
5. Run `flutter analyze` and `dart pub outdated` before every commit
6. Review `git diff` before push — check for accidentally staged secrets

---

## Key Differences from Claude Code

| Feature | Claude Code | Codex CLI |
|---|---|---|
| Project context | CLAUDE.md (full) | AGENTS.md + .codex/AGENTS.md |
| Skills | Loaded via ECC plugin | ./everything-claude-code/.agents/skills/ |
| Commands | /flutter-review, /security-audit, /new-feature | Instruction-based |
| Hooks | Auto via ECC plugin | Not supported — use instructions |
| Agents | ECC plugin (28 agents) | .codex/agents/*.toml roles |
| MCPs | .claude/settings.json | .codex/config.toml |
