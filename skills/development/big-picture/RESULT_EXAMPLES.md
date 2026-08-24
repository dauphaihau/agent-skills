# Result Examples

Human-only examples showing the difference between answering normally and answering with the `big-picture` skill.

## Example 1

### Prompt

```text
Explain how session management works in this codebase.
```

### Without Skill

```text
Session management uses several files and functions. There is likely a session model, some services, and UI components that read and update session state. Different parts of the app probably create, persist, and close sessions.
```

### With `big-picture`

```text
At a high level, session management has three parts: state storage, lifecycle orchestration, and UI integration.

The state layer owns the current session data and status. The orchestration layer creates sessions, updates them as events arrive, and decides when they transition between states such as active, waiting, or closed. The UI layer reads that state and renders the current session list and details.

The important thing is how those parts connect: event sources feed the session manager, the manager updates the store, and UI features subscribe to that store. If you want, I can next map the exact files and call chain involved.
```

## Example 2

### Prompt

```text
Walk me through the editor architecture before we make changes.
```

### Without Skill

```text
The editor likely has components, hooks, and state management. There are probably files for rendering the canvas, handling tools, and saving changes.
```

### With `big-picture`

```text
The editor architecture is easiest to read as three layers: rendering, interaction, and persistence.

The rendering layer owns the visible canvas and presentation components. The interaction layer handles tool state, selection, and user actions. The persistence layer tracks dirty state, autosave, and serialization.

Most changes flow downward from interaction into rendering, while save-related events flow from interaction into persistence. That separation is what keeps the editor responsive while still syncing state to storage.
```
