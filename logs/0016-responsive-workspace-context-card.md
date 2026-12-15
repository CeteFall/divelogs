# 0016 — Responsive Workspace Context Card & Top-Right Panel Controls

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Added a responsive **Workspace Context Card** anchored at the top-right of wide workspaces that automatically collapses into the top-right toolbar button when horizontal width is tight, alongside the cohesive 3-icon top-right layout (`Workspace Card`, `Bottom Terminal`, `Right Side Panel`).

## Changes

### Workspace Context Card (`crates/dive-ui/src/app/helpers.rs`, `crates/dive-ui/src/app/panels.rs`)
- **Host & Finder**: Displays the macOS computer name (`scutil --get ComputerName`) with a folder button that opens the active project in Finder.
- **Open in Editor**: Auto-detects installed macOS editors (`VS Code`, `Cursor`, `Zed`, `Antigravity`, `Windsurf`, fallback `Finder`), opens the active project with one click, and lets users cycle editors via the inline chevron.
- **Project Scripts**: Auto-detects runnable scripts from `package.json`, `Cargo.toml`, and `Makefile`; clicking any script opens the Bottom Terminal and executes it immediately.
- **Git Branch, Open PR, Commit & Push, and Changes Summary**:
  - Live Git branch name with one-click refresh.
  - Detects an open GitHub PR on the current branch via `gh pr view` (showing title, `#number`, and `Ready`/`Draft`/`Merged`/`Closed` badge; click opens PR in browser).
  - `Commit & push` opens Bottom Terminal and either runs `git push` (if working tree is clean) or pre-fills a signed `git add -A && git commit -s -S -m "" && git push` template ready for a message.
  - `Changes +N -M` shows live added/removed line totals and opens the Right Side Panel directly on the `Changes` tab.

### Responsive Docking & Top-Right 3-Icon Bar (`crates/dive-ui/src/app/mod.rs`, `workspace.rs`, `overlays.rs`, `icons.rs`)
- Added `Icon::WorkspaceCard`, `Icon::PanelBottom`, `Icon::Laptop`, `Icon::Code`, `Icon::GitPullRequest`, and `Icon::GitCommit`.
- Tracks live viewport width in `DiveApp::render`: when available workspace width (excluding sidebar and open right side panel) is `>= 1140px`, the card docks cleanly at top-right without colliding with chat messages; when narrower, it hides automatically and collapses into the top-right `WorkspaceCard` toggle button (which opens the card as a floating popover with `.occlude()` backdrop).

## Verification

- `cargo build --workspace` and `cargo test --workspace` pass with zero warnings across all 12 crates.
- Smoke-launched `./target/debug/dive-ui` cleanly.
