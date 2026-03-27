# test/

```
test/
├── unit/
│   └── features/<feature>/
│       ├── domain/          UseCase tests (pure logic, no mocks needed usually)
│       └── data/            Repository tests with mocked datasources
│
├── widget/
│   └── features/<feature>/  Widget tests with ProviderScope overrides
│
└── integration/             End-to-end flows against Firebase emulator
```

**Running tests:**

```bash
# All unit + widget tests
flutter test

# With coverage
flutter test --coverage
genhtml coverage/lcov.info -o coverage/html

# Integration tests (requires emulator or device)
flutter test integration_test/

# Single feature
flutter test test/unit/features/auth/
```

**Coverage target:** 100% for domain layer (use_cases, entities). 80%+ for data layer.
