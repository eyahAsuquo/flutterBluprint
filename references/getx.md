# GetX Blueprint

*Modular MVVM with `get` (GetX) reactive controllers and centralized error handling.*

## Architecture
- **Pattern**: Modular MVVM with GetX as the exclusive state management, DI, and routing solution:
  - **Models**: Domain data models.
  - **Controllers (ViewModels)**: `GetxController` subclasses holding reactive state and business/orchestration logic.
  - **Views & Widgets**: Strictly passive `StatelessWidget`s relying only on controllers for state and actions.

## State Management
- Use `get` (GetX) exclusively; do not mix other state management libraries.
- All state resides in `GetxController`s exposing observable `Rx` variables, methods, and lifecycle hooks (`onInit`, `onClose`).
- Views consume state reactively via `Obx`, `GetX`, or `GetBuilder` (observing only the `Rx` variables they depend on). `StateMixin` may be used for loading/success/error states.
- Manage DI with `Get.put()`, `Get.lazyPut()`, or `Get.find()` inside feature `bindings/`.
- Prefer `StatelessWidget`s driven by controllers (avoid `StatefulWidget` unless required by a low-level Flutter controller that cannot live in GetX).

## Code Structure
```text
lib/
  main.dart
  app.dart
  core/              # Shared app-wide code
    bindings/        # Global DI
    constants/       # Strings, colors, images, dimensions, durations
    error/           # Exceptions, error mapper
    routing/         # Routes & pages
    theme/           # Light/dark themes
    utils/           # Responsive, formatters, validators
  services/          # APIs, storage, cache
  shared/            # Reusable widgets & mixins
    widgets/
    mixins/
  modules/           # Feature-driven (MVVM)
    <feature>/
      bindings/
      controllers/
      models/
      views/
      widgets/
```

## Constants & Configuration
- Centralize all fixed values in `core/constants/`: `AppStrings`, `AppImages`, `AppColors`, `AppDurations`, and `AppDimensions`.
- No magic numbers or strings in widgets or controllers.

## Error Handling
- Centralize error handling with custom exception classes, error mapping utilities, and consistent user-facing messages.
- Controllers expose error states reactively; views respond with fallback/retry UIs.
- Capture errors with logging utilities for debugging and analytics.

## API Integration (`http`)
- Feature-specific data sources (e.g., `GithubRemoteDataSourceImpl`) implement lean abstract interfaces (e.g., `IGithubRemoteDataSource`) and use `http` with `async`/`await`, throwing custom exceptions.
- Repositories wrap data sources, deserialize JSON into explicit DTOs (e.g., `GithubProjectSearchResponseDto`), and map DTOs to domain entities.
- Controllers access repositories via GetX dependency injection.

## Memory, Testing & Habits
- Release resources, streams, and controllers in `onClose()`.
- Use `const` constructors wherever possible, cache expensive assets, and move heavy computations off the main isolate when feasible.
- Uniquely name and document extensions, constants, and responsive utilities to prevent ambiguity. Write unit and widget tests for controllers and views.
