# Dart / Flutter Architecture Patterns

Extends `rules/common/patterns.md` for NambaCash's Flutter + Firebase + Riverpod stack.

## Clean Architecture Layers

```
Presentation  →  Domain  ←  Data
(Flutter UI)    (Dart only)  (Firebase)
```

**Domain layer rules (STRICT):**
- Zero Flutter imports (`package:flutter/*`)
- Zero Firebase imports (`package:firebase_*`)
- Only pure Dart: entities, use cases, repository interfaces, value objects
- All financial business logic lives here

**Data layer rules:**
- Implements repository interfaces from domain
- All Firestore/Firebase calls isolated here
- Maps Firestore documents ↔ domain entities
- Handles network errors, converts to domain exceptions

**Presentation layer rules:**
- No business logic — delegates to UseCases via Riverpod providers
- Handles only UI state (loading/error/empty/success)
- All providers call UseCases, never repositories directly

## Feature Module Structure

```
lib/features/<name>/
  domain/
    entities/           # Pure Dart data classes (freezed)
    repositories/       # Abstract interfaces
    use_cases/          # Single-responsibility business operations
    value_objects/      # Validated primitives (e.g., PaiseAmount)
  data/
    models/             # Firestore document DTOs
    repositories/       # Firestore implementations
    mappers/            # Domain entity ↔ Firestore model conversion
  presentation/
    screens/            # Top-level screen widgets
    widgets/            # Reusable UI components
    providers/          # Riverpod providers (connect UI to domain)
```

## Value Object Pattern (Financial)

Wrap raw `int` paise values in domain value objects for type safety:

```dart
@freezed
class PaiseAmount with _$PaiseAmount {
  const PaiseAmount._();
  const factory PaiseAmount(int value) = _PaiseAmount;

  factory PaiseAmount.fromRupees(num rupees) =>
    PaiseAmount((rupees * 100).round());

  String get displayRupees => '₹${(value / 100).toStringAsFixed(2)}';

  PaiseAmount operator +(PaiseAmount other) => PaiseAmount(value + other.value);
  PaiseAmount operator -(PaiseAmount other) => PaiseAmount(value - other.value);

  bool get isPositive => value > 0;
  bool get isZero => value == 0;
}
```

## Repository Pattern

```dart
// Domain: abstract interface
abstract class IncomeRepository {
  Future<SalaryIncome?> getSalaryIncome(String userId);
  Future<void> saveSalaryIncome(String userId, SalaryIncome income);
  Stream<SalaryIncome?> watchSalaryIncome(String userId);
}

// Data: Firestore implementation
class FirestoreIncomeRepository implements IncomeRepository {
  final FirebaseFirestore _firestore;

  @override
  Future<SalaryIncome?> getSalaryIncome(String userId) async {
    final doc = await _firestore
      .collection('users').doc(userId)
      .collection('income').doc('salary')
      .get();
    if (!doc.exists) return null;
    return SalaryIncomeModel.fromFirestore(doc).toDomain();
  }
}
```

## UseCase Pattern

One UseCase = one business operation:

```dart
class CalculateNetWorthUseCase {
  final AssetRepository _assetRepo;
  final LiabilityRepository _liabilityRepo;

  Future<NetWorth> execute(String userId) async {
    final assets = await _assetRepo.getTotalAssets(userId);
    final liabilities = await _liabilityRepo.getTotalLiabilities(userId);
    return NetWorth(
      totalAssetsPaise: assets,
      totalLiabilitiesPaise: liabilities,
      netPaise: assets - liabilities,
    );
  }
}
```

## Firestore Document Design

- Subcollection per user: `/users/{uid}/income/salary`, `/users/{uid}/assets/{assetId}`
- Always include `createdAt`, `updatedAt` timestamps
- Store `int` paise values in Firestore (not doubles)
- Version field for schema migration: `"schemaVersion": 1`

```
/users/{uid}/
  profile          — display name, tax regime preference
  income/
    salary         — base salary, PF, variable pay
    variable_pay/  — per-occurrence variable income entries
  assets/
    {assetId}      — MF, stocks, chit funds, bank balance
  liabilities/
    {liabilityId}  — loans, credit cards
  expenses/
    {expenseId}    — manual expense entries
  tax/
    {year}         — yearly tax computation snapshots
  insights/
    latest         — cached financial health score + recommendations
```
