# Flutter Blueprints (`flutter-blueprints`)

An Antigravity skill that gives AI coding agents standardized, production-ready Flutter architecture and state management blueprints (**BLoC**, **Riverpod**, **Provider**, and **GetX**).

---

## The Problem

When using AI tools to generate Flutter code without an explicit architectural contract, code quality drifts quickly:

- **Inconsistent state management:** One feature uses BLoC, the next uses `setState` or Provider.
- **Disorganized folder structures:** Files end up scattered without clear boundaries between UI, state, domain, and data layers.
- **Tightly coupled API calls:** Raw `http` responses and JSON maps leak directly into widgets or controllers instead of using DTOs and repository abstractions.
- **Missing error handling & constants:** Raw exceptions crash or surface poorly, and magic strings/numbers proliferate across screens.
- **Prompt fatigue:** Developers end up re-explaining the same folder structure, SOLID rules, and disposal patterns on every new screen or project.

---

## The Solution

`flutter-blueprints` packages tried-and-tested Flutter architectural standards into a reusable **progressive-disclosure skill**:

1. **Detects or accepts your state management choice:** Specify `BLoC`, `Riverpod`, `Provider`, or `GetX`, or let the skill auto-detect it from `pubspec.yaml`.
2. **Loads only the relevant blueprint:** Keeps context lean by reading only the matching reference file under `references/`.
3. **Respects existing codebases:** Inspects `pubspec.yaml` and `lib/` first—integrating cleanly into existing apps without blindly restructuring folders.
4. **Supports Alignment Audits:** On request, audits an existing codebase against a blueprint, reports divergences, and proposes a restructuring plan before touching files.
5. **Enforces cross-cutting standards:**
   - **`http` + DTO isolation:** Slim abstract data source interfaces, explicit DTOs, and repository-level mapping to domain models.
   - **Centralized constants:** No magic strings or numbers in UI or state logic.
   - **Domain error mapping:** Infrastructure exceptions mapped to domain failures with user-friendly retry UIs.
   - **Responsive & memory-safe:** Adaptive layouts (`LayoutBuilder`, `MediaQuery.sizeOf`), `const` widgets, and deterministic resource disposal.

---

## Included Blueprints

| State Management | Architecture | Core Pattern | File |
| :--- | :--- | :--- | :--- |
| **BLoC** | Clean Architecture | `flutter_bloc`, immutable states, explicit events | [`references/bloc.md`](./references/bloc.md) |
| **Riverpod** | Feature-driven MVVM | `flutter_riverpod`, `Notifier` / `AsyncNotifier`, `AsyncValue`, `ProviderScope` | [`references/riverpod.md`](./references/riverpod.md) |
| **Provider** | Modular MVC | `provider`, thin `ChangeNotifier` controllers, `Consumer` / `Selector` | [`references/provider.md`](./references/provider.md) |
| **GetX** | Modular MVVM | `get`, `GetxController`, `Rx` observables, `Obx` / `GetBuilder`, `bindings/` | [`references/getx.md`](./references/getx.md) |

---

## Repository Structure

```text
.
├── README.md
├── SKILL.md                  # Skill entry point & shared workflow rules
└── references/
    ├── bloc.md               # BLoC blueprint
    ├── riverpod.md           # Riverpod blueprint
    ├── provider.md           # Provider blueprint
    └── getx.md               # GetX blueprint
```

---

## Installation

### Global (available across all Flutter projects)
Copy `SKILL.md` and `references/` into your global Antigravity skills directory:

- **Windows:** `%USERPROFILE%\.gemini\config\skills\flutter-blueprints\`
- **macOS / Linux:** `~/.gemini/config/skills/flutter-blueprints/`

### Workspace-only (single repository)
Copy `SKILL.md` and `references/` into `.agents/skills/flutter-blueprints/` at the root of your Flutter project.

---

## Usage

Invoke the skill in chat with `@flutter-blueprints`:

- **New feature or app:**
  > `Use @flutter-blueprints with Riverpod to build a GitHub repository search feature.`
- **Auto-detect from `pubspec.yaml`:**
  > `Use @flutter-blueprints to add the user profile screen and API integration.`
- **Audit an existing codebase:**
  > `Use @flutter-blueprints with Provider. Check if my existing codebase matches the blueprint, point out where it diverges, and show how you intend to structure it before making any changes.`
