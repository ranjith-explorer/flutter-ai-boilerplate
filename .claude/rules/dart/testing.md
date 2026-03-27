# Dart / Flutter Testing Rules

Extends `rules/common/testing.md` with Flutter/Dart-specific testing conventions.

## Coverage Requirements

- **Financial calculation logic: 100%** (no exceptions — tax, SIP, net worth, PF)
- **Domain UseCases: 100%**
- **Repository implementations: 90%+**
- **UI widgets: 80%+**
- **Overall project: 80%+**

## Test Types & File Naming

```
test/
  unit/
    features/<name>/domain/         # UseCase tests
    features/<name>/data/           # Repository tests
    core/calculations/              # Financial engine tests
  widget/
    features/<name>/presentation/   # Widget tests
  integration/
    features/<name>/                # Firebase integration tests
```

File naming: `<source_file>_test.dart` mirrors source structure.

## Financial Calculation Tests (Critical)

All financial calculations must test:
- Happy path
- Zero values
- Maximum allowed values
- Boundary conditions
- Indian-specific cases (PF 12% of basic, tax slabs, standard deduction)

```dart
// Example: tax calculation test
group('TaxCalculator', () {
  test('new regime: no tax below ₹3L threshold', () {
    final result = TaxCalculator.calculateNewRegime(incomePaise: 300000 * 100);
    expect(result.taxPaise, equals(0));
  });

  test('paise input: never accepts double', () {
    expect(() => TaxCalculator.calculateNewRegime(incomePaise: -1),
        throwsA(isA<ValidationException>()));
  });
});
```

## Widget Tests

- Use `WidgetTester` from `flutter_test`
- Mock all providers with `ProviderScope` overrides
- Test loading, error, and success states separately
- Use `find.byType`, `find.byKey` — avoid `find.text` for dynamic content

```dart
testWidgets('shows loading indicator while fetching income', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        salaryIncomeProvider.overrideWith(() => MockSalaryIncomeNotifier()),
      ],
      child: const IncomeScreen(),
    ),
  );
  expect(find.byType(CircularProgressIndicator), findsOneWidget);
});
```

## Riverpod Provider Testing

- Always use `ProviderContainer` for unit testing providers
- Override Firebase dependencies with mocks
- Test `AsyncValue` states: `.loading`, `.data`, `.error`

```dart
test('salary income provider returns data', () async {
  final container = ProviderContainer(
    overrides: [salaryRepositoryProvider.overrideWith((ref) => MockSalaryRepository())],
  );
  addTearDown(container.dispose);

  final result = await container.read(salaryIncomeProvider.future);
  expect(result, isA<SalaryIncome>());
});
```

## Mocking Firebase

- Use `fake_cloud_firestore` for Firestore unit tests
- Use `firebase_auth_mocks` for Auth tests
- Never hit real Firebase in unit or widget tests
- Integration tests CAN use real Firebase (use a test project, not production)

## TDD Workflow (Flutter)

1. Write test → run `flutter test path/to/test_file.dart` → confirm RED
2. Write minimal Dart implementation → confirm GREEN
3. Refactor → confirm still GREEN
4. Run `flutter analyze` → zero warnings

```bash
# Run all tests with coverage
flutter test --coverage

# View coverage report
genhtml coverage/lcov.info -o coverage/html
```
