---
name: flutter-firebase-integration
description: Best practices for integrating Firebase Auth, Firestore, Cloud Functions, and Crashlytics in Flutter apps with Riverpod
---

# Flutter Firebase Integration

## When to Use
- Setting up Firebase in a new Flutter feature
- Implementing authentication flows
- Wiring Firestore repositories to Riverpod providers
- Calling Cloud Functions from Flutter
- Configuring Crashlytics and Analytics

## Firebase Initialization

```dart
// main.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );

  // Enable Firestore offline persistence
  await FirebaseFirestore.instance.enablePersistence(
    const PersistenceSettings(synchronizeTabs: false),
  );

  // Crashlytics — catch Flutter errors
  FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
  PlatformDispatcher.instance.onError = (error, stack) {
    FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
    return true;
  };

  runApp(ProviderScope(child: NambaCashApp()));
}
```

## Authentication Pattern

```dart
// auth_provider.dart
@riverpod
Stream<User?> authState(AuthStateRef ref) {
  return FirebaseAuth.instance.authStateChanges();
}

@riverpod
String? currentUserId(CurrentUserIdRef ref) {
  return ref.watch(authStateProvider).valueOrNull?.uid;
}

// Guard routes — redirect if not logged in
@riverpod
class AuthGuard extends _$AuthGuard {
  @override
  bool build() {
    final user = ref.watch(authStateProvider);
    return user.valueOrNull != null;
  }
}
```

## Repository Wiring with Riverpod

```dart
// income_providers.dart
@riverpod
IncomeRepository incomeRepository(IncomeRepositoryRef ref) {
  return FirestoreIncomeRepository(
    firestore: FirebaseFirestore.instance,
    userId: ref.watch(currentUserIdProvider) ?? '',
  );
}

@riverpod
class SalaryIncomeNotifier extends _$SalaryIncomeNotifier {
  @override
  FutureOr<SalaryIncome?> build() {
    final userId = ref.watch(currentUserIdProvider);
    if (userId == null) return null;
    return ref.watch(incomeRepositoryProvider).getSalaryIncome(userId);
  }

  Future<void> update(SalaryIncome income) async {
    state = const AsyncLoading();
    state = await AsyncValue.guard(() =>
      ref.read(incomeRepositoryProvider).saveSalaryIncome(
        ref.read(currentUserIdProvider)!,
        income,
      ).then((_) => income)
    );
  }
}
```

## Firestore CRUD with Error Handling

```dart
// firestore_income_repository.dart
class FirestoreIncomeRepository implements IncomeRepository {
  final FirebaseFirestore _firestore;
  final String _userId;

  DocumentReference get _salaryDoc =>
    _firestore.collection('users').doc(_userId).collection('income').doc('salary');

  @override
  Future<SalaryIncome?> getSalaryIncome() async {
    try {
      final snap = await _salaryDoc.get();
      if (!snap.exists) return null;
      return SalaryIncomeDto.fromFirestore(snap).toDomain();
    } on FirebaseException catch (e) {
      throw RepositoryException('Failed to load salary: ${e.code}');
      // Do NOT rethrow raw FirebaseException to domain layer
    }
  }

  @override
  Future<void> saveSalaryIncome(SalaryIncome income) async {
    try {
      final dto = SalaryIncomeDto.fromDomain(income);
      await _salaryDoc.set(
        {...dto.toJson(), 'updatedAt': FieldValue.serverTimestamp()},
        SetOptions(merge: true),
      );
    } on FirebaseException catch (e) {
      throw RepositoryException('Failed to save salary: ${e.code}');
    }
  }
}
```

## Cloud Functions (for AI Insights)

```dart
// functions_provider.dart
@riverpod
FirebaseFunctions firebaseFunctions(FirebaseFunctionsRef ref) =>
  FirebaseFunctions.instanceFor(region: 'asia-south1'); // Mumbai region

// Call insights function
Future<FinancialInsights> calculateInsights(String userId) async {
  try {
    final callable = ref.read(firebaseFunctionsProvider)
      .httpsCallable('calculateFinancialInsights');
    final result = await callable.call({'userId': userId});
    return FinancialInsights.fromMap(result.data as Map<String, dynamic>);
  } on FirebaseFunctionsException catch (e) {
    throw InsightsException('Insights unavailable: ${e.code}');
  }
}
```

## Crashlytics — Do NOT Log PII

```dart
// ✅ Correct — no PII
FirebaseCrashlytics.instance.setCustomKey('feature', 'income_module');
FirebaseCrashlytics.instance.recordError(error, stackTrace);

// ❌ Wrong — PII in logs
FirebaseCrashlytics.instance.setCustomKey('user_salary', salary.toString());
FirebaseCrashlytics.instance.setCustomKey('user_email', email);
```

## Testing Firebase in Flutter

```dart
// Use fake implementations in tests
final fakeFirestore = FakeFirebaseFirestore();
final mockAuth = MockFirebaseAuth(signedIn: true, mockUser: MockUser(uid: 'test-uid'));

final container = ProviderContainer(
  overrides: [
    incomeRepositoryProvider.overrideWith(
      (ref) => FirestoreIncomeRepository(firestore: fakeFirestore, userId: 'test-uid'),
    ),
  ],
);
```
