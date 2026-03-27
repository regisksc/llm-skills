# Clean Architecture + SOLID for Flutter

## Layer Rules (hard constraints)

| Layer | Can import | Cannot import |
|-------|-----------|---------------|
| `domain/` | Nothing (pure Dart only) | `data/`, `presentation/`, Flutter SDK |
| `data/` | `domain/` | `presentation/` |
| `presentation/` | `domain/` (abstractions only) | `data/` directly |
| `di/` | Everything | — (this is the only place data meets domain) |

Violation of these rules = architecture failure. Analyzer linting should catch cross-layer imports.

---

## ISP — Interface Segregation (one abstract per capability)

**Wrong — fat interface:**
```dart
abstract class DataSource {
  Future<User> getUser(String id);
  Future<void> saveToken(String token);
  Future<String?> getToken();
  Future<void> clearCache();
}
```

**Correct — segregated:**
```dart
// domain/datasources/user_datasource.dart
abstract class UserDataSource {
  Future<User> getUser(String id);
}

// domain/datasources/token_datasource.dart
abstract class TokenDataSource {
  Future<void> saveToken(String token);
  Future<String?> getToken();
}

// domain/datasources/cache_datasource.dart
abstract class CacheDataSource {
  Future<void> clear();
}
```

Rule: if a class implementing the interface would leave any method `throw UnimplementedError`, the interface is too fat — split it.

---

## DIP — Dependency Inversion (use cases depend on abstractions)

**Wrong:**
```dart
class GetUserUseCase {
  final FirebaseUserAdapter _adapter; // ← concrete, in data layer
  GetUserUseCase(this._adapter);
}
```

**Correct:**
```dart
// domain/usecases/get_user_usecase.dart
class GetUserUseCase {
  final UserDataSource _dataSource; // ← abstraction only
  const GetUserUseCase(this._dataSource);
  Future<User> call(String id) => _dataSource.getUser(id);
}
```

Wiring only in `di/`:
```dart
// di/injector.dart
GetIt.instance.registerLazySingleton<UserDataSource>(
  () => FirebaseUserAdapter(), // concrete only here
);
GetIt.instance.registerFactory(
  () => GetUserUseCase(GetIt.instance<UserDataSource>()),
);
```

---

## SRP — One reason to change per class

- Use cases do ONE thing: `GetUserUseCase`, `UpdateProfileUseCase` (not `UserUseCase` with 10 methods)
- BLoC handles ONE screen's state: `ProfileBloc`, not `AppBloc`
- Widgets either compose OR display — never both

---

## OCP — Open for extension, closed for modification

Use sealed classes for errors so new error types extend, never modify existing:
```dart
// domain/errors/auth_errors.dart
sealed class AuthError {}
class InvalidCredentialsError extends AuthError {}
class SessionExpiredError extends AuthError {}
class NetworkAuthError extends AuthError {}
```

Switch exhaustiveness in Dart ensures all cases handled at compile time.

---

## Error Hierarchy Pattern (from vin scanner)

```dart
// domain/errors/base_error.dart
sealed class AppError {
  const AppError();
}

// Each feature has its own sealed error
sealed class ScanError extends AppError {}
class CameraPermissionDenied extends ScanError {}
class DetectionFailed extends ScanError { final String reason; const DetectionFailed(this.reason); }
```

---

## Naming Conventions

| Type | Pattern | Example |
|------|---------|---------|
| Abstract datasource | `<Name>DataSource` | `AuthDataSource` |
| Concrete adapter | `<Impl><Name>Adapter` | `FirebaseAuthAdapter` |
| Use case | `<Verb><Noun>UseCase` | `ValidateTokenUseCase` |
| BLoC | `<Feature>Bloc` | `LoginBloc` |
| Cubit | `<Feature>Cubit` | `ThemeCubit` |
| Event | `<Feature><Action>Event` | `LoginSubmittedEvent` |
| State | `<Feature>State` (sealed) | `LoginState` |
| Screen | `<Feature>Screen` | `LoginScreen` |
| Widget | `<Name>Widget` | `PasswordInputWidget` |
| Model (DTO) | `<Name>Model` | `UserModel` |
| Entity | plain name | `User`, `AuthToken` |
