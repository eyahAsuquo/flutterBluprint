---
name: flutter-blueprints
description: >-
  Guides building reliable, production-ready Flutter apps and features using
  standardized architecture and state management blueprints (BLoC, Riverpod,
  Provider, or GetX). Use when the user invokes @flutter-blueprints or asks to
  scaffold or build a Flutter app/feature with one of these state management
  approaches.
---

# Flutter Blueprints

Use this skill to enforce consistent architecture, state management, `http` API integration, error handling, constants, and memory optimization when building Flutter apps or features.

## Workflow

1. **Identify the State Management Blueprint**
   - Use the state management specified by the user (`BLoC`, `Riverpod`, `Provider`, or `GetX`).
   - If the user did not specify one, inspect `pubspec.yaml` for an existing state management dependency (`flutter_bloc`, `flutter_riverpod`, `provider`, or `get`).
   - If neither is specified nor present in `pubspec.yaml`, ask the user which blueprint to use before generating code.

2. **Load Only the Selected Blueprint**
   Read the matching reference file before writing code:
   - **BLoC**: [bloc.md](./references/bloc.md)
   - **Riverpod**: [riverpod.md](./references/riverpod.md)
   - **Provider**: [provider.md](./references/provider.md)
   - **GetX**: [getx.md](./references/getx.md)

3. **Inspect the Workspace First**
   - Check `pubspec.yaml` and `lib/` before creating files.
   - For greenfield apps, scaffold the blueprint's directory structure cleanly.
   - For existing apps, integrate into the existing structure and conventions without breaking unrelated modules.
   - **Alignment Audit (when requested):** If the user asks to check or align an existing codebase against a blueprint, audit `pubspec.yaml` and `lib/` first, report where the current folders/code diverge from the blueprint, and propose the target restructuring plan for approval before moving or refactoring files.

4. **Enforce Shared Cross-Cutting Standards**
   - **API Integration (`http`)**: Use the `http` package inside feature-specific data sources implementing slim abstract interfaces. Deserialize JSON into explicit DTOs and map them into domain entities/models inside repositories. Inject repositories via the blueprint's DI mechanism.
   - **App Constants**: Centralize all static strings, colors, asset paths, durations, endpoints, and dimensions. Avoid magic numbers or raw strings in UI or state logic.
   - **Error Handling**: Catch infrastructure/HTTP exceptions in data sources/repositories and map them into domain-level failures. Surface explicit loading, success, and error states to the UI with user-friendly messages and retry options.
   - **Responsive Design**: Build adaptive layouts using `LayoutBuilder`, `MediaQuery.sizeOf`, `Flexible`/`Expanded`, and responsive helpers rather than hardcoded screen dimensions.
   - **Memory & Performance**: Prefer `const` constructors, immutable models/state, minimal widget rebuild scopes, and deterministic disposal of streams, timers, and controllers.
   - **Localization**: Optional by default unless the project already uses localization (`l10n` / `intl`).

5. **Verify**
   - Run `flutter analyze` and relevant unit/widget tests after making changes.
