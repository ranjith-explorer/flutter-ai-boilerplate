# core/

Shared infrastructure used across all features.

```
core/
├── constants/       App-wide constants (routes, keys, durations)
├── errors/          Failure classes (NetworkFailure, CacheFailure, etc.)
├── theme/           AppTheme, color tokens, text styles
├── di/              Dependency injection (Riverpod providers)
└── utils/           Formatters, validators, extensions
```

> Add your app-level DI setup, theme, and shared utilities here.
