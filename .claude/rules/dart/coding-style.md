# Dart / Flutter Coding Style

Extends `rules/common/coding-style.md` with Flutter/Dart-specific conventions.

## Money & Financial Values (CRITICAL)

- **ALWAYS** store monetary values as `int` in paise (₹1 = 100 paise). NEVER use `double` for money.
- **NEVER** use floating-point arithmetic for financial calculations.
- Display layer only converts paise → rupees for rendering: `(paise / 100).toStringAsFixed(2)`
- Validate monetary inputs: non-negative, reasonable upper bound (e.g., < 10,00,00,000 paise = ₹1 crore)

```dart
// ✅ Correct
final int salaryPaise = 500000; // ₹5,000

// ❌ Wrong
final double salaryRupees = 5000.0;
```

## Null Safety

- Enable sound null safety (`// @dart=2.12` is the minimum; use latest stable)
- Avoid the `!` bang operator — handle null explicitly
- Prefer `?.` and `??` over `!`
- Use `late` only when initialization is guaranteed before first use

```dart
// ✅ Correct
final name = user?.displayName ?? 'Guest';

// ❌ Wrong
final name = user!.displayName;
```

## Immutability (CRITICAL)

- All data models use `freezed` package with `@freezed` annotation
- State classes must be immutable — no mutable fields in domain entities
- Use `copyWith` for updates, never mutate existing objects
- Mark constructor params as `required` when they have no default

```dart
// ✅ Correct
@freezed
class SalaryIncome with _$SalaryIncome {
  const factory SalaryIncome({
    required int monthlyTakeHomePaise,
    required int pfContributionPaise,
    @Default(0) int variablePayPaise,
  }) = _SalaryIncome;
}
```

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Files | snake_case | `salary_income_provider.dart` |
| Classes | PascalCase | `SalaryIncomeNotifier` |
| Variables/functions | camelCase | `monthlyTakeHome` |
| Constants | lowerCamelCase | `const maxSalaryPaise` |
| Private | leading `_` | `_calculateTax()` |
| Enums | PascalCase + values lowerCamelCase | `TaxRegime.oldRegime` |

## File Organization

- Max 300 lines per file; split by responsibility
- One public class/widget per file
- Feature-first folder structure: `lib/features/<name>/domain|data|presentation`
- Test files mirror source: `test/features/<name>/...`

## Flutter Widget Rules

- Extract widgets > 50 lines into named classes or functions
- Use `const` constructors wherever possible
- Never put business logic in `build()` — use providers/use cases
- All stateful widgets: call `dispose()` for controllers, streams, subscriptions
- Always check `context.mounted` before using context after an `await`

```dart
// ✅ Correct
Future<void> _submit() async {
  await _useCase.execute();
  if (!context.mounted) return;
  Navigator.of(context).pop();
}
```

## Riverpod Conventions

- `AsyncNotifierProvider` for async state with loading/error/data
- `NotifierProvider` for synchronous state
- `Provider` for computed/derived values only
- `family` modifier for parameterized providers
- Never call `ref.read` inside `build()` — use `ref.watch`
- All providers declared in a dedicated `<feature>_providers.dart` file

```dart
// ✅ Correct
@riverpod
class SalaryIncomeNotifier extends _$SalaryIncomeNotifier {
  @override
  FutureOr<SalaryIncome?> build() => ref.watch(salaryRepositoryProvider).getCurrentIncome();
}
```

## Error Handling

- All async operations return `AsyncValue<T>` or handle errors explicitly
- Never silently catch exceptions — log with context, rethrow or show user message
- Use sealed classes or `Result<T, E>` for explicit error paths in domain layer
- UI must handle `AsyncValue.loading`, `AsyncValue.error`, `AsyncValue.data` states
