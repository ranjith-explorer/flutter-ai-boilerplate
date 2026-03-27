# features/

Each feature is a self-contained module following clean architecture.

```
features/
└── <feature_name>/
    ├── domain/
    │   ├── entities/        Pure Dart data classes (no Flutter/Firebase imports)
    │   ├── repositories/    Abstract repository interfaces
    │   └── use_cases/       Single-responsibility business logic
    │
    ├── data/
    │   ├── models/          DTOs with fromJson/toJson (Firestore format)
    │   ├── repositories/    Concrete implementations (FirestoreRepository, etc.)
    │   └── datasources/     Remote (Firestore) + Local (SecureStorage)
    │
    └── presentation/
        ├── screens/         Full-page widgets
        ├── widgets/         Reusable UI components for this feature
        └── providers/       Riverpod providers (StateNotifier, AsyncNotifier)
```

**Layer rules:**
- `domain/` → zero external imports. Pure Dart only.
- `data/` → implements domain interfaces. Firebase/storage imports allowed here only.
- `presentation/` → depends on domain via providers. No direct data layer imports.
