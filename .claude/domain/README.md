# .claude/domain/

This folder contains **project-specific** skills, rules, and context.

## When Using This as a Boilerplate

Replace this folder's contents with your own domain skills:

```
.claude/domain/
  skills/
    <your-domain-skill>/
      SKILL.md
  rules/
    <domain-specific-rules>.md   (optional)
```

## How Domain Skills Are Used

- `/flutter-review` and `/security-audit` commands automatically check this folder
- The `architect` and `planner` agents reference domain skills when designing features
- Add a reference to your domain skill in `CLAUDE.md` under "Domain-Specific Context"

## Current Project: NambaCash (Finance)

```
skills/
  financial-domain-patterns/   # SIP, PF, tax (old/new regime), net worth, health score
```

Key domain rules for this project:
- All monetary values stored as `int` in paise (₹1 = 100 paise) — never `double`
- Separate guaranteed vs non-guaranteed income
- PF is treated as a long-term asset, not just a deduction
- Tax calculations support both old and new regime (India FY 2024-25+)
