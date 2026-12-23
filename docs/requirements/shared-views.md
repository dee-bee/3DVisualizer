# Shared 3D environments and independent views

An **environment** holds the shared models and their current state. A **view** shows the environment through a camera. A [window](window-management.md) presents the view and its controls.

Moving an object changes its position in the environment. Moving a camera changes how one view shows that object.

## VIEW-01 · Shared model state

Multiple views can display the same environment simultaneously. Each view uses the current state of the shared models.

**Acceptance check** — Edit an object, then open another view of the environment. It shows the edited object without a separate import.

## VIEW-02 · Independent cameras

Each view has independent camera position, orientation and zoom. Camera controls leave the shared model unchanged.

**Acceptance check** — Orbit and zoom in the first view. The second camera stays fixed, and the object retains its position in the environment.

## VIEW-03 · Automatic updates after agent edits

When an agent creates, changes or removes a model, every affected view updates automatically. Visible windows update even when they lack focus.

**Acceptance check** — Run the following scenario without clicking an inactive window, reloading or manually refreshing to see an edit.

### Scenario — one edit, two angles

This checks WIN-01 and VIEW-01 through VIEW-03 together.

1. Open a top view and a front view of the same environment. Keep both visible and focus the front view.
2. Have an agent add a blue cube at the origin. Confirm that both views show it.
3. Have the agent move the cube one unit along the shared X-axis and change it to red. Keep the cube within both cameras’ fields of view.
4. Verify that both views show a red cube at the same new world position. Its screen position may differ between views.
5. Zoom in on the front view. Verify that the top view keeps its original framing.
6. Have the agent remove the cube. Verify that it disappears from both views and that neither camera moves during removal.

## Open questions

- Should users be able to link selection, visibility filters or playback time across views?
- What happens to the environment when its last window closes?
- Which rendering approach best supports multiple views?
