---
description: Run a full Flutter/Dart code review using the flutter-dart-code-review skill and flutter-reviewer agent
---

Run a full code review on the recently changed Flutter/Dart files.

1. Identify all modified `.dart` files in the current working tree.
2. Load the skill at `.claude/skills/flutter-dart-code-review/SKILL.md`.
3. Delegate to the `flutter-reviewer` agent at `.claude/agents/flutter-reviewer.md`.
4. After Flutter review, run the `security-reviewer` agent if any changed files touch:
   authentication, local storage, Firebase queries, or sensitive data models.
5. Check `.claude/domain/skills/` for any domain-specific review rules to apply.
6. Report findings grouped by severity: CRITICAL → HIGH → MEDIUM → LOW.
7. For CRITICAL or HIGH issues, provide the exact file path, line reference, and a concrete fix.
