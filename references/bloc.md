# BLoC Blueprint

*Clean Architecture with `flutter_bloc`, strict layering, and deterministic state transitions.*

## Architecture
- **Pattern**: Clean Architecture with strict separation across:
  - **Presentation**: UI (`pages`, `widgets`) and BLoCs (`event`, `state`, `bloc`).
  - **Domain**: Framework-agnostic entities, value objects, use cases, repository interfaces, and failures.
  - **Data**: DTO models, mappers, data sources, and repository implementations.
- **Dependency Rule**: Dependencies point inward; the domain layer is framework-agnostic. Interfaces are abstracted and implementations are injected to preserve testability.

## State Management
- Use `flutter_bloc` to enforce unidirectional data flow.
- BLoCs expose immutable state classes and respond to explicit events.
- UI consumes state reactively via `BlocBuilder`, `BlocListener`, or `BlocConsumer`, observing minimal slices of state to avoid unnecessary rebuilds.
- Keep side effects in BLoCs/use cases; keep presentation widgets free of business logic.
- Third-party libraries must not introduce conflicting state management paradigms.

## Code Structure
```text
lib/
  main.dart
  app.dart
  config/                  # App configuration & dependency injection
    di/
    flavor/
  core/                    # Shared, cross-cutting concerns
    constants/             # Strings, colors, dimensions, durations
    error/                 # Base failures, mappers
    result/                # Result/Either helpers (optional)
    routing/               # Routes & navigation
    theme/                 # Themes, typography
    utils/                 # Responsive, validators, formatters
  shared/                  # Reusable UI & helpers
    widgets/
    mixins/
  features/                # Feature-driven, Clean Architecture layers
    <feature>/
      domain/              # Entities, value objects, use cases, repo interfaces, failures
      data/                # Models (DTOs), mappers, data sources, repository implementations
      presentation/        # UI (pages, widgets) + BLoC (event, state, bloc)
```

## Constants & Configuration
- Centralize all UI dimensions, durations, error codes, endpoints, and feature toggles under `core/constants/`.
- Manage environment-specific behavior (`dev`, `stage`, `prod`) via `FlavorConfig` with typed accessors.

## Error Handling
- Normalize errors into domain-specific failure/exception types.
- Repositories map infrastructure errors (network, parsing, cache) to domain-level failures.
- BLoCs emit explicit error states; UI renders user-friendly messages with retry actions.
- Production error reporting must omit sensitive data.

## API Integration (`http`)
- Feature-specific remote data sources (e.g., `GithubRemoteDataSourceImpl`) implement small abstract interfaces (Interface Segregation) and use `http.Client` with `async`/`await`, throwing custom exceptions on failures.
- JSON is deserialized into explicit DTOs (e.g., `GithubProjectSearchResponseDto`) and mapped to domain entities in repositories.
- Inject repositories into BLoCs via explicit DI (constructor injection / `RepositoryProvider`).

## Memory, Testing & Habits
- Cancel stream subscriptions and dispose resources deterministically in BLoC `close()`.
- Lazy-load and cache heavy assets; use `const` widgets wherever possible.
- Follow SOLID principles, idiomatic naming, and write unit/bloc tests using `bloc_test` and `mockito`/`mocktail`.
