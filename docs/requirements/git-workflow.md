# Git branching and release workflow

## GIT-01 · Use GitFlow

The 3DVisualizer project uses **GitFlow** as its branching and release workflow. Feature work, integration, releases, and hotfixes should follow GitFlow's branch roles rather than making routine feature changes directly on `main`.

**Acceptance check** — Project workflow documentation identifies the GitFlow branches (`main`, `develop`, `feature/*`, `release/*`, and `hotfix/*`) and contributors can follow it to choose the appropriate base and target for a feature, release, or hotfix.

**Scope note** — The existing `docs/requirements` branch remains the authoritative requirements workspace, with its separate editing and review process defined in [README.md](README.md). This requirement does not by itself create branches, change branch protection, or move requirements to `develop`.

## Open questions

- When should `develop` be established and what branch protections and automation should be used for each GitFlow branch?
