# 0025 — T3-Style New Session Project Picker Modal (MRU Sorting & Ordered Pins)

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Added a centered T3-style **New Session Project Picker** modal in `dive-ui` with persisted MRU sorting, order-preserving project pinning, live search filtering, and fast keyboard shortcuts:

1. **Persisted Ordered Pins & MRU Sorting (`crates/dive-ui/src/appearance.rs`)**:
   - Added `pinned_projects: Vec<String>` and `project_last_used: BTreeMap<String, i64>` to `AppearanceConfig` (`~/.dive/appearance.json`).
   - Implemented `ordered_projects()` so pinned projects stay locked at the top in exact pinned insertion order (keeping `⌘1`–`⌘9` muscle memory stable across project switches), while unpinned projects sort by most recently used descending (updated automatically when starting sessions, switching projects, or submitting prompts).

2. **T3-Style Floating Picker Modal & Keyboard Shortcuts (`crates/dive-ui/src/app/overlays.rs`, `app/actions.rs`, `app/mod.rs`, `app/sidebar.rs`, `app/workspace.rs`, `app/helpers.rs`)**:
   - Wired `⌘N`, sidebar `+`/new-session button, and topbar new-session button to open/toggle the centered modal (`render_new_session_modal`) with auto-focused `Search...` input, colored project monogram badges, `Current · Local · <path>` subtitles, per-row clickable `Pin` toggle, `⌘1`–`⌘9` shortcut keycaps, dedicated `No project` row (`⌥⌘N`), `Add project folder...` action, and bottom keyboard hint bar.
   - Added full keyboard navigation inside the modal (`↑`/`↓`/`Tab`, `Enter`, `⌘1`–`⌘9`, `⌘P` to toggle pin on the highlighted project, `Backspace` when query is empty, `Esc`) plus global `⌥⌘N` (`NewNoProjectThread`) to start a `No project` session directly.

## Verification

- `cargo fmt --check && cargo test -p dive-ui && cargo clippy -p dive-ui --all-targets -- -D warnings`: zero warnings, all 14 `dive-ui` tests passing (including `ordered_projects_preserves_pin_order_and_sorts_unpinned_by_mru`).
