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

### Relative Last-Active Time on Session Rows (`crates/dive-ui/src/app.rs`)
- Added `format_relative_active_time` (`now` / `5m` / `1h` / `3d` / `2w` / `2mo` / `1y`) derived from `ThreadSummary.updated_at` (which `dive-store` updates on every appended event).
- Each sidebar session row now shows its compact relative active time right-aligned by default, seamlessly swapping to the `...` action menu trigger on hover (or while the menu is open) to keep the sidebar calm and uncluttered.

### Customizable Shortcut (`crates/dive-ui/src/keybindings.rs`)
- Added `KeybindingAction::SearchSessions` (default `cmd-f` / `⌘F`), wired to `FocusSessionSearch` (auto-expands the sidebar if collapsed and focuses the search bar) and editable in `Settings → Shortcuts`.

## Verification

- Added unit tests `app::tests::session_search_matches_title_project_path_and_id` and `app::tests::formats_compact_relative_active_time`.
- Verified `cargo test -p dive-ui` (5 passed, 0 failed) and `cargo build -p dive-ui` with zero warnings.
