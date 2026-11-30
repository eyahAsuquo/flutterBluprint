# Provider Blueprint

*Modular MVC with `provider`, SOLID principles, dependency injection, and explicit error mapping.*

## Architecture
- **Pattern**: Modular MVC (Model-View-Controller) with strict separation of concerns and SOLID alignment:
  - **Models**: Immutable models and value objects favoring value equality.
  - **Controllers**: Thin `ChangeNotifier` classes that orchestrate domain logic exposed by small service/repository abstractions rather than performing I/O directly.
  - **Views**: Passive UI (`Consumer` / `Selector`) free of business logic.
  - **Domain / Data**: Abstract interfaces (`domain/`) and concrete `http`/local implementations + DTO mappers (`data/`).

## State Management
- Use `provider` for both state management and dependency injection.
- Controllers extend `ChangeNotifier` and depend on abstractions (e.g., `AuthRepository`) injected via constructor.
- Views consume controllers with `Consumer` or `Selector` and rebuild on `notifyListeners()`.
- Example binding:
  ```dart
  final authRepoProvider = Provider<AuthRepository>(
    create: (_) => HttpAuthRepository(httpClient),
  );
  final languageControllerProvider = ChangeNotifierProvider<LanguageController>(
    create: (context) => LanguageController(context.read<AuthRepository>()),
  );
  ```

## Code Structure
```text
lib/
  main.dart
  app.dart
  core/                    # Shared app-wide code
    constants/             # Strings, images, colors, dimensions
    error/                 # Failure classes, error mapping
    utils/                 # Responsive helpers, formatters, validators
  shared/                  # Reusable UI & helpers
    widgets/               # Common UI components
    mixins/                # Shared mixins if needed
  features/                # Modular, feature-driven (MVC)
    <feature>/             # e.g., home_screen, language_screen
      models/              # Immutable models, value objects
      controllers/         # ChangeNotifier controllers (thin, SRP)
      views/               # UI (Widgets, Screens), consume controllers
      domain/              # Interfaces (repos/services abstractions)
      data/                # Concrete implementations (http/local) + mappers
```

## Constants & Configuration
- Static constants (`AppStrings`, `ImageAssets`, `AppColors`, `AppDimensions`) live in `core/constants/`.
- No magic strings or numbers in controllers or views; pass varying policies/configuration via constructor parameters.

## Error Handling
- Controllers catch infrastructure errors from services/repositories and convert them into domain-focused failure results (e.g., `AuthFailure`, `NetworkFailure`) rather than surfacing raw exceptions.
- Use typed results (`Result`/`Either` or `AsyncValue`-like wrappers) to make loading and error states explicit and testable.
- Views map failures to UX (snackbars, dialogs, or retry states).

## API Integration (`http`)
- Feature-specific data sources (e.g., `GithubRemoteDataSourceImpl`) implement slim abstract interfaces (Interface Segregation) and handle raw `http` calls with `async`/`await`, throwing custom exceptions.
- Repositories wrap data sources, deserialize JSON into explicit DTOs (e.g., `GithubProjectSearchResponseDto`), and map them into domain models.
- Inject repositories into `ChangeNotifier` controllers via `Provider`.

## Memory, Testing & Habits
- Use `const` widgets and immutable models.
- Dispose streams/timers in controller `dispose()`; `ChangeNotifierProvider` disposes controllers automatically when leaving scope.
- Adhere to all five SOLID principles and write unit/widget tests using Provider overrides and mockable `http.Client`.
