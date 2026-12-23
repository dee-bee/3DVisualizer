# Build and Analysis modes

Build and Analysis describe two workflows. They do not require a mode switch in the application. The first milestone is a [3D Git diff](git-diff.md) that users can explore with their own data.

## MODE-01 · Build reusable visualizations

Developers and Codex CLI use GitHub Codespaces as the primary development environment. Build the browser application with modern JavaScript, Vue, Vite and Three.js. Keep visualization logic independent of the data source so the same code works with development samples and user input.

**Acceptance check** — In a Codespace, run the app with Vite. Load a sample diff, then supply the same diff through the clipboard. Verify that the same visualization shows identical changes. Build the production site from the same source.

## MODE-02 · Inspect the running app remotely

In Build Mode, Codex uses Playwright CLI to run JavaScript in the page, inspect the DOM, interact with the visualization and capture screenshots. Developers can observe and control the remote browser through the Playwright dashboard on a forwarded port.

**Acceptance check** — Have Codex inspect a control, read page state with JavaScript, rotate the scene and capture the result. Open the dashboard from a local browser, observe the rotation and take control to zoom the same view.

## MODE-03 · Independent agent sessions

Agents can work concurrently in separate Playwright browser sessions. Each agent directs commands to its own session.

**Acceptance check** — Have two agents open different diffs at the same time. Reload one session and confirm that the other still shows its original diff and camera angle.

## MODE-04 · Review application changes

Follow GitFlow for application features. Maintain repository guidance for agents in `AGENTS.md`. Develop each feature on a branch from `develop`, check behavior and appearance before submission, and require human approval before merging into `develop`. Requirements edits follow the [separate documentation workflow](README.md).

**Acceptance check** — Inspect a feature branch and its pull request. Confirm the branch originated from `develop`, the PR targets `develop`, and the author checked functionality and visual output before submission. Verify human approval before merge.

## MODE-05 · Analyze data in a browser

Publish the built application on GitHub Pages. Users can supply data and explore published visualizations without running a development server, Codex, Playwright or an AI service. Creating or changing features remains a Build Mode activity for this milestone.

**Acceptance check** — With the Codespace stopped, open the published site in a fresh browser, paste a diff and interact with the scene without setting up development tools or providing AI credentials.
