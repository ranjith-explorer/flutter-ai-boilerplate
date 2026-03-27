---
name: firestore-patterns
description: Firestore document design, security rules, offline sync, real-time listeners, and query patterns for Flutter apps
---

# Firestore Patterns

## When to Use
- Designing Firestore collections/subcollections for a new feature
- Writing or reviewing Firestore security rules
- Implementing real-time listeners or offline support
- Optimizing Firestore queries (indexes, composite queries)
- Handling schema migration for existing documents

## Document Structure Principles

1. **User-scoped subcollections** — All user data under `/users/{uid}/`
2. **Store integers, not doubles** — Financial values in paise (int)
3. **Denormalize for reads** — Duplicate data to avoid joins (Firestore has no joins)
4. **Schema version field** — Every document has `"schemaVersion": 1` for migrations
5. **Timestamps always** — `createdAt`, `updatedAt` as `Timestamp` on every document

## NambaCash Collection Design

```
/users/{uid}/
  profile
    displayName: string
    email: string
    taxRegime: "old" | "new"
    schemaVersion: 1
    createdAt: Timestamp
    updatedAt: Timestamp

  /income/salary
    monthlyTakeHomePaise: int       # NOT double
    pfMonthlyContributionPaise: int
    pfCurrentBalancePaise: int
    variablePayAnnualPaise: int
    variablePayFrequency: "monthly" | "quarterly" | "annual"
    isVariableGuaranteed: bool
    schemaVersion: 1
    updatedAt: Timestamp

  /assets/{assetId}
    type: "mutual_fund" | "stock" | "chit_fund" | "bank_balance" | "pf"
    nameLabelOrTicker: string
    currentValuePaise: int
    investedValuePaise: int
    isSip: bool                     # for mutual funds
    sipAmountPaise: int
    schemaVersion: 1
    updatedAt: Timestamp

  /liabilities/{liabilityId}
    type: "home_loan" | "car_loan" | "personal_loan" | "credit_card"
    lenderName: string
    outstandingPaise: int
    emiPaise: int
    interestRatePercent: int        # e.g., 875 = 8.75%
    tenureMonthsRemaining: int
    schemaVersion: 1
    updatedAt: Timestamp

  /expenses/{expenseId}
    categoryId: string
    descriptionLabel: string
    amountPaise: int
    date: Timestamp
    schemaVersion: 1

  /insights/latest
    financialHealthScore: int       # 0-100
    netWorthPaise: int
    savingsRateBps: int             # basis points: 4500 = 45%
    recommendationIds: string[]
    computedAt: Timestamp
    schemaVersion: 1
```

## Security Rules (NambaCash)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Helper: only authenticated owner can access
    function isOwner(userId) {
      return request.auth != null && request.auth.uid == userId;
    }

    // Helper: valid financial amount (positive int, under ₹100 crore)
    function isValidPaise(field) {
      return field is int && field >= 0 && field <= 10000000000;
    }

    // User-scoped data — all subcollections
    match /users/{userId}/{document=**} {
      allow read: if isOwner(userId);
      allow write: if isOwner(userId);
    }

    // Deny everything else
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

## Real-Time Listeners (Flutter)

```dart
// Watch salary income — auto-updates UI
Stream<SalaryIncome?> watchSalaryIncome(String uid) {
  return _firestore
    .collection('users').doc(uid)
    .collection('income').doc('salary')
    .snapshots()
    .map((snap) => snap.exists ? SalaryIncomeModel.fromFirestore(snap).toDomain() : null);
}

// Cancel in repository dispose or provider teardown
```

## Offline Support

Enable in app initialization:
```dart
await FirebaseFirestore.instance.enablePersistence(
  const PersistenceSettings(synchronizeTabs: false),
);
```

Handle offline state in UI:
```dart
// Check if data came from cache
if (snapshot.metadata.isFromCache) {
  // Show "last synced" indicator
}
```

## Query Patterns

```dart
// ✅ Always scope to user
_firestore.collection('users/$uid/assets')
  .where('type', isEqualTo: 'mutual_fund')
  .orderBy('updatedAt', descending: true)
  .limit(20);

// ✅ Use composite index for multi-field queries
// Declare in firestore.indexes.json

// ❌ Never query across users
_firestore.collectionGroup('assets'); // Only if security rules are iron-tight
```

## Schema Migration Pattern

```dart
Future<void> migrateDocumentIfNeeded(DocumentSnapshot doc) async {
  final version = (doc.data() as Map)['schemaVersion'] as int? ?? 0;
  if (version < CURRENT_SCHEMA_VERSION) {
    await _runMigration(doc, fromVersion: version);
  }
}
```
