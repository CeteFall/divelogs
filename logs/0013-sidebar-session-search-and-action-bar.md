# 0013 — Sidebar Session Search & Action Bar

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Added live **Session Search** and a streamlined sidebar action bar matching the compact `[ 🔍 Search ]  [ 📁 ]  [ 📝 ]` layout, along with a customizable `Search sessions` (`⌘F`) shortcut.

## Changes

### Sidebar Search & Action Bar (`crates/dive-ui/src/app.rs`, `crates/dive-ui/src/icons.rs`)
- Added `Icon::Search` and replaced the top sidebar controls with a dedicated action bar below the Dive brand header:
  - **Left (`flex_1`)**: inline borderless `sidebar_search_input` (`"Search"`) with magnifying glass trigger and one-click `×` clear button when active.
  - **Right**: `Icon::Folder` button to open/add a local project directory (available in both `Projects` and `Sessions` views) and `Icon::SquarePen` button to create a fresh session and focus the composer.
- Implemented live case-insensitive filtering (`thread_matches_search_query`) matching session titles, registered project names, worktree paths, and thread ID prefixes:
  - Works seamlessly across both `Projects` (auto-expanding matching groups and hiding unrelated groups) and `Sessions` views, as well as auto-expanding matching archived sessions.
  - Pressing `Enter` in the search input jumps straight into the first matching session and focuses the composer; pressing `Esc` clears the search and returns focus to the composer.

### Customizable Shortcut (`crates/dive-ui/src/keybindings.rs`)
- Added `KeybindingAction::SearchSessions` (default `cmd-f` / `⌘F`), wired to `FocusSessionSearch` (auto-expands the sidebar if collapsed and focuses the search bar) and editable in `Settings → Shortcuts`.

## Verification

- Added unit test `app::tests::session_search_matches_title_project_path_and_id`.
- Verified `cargo test --workspace` (34 passed, 0 failed, 1 live-endpoint ignored) and `cargo build -p dive-cli -p dive-ui` with zero warnings in `dive-ui`.
