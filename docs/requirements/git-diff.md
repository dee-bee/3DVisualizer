# 3D Git diff

The first visualization lets a user compare file revisions from pasted Git output in [Analysis Mode](build-and-analysis.md).

## DIFF-01 · Paste a Git diff

Accept standard unified text output from `git diff` and identify the changed files, additions and deletions.

**Acceptance check** — Paste a real two-file diff with an insertion in one file and a deletion in the other. Verify both paths and compare the changes in each file with the pasted patch.

## DIFF-02 · Show revisions and connections

Display before and after revisions as translucent layers separated in 3D space. Draw connectors between corresponding changes so users can trace a change across layers. A pasted patch may contain only excerpts of a file.

**Acceptance check** — Paste a diff that replaces two separated blocks in one file. Verify that both layers are visible through their overlap and that each changed block connects to its own counterpart when viewed in profile.

## DIFF-03 · Explore the comparison

Users can rotate, zoom and navigate the scene to inspect changes from different angles.

**Acceptance check** — Rotate from a face-on view to a side view, zoom in on one connector and return to an overview without reloading the diff.

## DIFF-04 · Narrow the comparison

Users can select a subset of files and focus the comparison on those files.

**Acceptance check** — Paste a three-file diff and select two files. Confirm that only those files and their connectors remain in the comparison. Restore all three without pasting again.

## Open questions

- How should the layers mark gaps where Git omitted unchanged lines?
- How should connectors represent a pure insertion or deletion with no matching block on the other layer?
