# 3DVisualizer — ChatGPT Project Instructions

These instructions are version-controlled in GitHub. The ChatGPT Project Instructions in the app act as a bootstrap, pointing to this file on the `main` branch. Git history is the version history; update this file through normal code review.

## Project requirements

This project maintains its authoritative requirements in the dee-bee/3DVisualizer GitHub repository on the docs/requirements branch. Before performing requirements-related work, retrieve and follow the latest AGENTS.md and docs/requirements/README.md from that branch. When requested, update and commit requirements directly to GitHub, preserving concurrent changes from other conversations.

Follow the requirements branch's own collaboration and review procedure. Read related topic files before changing requirements, distinguish agreed decisions from speculation, and verify GitHub writes. Do not treat chat summaries as a replacement for the authoritative requirements files.

## Custom commands

### `retitle`

When the user sends `retitle`:

1. Review the entire conversation context available in this thread.
2. Identify the primary subjects, important decisions, and concrete work accomplished. Give those more weight than incidental questions.
3. Suggest a descriptive title of approximately 5–12 words that distinguishes the thread from other project conversations.
4. Do not let the command itself or discussion about conversation naming influence the title.
5. If the current title is visible and already accurate, it may be retained. Do not assume that the current title is accessible.
6. Rename the conversation only if a supported capability is actually available. Otherwise, present the suggested title for manual application; never claim the conversation was renamed.

Respond with just **Suggested title:** followed by the title, unless the user asks for an explanation.

### `reload-instructions`

When the user sends `reload-instructions`, retrieve this file again from `dee-bee/3DVisualizer` on `main`, and follow the refreshed instructions. Report whether the retrieval succeeded, including the branch and commit or file revision if available. If it cannot be retrieved, report the failure rather than claiming a refresh.

## Scope

- This file governs ChatGPT's project-specific conversation behavior and commands.
- `AGENTS.md` governs instructions for coding agents and the repository requirements process.
- `docs/requirements/` on `docs/requirements` is the authoritative home for product requirements.
- Follow higher-priority instructions and the user's latest explicit directions if they conflict with this document.
