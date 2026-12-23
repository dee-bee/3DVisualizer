# 3DVisualizer requirements

Use the files in this directory on the `docs/requirements` branch of `dee-bee/3DVisualizer` as the shared working draft. Start here when continuing a design discussion in another chat.

| Topic | IDs | Scope |
| --- | --- | --- |
| [Window management](window-management.md) | WIN | Multiple windows, movement, resizing and dynamic menus |
| [Shared 3D environments and independent views](shared-views.md) | VIEW | Shared model state, independent cameras and automatic updates after agent edits |
| [Build and Analysis modes](build-and-analysis.md) | MODE | Development, agent sessions, feature review and browser-based analysis |
| [3D Git diff](git-diff.md) | DIFF | Pasted patches, revision layers, connectors, navigation and file selection |

## Updating the draft across chats

1. Read the latest relevant files from GitHub on `docs/requirements` before editing. A chat transcript or downloaded copy may be out of date.
2. Edit the relevant topic file. Keep existing IDs stable and give new requirements the next unused number in that topic. Include an observable acceptance check. Record unresolved choices under **Open questions**.
3. For a new topic, create a Markdown file with a distinct ID prefix and add a row to this index. Check related files for conflicting requirements.
4. For a direct update, use the file SHA from the version you read. If the file has changed, reread it and reconcile both edits before retrying. Never force-push over another thread’s work.
5. Read back the committed change and share the commit link in the chat.

Independent edits to different topics can go directly to this branch. For simultaneous work on the same file or changes spanning several topics, use a separate branch based on `docs/requirements` and open a pull request targeting `docs/requirements`. Review overlapping decisions even when Git can merge the text automatically.
