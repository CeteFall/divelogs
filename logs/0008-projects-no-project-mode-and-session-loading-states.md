# 0008 — Project Support, No-Project Mode, Fresh Launch & Session Loading States

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Added first-class **Project** management (including **No Project** mode), switched app launch and `⌘N` to always open a clean new session draft instead of auto-loading the previous session, and introduced distinct skeleton loading states for both initial daemon sync and per-session event loading.

## Changes

### Layer 0 — `dive-proto`
- Added `ProjectEntry { id, name, path }` and extended `RuntimeSettingsSnapshot` with `projects` and `active_project_id: Option<String>` (`None` = **No Project** mode).
- Added `LocalIpcRequest::{SelectProject, AddProject, RemoveProject}` returning `LocalIpcResponse::RuntimeSettings`.

### Layer 3 — `dive-server`
- Persisted `projects` and `active_project_id` in `.dive/runtime.json` (`0600`), automatically seeding the daemon's launch directory as the initial project on first boot.
- Enforced per-thread project execution in `run_local_prompt_streaming`:
  - Threads bound to a project (`worktree: Some(path)`) execute coding tools strictly inside that project directory under the active `SandboxMode`.
  - Threads in **No Project** mode (`worktree: None`) run with an empty tool registry and project-free assistant prompt so local directories are never touched unexpectedly.

### Layer 4 — `dive-ui`
- **Fresh Session on Launch**: removed auto-selection of the previous thread on startup; launching Dive or pressing `⌘N` starts a clean draft session (`active_thread: None`) that creates a persisted thread bound to the active project (or `None` in No Project mode) on first send.
- **Unmistakable Loading vs. Empty States**:
  - Sidebar renders subtle pulsing skeleton bars until `initial_sync_done` instead of flashing `"No sessions yet"`.
  - Switching to an existing thread sets `loading_thread = Some(tid)` and renders pulsing message skeleton blocks + spinning loader (`"Loading session..."`), clearly distinct from both a fresh new session and a loaded empty thread.
- **Project & No Project UI (Unified & Grouped Sidebar)**:
  - Removed restrictive sidebar filtering: all sessions across all projects and `No Project` remain visible together by default (mixed chronological list with subtle per-row project tags).
  - Added configurable **Project grouping** (`Settings -> General -> Sidebar` switch + quick folder icon toggle in the sidebar header) to switch between unified mixed sessions and collapsible per-project folder groups (each with a `+` new-session icon, plus a `No Project` group and an `Other Folders` fallback so no session is ever hidden).
  - Added clickable Project Breadcrumb (`<Project> / <Title>`) in the top header bar and floating Project Switcher popover (`No Project`, registered projects with session counts, and **`Add project...`** opening the native macOS Finder folder picker via `cx.prompt_for_paths`).
  - Composer toolbar adapts cleanly in `No Project` mode, showing a quiet `No Project` context indicator instead of a workspace sandbox selector.
- **Multiplayer-Aware Speech Bubbles**:
  - Unified human messages across both `Subtle` and `Standard` views into `render_user_bubble(author, content)`: local user's messages align right (`rounded(16px)` with subtle top-right tail), while remote Ocean peers align left with an accent dot and resolved `display_name` (or short `WhaleId`), visually distinct from AI replies and tool rows.

## Verification

- `cargo build -p dive-cli -p dive-ui`: zero warnings.
- `cargo test --workspace`: all 22 tests pass, including project seeding, adding, switching to `No Project` mode, persistence across daemon restarts, and removal.
- Smoke launch of `dive-ui`: clean startup with zero stderr output.
