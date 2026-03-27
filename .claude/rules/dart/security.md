# Dart / Flutter Security Rules

Extends `rules/common/security.md` with Flutter/Firebase-specific security.

## Before ANY Commit (Flutter/Firebase)

- [ ] No hardcoded Firebase API keys, project IDs, or credentials in `.dart` files
- [ ] No hardcoded Google Services credentials (use `.env` or `--dart-define`)
- [ ] All monetary inputs validated: non-negative `int`, reasonable upper bound
- [ ] Sensitive local values in `flutter_secure_storage`, NOT `SharedPreferences`
- [ ] No PII (name, phone, PAN, account number) in `debugPrint` or crash logs
- [ ] `flutter analyze` passes with zero warnings on changed files
- [ ] Firestore security rules enforce user-only data access

## Firebase Security

### Authentication
- Always check `FirebaseAuth.instance.currentUser` before Firestore reads/writes
- Never trust `uid` from client — always use `request.auth.uid` in security rules
- Set session persistence to `AuthPersistence.local` (not `none`) for mobile

### Firestore Security Rules Template
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    // No public access to any collection
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

### Firestore Query Safety
- Always scope queries to the authenticated user: `.where('userId', isEqualTo: uid)`
- Never expose raw Firestore error messages to the UI — catch and convert
- Use Firestore transactions for multi-document updates (e.g., income + net worth)

## Local Storage

```dart
// ✅ Sensitive data — use flutter_secure_storage
const storage = FlutterSecureStorage();
await storage.write(key: 'auth_token', value: token);

// ❌ Never store sensitive data here
await prefs.setString('auth_token', token); // SharedPreferences is NOT encrypted
```

**Use `flutter_secure_storage` for:** auth tokens, refresh tokens, biometric keys, any user-identifying values

**SharedPreferences is OK for:** UI preferences, theme, language, non-sensitive settings

## API Key Management

- Never hardcode Firebase config in source. Use `--dart-define` or environment files:
  ```bash
  flutter run --dart-define=FIREBASE_API_KEY=$FIREBASE_API_KEY
  ```
- Add `google-services.json` and `GoogleService-Info.plist` to `.gitignore` if they contain sensitive values
- For Cloud Functions, use Firebase environment config — never put API keys in function code

## Input Validation (Financial)

```dart
// ✅ Correct: validate all financial inputs
int validatePaise(int? value) {
  if (value == null || value < 0) throw ValidationException('Amount must be positive');
  if (value > 100000000) throw ValidationException('Amount exceeds maximum allowed'); // ₹1 crore
  return value;
}
```

## Logging / Crash Reporting

- Never log: PAN, Aadhaar, account numbers, salary details, phone numbers, email
- Mask sensitive values in logs: `userId.substring(0, 4) + '****'`
- Use Firebase Crashlytics for crash reporting — configure PII scrubbing
- Remove all `print()` / `debugPrint()` statements before production builds

## Network Security

- All Firebase SDK calls are HTTPS by default — do NOT downgrade
- If making custom HTTP calls: use `https://` only, validate SSL certificates
- Add `android:networkSecurityConfig` to prevent cleartext traffic on Android
- Set `NSAppTransportSecurity` appropriately in iOS `Info.plist`
