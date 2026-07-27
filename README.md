# React Native To-Do List App

![React Native](https://img.shields.io/badge/React_Native-Expo-20232A?logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-Managed_Workflow-000020?logo=expo&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

> Originally built for a university practical assessment ("Graded Lab 5"). Renamed to describe the actual system: a self-contained, stateful to-do list built with core React Native components.

## Executive Summary

A minimal, dependency-light task manager demonstrating core React state management (`useState`) driving a `FlatList`-based UI — add, toggle-complete, and delete operations without any external state library or backend. Useful as a clean reference for component-level state patterns before reaching for Redux/Context/a database.

## Key Architectural Features

- **Immutable state updates** — add/toggle/delete all use `map`/`filter`/spread rather than mutating the `tasks` array directly, avoiding React state bugs.
- **Derived, keyed list rendering** — `FlatList` with a stable `keyExtractor` (`Date.now()`-based id) keeps re-renders efficient as the list grows.
- **Keyboard-aware layout** — wraps the input row in `KeyboardAvoidingView` so the on-screen keyboard doesn't cover the input field.
- **No backend dependency** — entirely client-side state; a natural next step (documented below) is persisting tasks to `AsyncStorage` or a backend.

## Tech Stack

| Layer | Technology |
|---|---|
| Language | JavaScript (ES6+) |
| UI Framework | React Native (Expo managed workflow) |
| State Management | React `useState` (local component state) |
| Tooling | Expo CLI, Metro bundler |

## System / Data Flow

```mermaid
flowchart TD
    A[TextInput: taskText] -- addTask --> B[tasks state array]
    B --> C[FlatList renders tasks]
    C -- tap checkbox --> D[toggleTask: flips done flag]
    C -- tap delete --> E[deleteTask: filters out id]
    D --> B
    E --> B
```

## Getting Started & Local Setup

**Prerequisites:** Node.js 18+, npm, [Expo Go](https://expo.dev/go) or a simulator.

1. Install dependencies:
   ```bash
   git clone https://github.com/MzooNgubane/react-native-todo-list-app.git
   cd react-native-todo-list-app
   npm install
   ```
2. Run the app (no environment variables needed):
   ```bash
   npx expo start
   ```

## Testing & Validation

No automated test suite is included. To validate:

```bash
npx expo start        # confirms the bundle compiles with no syntax/import errors
```

Manual QA: type a task and tap Add → confirm it appears in the list → tap the checkbox → confirm it renders with strikethrough → tap the delete icon → confirm it's removed.

## Possible Next Steps

- Persist tasks with `AsyncStorage` so the list survives app restarts.
- Extract `renderTask` into its own `TaskItem` component as the UI grows.
