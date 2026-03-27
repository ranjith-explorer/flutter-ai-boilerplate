# Flutter AI Boilerplate — Architecture & Visual Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│               FLUTTER AI BOILERPLATE — HOW IT WORKS                     │
└─────────────────────────────────────────────────────────────────────────┘


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 1. TEMPLATE USAGE — FROM BOILERPLATE TO YOUR PROJECT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

   GitHub: flutter-ai-boilerplate
          │
          │  Click "Use this template" (or git clone)
          ▼
   my-flutter-app/
          │
          ├─ Step 1: Replace placeholders ──────────► CLAUDE.md
          │          [PROJECT_NAME]                   AGENTS.md
          │          [PROJECT_DESCRIPTION]            .claude/team/flutter-team-config.json
          │          [TARGET_USERS]
          │
          ├─ Step 2: Add your domain ───────────────► .claude/domain/skills/<your-domain>/
          │                                            SKILL.md
          │
          ├─ Step 3: Add Flutter app code ─────────► flutter create . (or add lib/ manually)
          │          (pubspec.yaml, lib/, test/)
          │
          └─ Step 4: Start coding with AI ─────────► claude (opens Claude Code)
                                                      All agents + skills auto-loaded ✓


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 2. REPOSITORY STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  my-flutter-app/
  │
  ├── CLAUDE.md          ◄── Claude Code reads this (full project guide)
  ├── AGENTS.md          ◄── ALL AI agents read this (universal)
  ├── ARCHITECTURE.md    ◄── This file
  ├── README.md          ◄── GitHub documentation
  ├── analysis_options.yaml ◄── Dart static analysis config
  ├── pubspec.yaml       ◄── Flutter dependencies (template)
  ├── .gitignore         ◄── Protects secrets (Firebase keys, .env, keystores)
  │
  ├── lib/               ◄── Your Flutter app (add after cloning)
  │   ├── core/              Theme, constants, DI setup
  │   └── features/
  │       └── <name>/
  │           ├── domain/    Pure Dart (entities, usecases, repo interfaces)
  │           ├── data/      Firebase (Firestore repos, DTOs, mappers)
  │           └── presentation/ Flutter (screens, widgets, providers)
  │
  ├── test/              ◄── Tests (add after cloning)
  │   ├── unit/
  │   ├── widget/
  │   └── integration/
  │
  ├── .claude/           ◄── Claude Code (self-contained, no external deps)
  │   ├── agents/            9 Flutter agents
  │   ├── skills/            8 Flutter + Firebase skills
  │   ├── rules/
  │   │   ├── common/        9 universal rules
  │   │   └── dart/          4 Dart-specific rules
  │   ├── contexts/          dev.md, review.md
  │   ├── commands/          3 slash commands
  │   ├── domain/        ◄── PROJECT-SPECIFIC (replace per project)
  │   │   ├── README.md
  │   │   └── skills/
  │   │       └── <your-domain>/SKILL.md
  │   ├── team/
  │   │   └── flutter-team-config.json
  │   └── settings.json      MCPs: context7, sequential-thinking, memory, playwright
  │
  ├── .codex/            ◄── Codex CLI config
  │   ├── config.toml        MCPs + multi-agent config
  │   ├── AGENTS.md          Codex-specific instructions
  │   └── agents/            3 Flutter agent roles (TOML)
  │       ├── flutter-explorer.toml
  │       ├── flutter-reviewer.toml
  │       └── security-reviewer.toml
  │
  ├── .cursor/           ◄── Cursor IDE config (auto-loaded)
  │   ├── rules/             Flattened common + language rules
  │   ├── hooks/             Automation hooks (file edit, session, MCP)
  │   ├── skills/            Cursor-compatible skills
  │   └── hooks.json         Hook definitions
  │
  └── .github/           ◄── GitHub CI/CD
      ├── workflows/
      │   └── flutter-ci.yml
      └── pull_request_template.md


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 3. AI TOOLS — WHAT EACH READS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
  │    CLAUDE CODE       │  │     CODEX CLI        │  │     CURSOR IDE      │
  │                     │  │                     │  │                     │
  │  CLAUDE.md          │  │  AGENTS.md          │  │  .cursor/rules/     │
  │  AGENTS.md          │  │  .codex/AGENTS.md   │  │  .cursor/hooks/     │
  │  .claude/agents/    │  │  .codex/config.toml │  │  .cursor/skills/    │
  │  .claude/skills/    │  │  .codex/agents/     │  │  .cursor/hooks.json │
  │  .claude/rules/     │  │                     │  │                     │
  │  .claude/commands/  │  │  Multi-agent roles: │  │  Auto-loaded on:    │
  │  .claude/domain/    │  │  flutter-explorer   │  │  - file edit        │
  │  .claude/settings/  │  │  flutter-reviewer   │  │  - session start    │
  │                     │  │  security-reviewer  │  │  - shell exec       │
  │  Slash commands:    │  │                     │  │                     │
  │  /flutter-review    │  │  /agent <role>      │  │  Rules enforced     │
  │  /security-audit    │  │                     │  │  automatically      │
  │  /new-feature       │  │  MCPs same as       │  │                     │
  │                     │  │  Claude Code        │  │                     │
  └──────────┬──────────┘  └──────────┬──────────┘  └──────────┬──────────┘
             │                        │                        │
             └────────────────────────┴────────────────────────┘
                                      │
                              AGENTS.md + CLAUDE.md
                         (single source of truth for all tools)


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 4. AGENT ORCHESTRATION FLOW (Claude Code)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  claude (session start)
         │
         │  loads: CLAUDE.md → .claude/agents/ → .claude/skills/
         │         .claude/rules/ → .claude/domain/ → MCPs
         ▼
  ┌─────────────────────────────────────────────────────────┐
  │                  FEATURE LIFECYCLE                       │
  └─────────────────────────────────────────────────────────┘

  /new-feature user-auth
         │
         ├──► architect ──────► Design: entities, usecases, Firestore schema
         ├──► planner ────────► Break into phases + PR plan
         ├──► tdd-guide ──────► Scaffold tests FIRST (RED)
         │
         ▼  [write code]
         │
  /flutter-review
         │
         ├──► flutter-reviewer ──► Riverpod, widgets, clean arch, performance
         └──► security-reviewer ── Auth, Firestore rules, storage, inputs
                   │
                   ▼ (CRITICAL/HIGH issues)
              Fix → re-review → PASS
                   │
                   ▼
  /security-audit ─────────────► Full fintech security sweep
         │
         ▼
  git commit ──────────────────► feat(auth): add Firebase Auth integration
         │
         ▼ (after multiple features)
  code-reviewer ───────────────► Final quality gate before PR
  e2e-runner ──────────────────► Critical user flow tests
  build-error-resolver ────────► Fix Dart errors if any


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 5. SKILLS — HOW THEY LAYER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌───────────────────────────────────────────────────────┐
  │                  DOMAIN LAYER (top)                    │
  │  .claude/domain/skills/<project>/SKILL.md             │
  │  e.g. financial-domain-patterns, health-domain, etc.  │
  └───────────────────────────┬───────────────────────────┘
                              │ extends
  ┌───────────────────────────▼───────────────────────────┐
  │              FLUTTER + FIREBASE LAYER                  │
  │  flutter-dart-code-review   flutter-firebase-integr.  │
  │  firestore-patterns         api-design                 │
  └───────────────────────────┬───────────────────────────┘
                              │ extends
  ┌───────────────────────────▼───────────────────────────┐
  │                UNIVERSAL LAYER (bottom)                │
  │  tdd-workflow    security-review    blueprint          │
  │  architecture-decision-records      (common rules)    │
  └───────────────────────────────────────────────────────┘


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 6. DOMAIN PATTERN — ADAPT PER PROJECT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Generic Flutter Boilerplate          Your Project
  ────────────────────────────         ──────────────────────────────
  .claude/agents/           ─────────► (unchanged — generic Flutter)
  .claude/skills/           ─────────► (unchanged — generic Flutter)
  .claude/rules/            ─────────► (unchanged — generic Dart)
                                       +
  .claude/domain/ [REPLACE] ─────────► .claude/domain/skills/
                                         └── <your-domain>/SKILL.md

  ┌──────────────┬──────────────────────────────────────────────────┐
  │  Project     │  Domain Skill                                     │
  ├──────────────┼──────────────────────────────────────────────────┤
  │  NambaCash   │  financial-domain-patterns (SIP, PF, tax, paise) │
  │  HealthApp   │  health-domain-patterns (vitals, HIPAA, meds)    │
  │  E-Commerce  │  commerce-domain-patterns (cart, SKU, payments)  │
  │  EdTech      │  learning-domain-patterns (courses, progress)    │
  └──────────────┴──────────────────────────────────────────────────┘


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 7. MCPs — CONTEXT SOURCES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Claude Code session
         │
         ├── context7 ──────────────────► Live docs: Flutter, Riverpod,
         │                                Firebase SDK, Dart packages
         │
         ├── sequential-thinking ───────► Step-by-step reasoning for
         │                                complex business logic
         │
         ├── memory ─────────────────────► Persist architectural decisions,
         │                                 patterns across sessions
         │
         └── playwright ─────────────────► E2E browser testing for
                                           Flutter Web target


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 8. CLEAN ARCHITECTURE — HOW IT ENFORCES LAYER BOUNDARIES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────────────────────────┐
  │  PRESENTATION  (Flutter UI)                              │
  │  screens/ widgets/ providers/                            │
  │  → depends on domain only (via providers)                │
  └────────────────────────┬─────────────────────────────────┘
                           │ calls UseCases
  ┌────────────────────────▼─────────────────────────────────┐
  │  DOMAIN  (Pure Dart — ZERO Flutter/Firebase imports)     │
  │  entities/ use_cases/ repositories (interfaces)          │
  │  → no external dependencies                              │
  └────────────┬─────────────────────────┬───────────────────┘
               │ implements               │ implements
  ┌────────────▼──────────┐  ┌───────────▼───────────────────┐
  │  DATA  (Firebase)      │  │  DATA  (Local)                │
  │  FirestoreRepository  │  │  SecureStorageRepository      │
  │  DTOs / mappers       │  │  SharedPrefsRepository        │
  └────────────────────────┘  └───────────────────────────────┘

  Rules enforcement:
  → flutter-reviewer agent checks for domain layer violations
  → .claude/rules/dart/patterns.md defines layer boundaries
  → /flutter-review command runs this check on every PR
```
