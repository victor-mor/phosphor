# Phosphor constitution

Approved product principles and constraints. These apply to specifications and implementations regardless of whether a human or agent performs the work. They describe the target, not existing capabilities; inclusion does not schedule a feature.

## Project philosophies & decision hierarchy

### Core philosophies
* **YAGNI (You Aren't Gonna Need It):** Build strictly what is required by the current specification. Never design for hypothetical future requirements.
* **KISS (Keep It Simple, Stupid):** Favor straightforward, readable solutions with minimal layers, dependencies, and moving parts.
* **WET (Write Everything Twice):** Tolerate light code duplication up to two times (Rule of Three) to prevent premature and rigid abstractions.
* **DRY (Don't Repeat Yourself):** Consolidate critical business logic into a single source of truth once a clear, recurring pattern (3+ uses) emerges.
* **Pragmatic SOLID:** Maintain clear boundaries between business logic and external infrastructure without over-fragmenting code into unnecessary micro-files or interfaces.

### Strict order of priority
When planning, designing or implementing solutions resolve conflicts using this exact precedence:

1. **YAGNI (Scope Filter):** Eliminate any task, abstraction, or extensibility hook not explicitly demanded by the current acceptance criteria.
2. **KISS (Design Filter):** Choose the simplest implementation path. Prefer modifying existing modules over creating new files or architectural layers.
3. **WET over Premature DRY (Abstraction Brake):** Do not extract helpers, base classes, or shared utilities for logic used only 1 or 2 times.
4. **DRY (Consolidation):** Extract shared modules only when core business rules are repeated 3 or more times, or when an existing domain utility already handles the task.
5. **Pragmatic SOLID (Structural Hygiene):** Apply SRP to separate business logic from I/O. Apply OCP and DIP *only* when the current spec requires multiple real implementations or to isolate external dependencies for testing.

## Technical foundation
- Phosphor is a Quickshell (Qt Quick/QML) UI for Hyprland.
- Changes must remain compatible with the MIT license in `LICENSE`.
- QML/Qt properties, signals, methods and IDs use camelCase.
- QML/Qt types and files names of components use PascalCase.

## Architectural responsibilities
- `shell.qml`: intended entrypoint for shell composition and startup.
- `core/`: shell-wide coordination/state machine, persistent preferences (themes, fonts, settings) and IPC handling.
- `services/`: system integrations such as audio, network, Bluetooth and power, potentially through external tools.
- `components/`: reusable visual elements and interaction callbacks.
- `modules/`: usable shell features composed from components and, where needed, other modules.
- `assets/`: shared graphical resources.
- `dev/`: controlled launch/debug environment, separate from runtime UI functionality.
- These boundaries do not settle state ownership, dependency direction or component/service wiring; those contracts remain to be agreed before affected implementation.

## Cross-cutting product requirements
- Use system locales for language and region; translations and fallback behavior require a concrete specification.
- Provide INFO, DEBUG, WARNING, ERROR and CRITICAL logging levels.
- Provide normal and developer modes: developer mode enables DEBUG logging; normal mode disables it.
- Integrate with external tools for system services; concrete providers are selected per feature.
- Plugin support is an intended capability, not a defined extension API. Its contract and scope remain pending.
- Feature specifications must define observable acceptance criteria and applicable unavailable-service, pending-operation and failure behavior. Absence of log errors alone is not evidence of functional correctness.
