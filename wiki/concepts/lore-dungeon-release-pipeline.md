---
type: concept
title: Lore Dungeon release pipeline
aliases: [release pipeline, distribution]
tags: [release, distribution]
status: stable
lang: en
created: 2026-11-17
updated: 2026-11-17
sources: ["[[lore-chess-repo-docs]]", "[[lore-bomber-repo-docs]]"]
related: ["[[lore-chess]]", "[[lore-bomber]]", "[[itch-io]]"]
---
# Lore Dungeon release pipeline

How both games ([[lore-chess]], [[lore-bomber]]) are built and published — one pattern, one
script per game ([[lore-chess-repo-docs]], [[lore-bomber-repo-docs]]).

## Shape
- **Code repo stays private** (it holds paid KayKit source files that may not be published).
- **Public releases repo** per game (`lore-chess-releases`, `lore-bomber-releases`) holds only build files.
- Every store points at the files of one GitHub Release.

| Platform | Channel | Install |
|---|---|---|
| macOS (Apple Silicon + Intel) | Homebrew tap `imahungover/tap` | `brew install --cask imahungover/tap/<game>` |
| Windows | Scoop bucket `ImAHungover/scoop-bucket` | `scoop install imahungover/<game>` |
| Linux | AppImage | download, make executable, run |
| All | [[itch-io]] (`imahungover.itch.io/<game>`) | download page; uploads with butler |

## Release steps
1. `tools/set_version.sh <version>` and commit.
2. `tools/release.sh notes.md`: runs tests → builds Mac, Windows, Linux → signs and **notarizes**
   the Mac app → tags the repo → creates the GitHub release → updates the Homebrew cask and the
   Scoop manifest → uploads to itch.io. Stops before building if anything is not ready.
- Release notes are kept as `builds/release-notes-<version>.md`.

## Open points
- Windows and Linux builds have not been tested on real machines.
- Lore Chess considers winget, Flathub and Steam (Steam is its next phase).
