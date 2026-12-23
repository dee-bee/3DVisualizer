# Window management

A window is a movable container for a view and its controls. A user can arrange two windows side by side to compare different angles of the [same environment](shared-views.md).

## WIN-01 · Multiple windows

Users can open and interact with multiple windows simultaneously in one workspace.

**Acceptance check** — Open two windows side by side. Interact with each in turn while both remain visible.

## WIN-02 · Independent movement and resizing

Users can move and resize each window independently. Its contents adapt to the available space.

**Acceptance check** — Move and resize the first window. Its view fits the new area without distortion. The second window retains its position and size.

## WIN-03 · Dynamic menu bars

Each window has its own menu bar. Available commands update when the view’s context changes.

**Acceptance check** — Start with two windows in the same mode. Switch one to a mode with different commands. Its menu updates automatically while the other window retains the commands for its original mode.

## Open questions

- Should users be able to dock windows, group them into tabs or move them into separate browser windows?
- Which Vue components should handle windows and menus?
