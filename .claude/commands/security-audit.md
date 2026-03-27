---
description: Run a Flutter/Firebase security audit using the security-review skill and security-reviewer agent
---

Run a security audit on the current Flutter/Firebase codebase.

1. Load the skill at `.claude/skills/security-review/SKILL.md`.
2. Delegate to the `security-reviewer` agent at `.claude/agents/security-reviewer.md`.
3. Audit focus areas:
   - Firebase Auth integration and token handling
   - Firestore security rules (users must only access their own data)
   - `flutter_secure_storage` usage for sensitive values (not SharedPreferences)
   - All user input validation (types, ranges, null safety)
   - No hardcoded API keys, Firebase config, or credentials in `.dart` files
   - No PII (email, phone, account numbers) in logs or crash reports
   - Error messages must not expose internal data structures to the UI
   - Check `.claude/domain/skills/` for any project-specific security rules to include
4. Report: CRITICAL (block commit) → HIGH → MEDIUM → LOW.
5. For CRITICAL issues, provide a concrete remediation code snippet.
