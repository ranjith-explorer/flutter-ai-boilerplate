## Summary

<!-- What does this PR do? Link to issue if applicable. -->

## Type of Change

- [ ] Bug fix
- [ ] New feature
- [ ] Refactoring (no functional change)
- [ ] Tests only
- [ ] Docs / config

## Flutter Review Checklist

- [ ] `/flutter-review` passed (no CRITICAL or HIGH issues)
- [ ] `/security-audit` run if touching auth, storage, or Firestore rules
- [ ] All monetary values stored as `int` in paise (₹1 = 100) — no `double` for money
- [ ] Domain layer has zero Flutter/Firebase imports
- [ ] New UseCases have unit tests
- [ ] New widgets have widget tests with `ProviderScope`
- [ ] No hardcoded secrets, API keys, or PII logging

## Testing

- [ ] Unit tests pass (`flutter test`)
- [ ] Widget tests pass
- [ ] Manually tested on Android / iOS / Web (as applicable)

## Screenshots (if UI change)

<!-- Before / After screenshots or screen recording -->
