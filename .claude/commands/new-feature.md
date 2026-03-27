---
description: Scaffold and plan a new Flutter feature using clean architecture, TDD, and the blueprint skill
---

Plan and scaffold a new Flutter feature end-to-end.

Arguments: $ARGUMENTS (feature name, e.g. "user profile" or "expense tracker")

Steps:
1. Use the `architect` agent (`.claude/agents/architect.md`) to design the feature:
   - Domain entities and value objects
   - UseCase interfaces
   - Repository interface
   - Riverpod provider design
   - Firestore document structure (if backend-connected)
2. Check `.claude/domain/skills/` for domain-specific patterns that apply to this feature.
3. Use the `planner` agent (`.claude/agents/planner.md`) to break into implementation phases.
4. Load the `blueprint` skill (`.claude/skills/blueprint/SKILL.md`) for the multi-PR plan.
5. Load the `tdd-workflow` skill (`.claude/skills/tdd-workflow/SKILL.md`) and generate test scaffolding first.
6. Create folder structure under `lib/features/<feature-name>/`:
   - `domain/` — entity, use_case.dart, repository interface
   - `data/` — firestore_repository.dart, dto.dart
   - `presentation/` — screen.dart, providers.dart
7. Create corresponding test files under `test/features/<feature-name>/`.
8. All placeholder files include TODO stubs with expected signatures.
