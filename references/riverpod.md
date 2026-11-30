# Riverpod Blueprint

*MVVM with `flutter_riverpod`, immutable state, testable providers, and clean abstractions.*

## Architecture
- **Pattern**: Feature-driven MVVM with strict separation of concerns and SOLID alignment:
  - **Views**: Passive UI (`views/`, `widgets/`) built with `ConsumerWidget` / `ConsumerStatefulWidget`.
  - **ViewModels / Notifiers**: `Notifier` / `AsyncNotifier` classes managing immutable state and delegating business/data operations to repository/service abstractions.
  - **Domain / Data**: Slim repository/service interfaces (`domain/`), concrete `http`/local implementations and DTOs (`data/`), and immutable domain models (`models/`).

## State Management
- Use `flutter_riverpod` (`ProviderScope` at the app root).
- Prefer `Notifier` / `AsyncNotifier` (and `NotifierProvider` / `AsyncNotifierProvider`, or `@riverpod` codegen if the project uses `riverpod_generator`).
- Represent async states explicitly with `AsyncValue` (`when` / `maybeWhen` in views) or immutable state classes.
- Views read state with `ref.watch(...)` (using `.select(...)` for minimal rebuilds) and trigger actions with `ref.read(...notifier)`.
- Inject repositories/services via `Provider<RepoInterface>` so tests can override them cleanly with `ProviderContainer` / `ProviderScope(overrides: [...])`.

## Code Structure
```text
lib/
  main.dart
  app.dart
  core/                    # Shared app-wide code
    constants/             # Strings, images, colors, dimensions, durations
    error/                 # Failure classes, error mapping
    routing/               # Routes & navigation
    theme/                 # Themes, typography
    utils/                 # Responsive helpers, formatters, validators
  shared/                  # Reusable UI & helpers
    widgets/               # Common UI components
    mixins/                # Shared mixins if needed
  features/                # Modular, feature-driven (MVVM)
    <feature>/
      models/              # Immutable domain models, value objects
      providers/           # Notifiers / AsyncNotifiers & feature providers
      views/               # UI (Screens, Widgets) consuming providers
      domain/              # Abstract repository/service interfaces
      data/                # DTOs, mappers, remote/local data sources & repo impls
```

## Constants & Configuration
- Centralize static constants (`AppStrings`, `ImageAssets`, `AppColors`, `AppDimensions`, `AppDurations`) under `core/constants/`.
- Pass configuration or policies via constructor/provider parameters rather than hardcoding values.

## Error Handling
- Data sources throw typed infrastructure exceptions; repositories catch and map them into domain-focused failures (e.g., `AuthFailure`, `NetworkFailure`).
- Expose loading and error states explicitly via `AsyncValue` or typed `Result` wrappers.
- Views surface errors cleanly via fallback widgets, retry buttons, or `ref.listen` for snackbars/dialogs.

## API Integration (`http`)
- Feature-specific remote data sources implement slim abstract interfaces and use injected `http.Client` with `async`/`await`.
- Deserialize JSON into explicit DTOs and map them to immutable domain models inside repositories.
- Wire `http.Client`, data sources, and repositories through Riverpod `Provider`s for Dependency Inversion and easy mocking in tests.

## Memory, Testing & Habits
- Use `const` widgets and immutable models with value equality.
- Use `autoDispose` providers where appropriate for screen-scoped state, and register cleanup with `ref.onDispose(...)`.
- Adhere to SOLID principles and write unit/widget tests using `ProviderContainer` and `ProviderScope` overrides.
