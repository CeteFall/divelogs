# 0011 — Workspace Panels (Bottom Terminal & Git Changes), Custom Keybindings, Hover Metadata & Turn Minimap

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Completed a major `dive-ui` workspace ergonomics milestone adding an integrated **Bottom Terminal (`⌘J`)**, a **Right Side Panel** (Git Changes / Diff viewer + Session Tool Activity), **live customizable keyboard shortcuts**, **message hover Copy + local timestamp footers**, a **right-edge horizontal-dash turn minimap rail**, and fixing overlay click-through occlusion bugs on the sidebar `...` menu while removing the redundant top-right `...` button.

## Changes

### Popover Hit-Testing & Header Cleanup (`dive-ui`)
- Fixed the sidebar `...` menu reopening on a second click by adding `.occlude()` and `cx.stop_propagation()` to all floating overlay backdrops (`thread-menu-backdrop`, `composer-popover-backdrop`, `project-menu-backdrop`, `settings-modal-backdrop`, `image-lightbox-backdrop`).
- Removed the redundant top-right `...` menu button from the conversation header and replaced it with monochrome icon toggles for the **Bottom Terminal** (`Icon::Terminal`) and **Right Side Panel** (`Icon::PanelRight`).

### Message Hover Actions & Timestamps
- Added `render_message_meta_row` beneath every `UserMessage` and `AssistantMessage` across both `Subtle` and `Standard` layouts with zero layout shift (`opacity` reveal on hover):
  - One-click **Copy** button (`Icon::Copy` → green `Icon::Check` `"Copied"` for 1.6s).
  - Formatted local timestamp (`HH:MM` for today, `MM/DD HH:MM` for earlier dates).

### Integrated Bottom Terminal (`⌘J`)
- Added an interactive bottom terminal panel below the composer scoped to the active project directory:
  - Toggleable via customizable shortcut (`⌘J` default) or top-right terminal icon.
  - Executes shell commands asynchronously via `/bin/zsh -lc`, tracks working directory changes (`cd`) across commands, streams output live into a monospace (`Menlo`) scrollable viewport, supports `clear` and stopping running commands, and automatically refreshes the Git Changes panel on completion.

### Right Side Panel (Changes & Activity)
- Added a collapsible 340px right side panel (`⌘⇧B` default or top-right panel icon) with two tabs:
  - **Changes**: live Git branch, working-tree file status (`git status --porcelain`), `+N / -M` line counts (`git diff --numstat`), and color-coded unified diff viewer (including untracked files).
  - **Activity**: chronological inspection of tool invocations and tool results from the active session.

### Customizable Keybindings ([keybindings.rs](https://github.com/CeteFall/dive/blob/main/crates/dive-ui/src/keybindings.rs))
- Added `KeybindingStore` persisted to `<data_dir>/keybindings.json` covering 10 workspace actions (`NewThread`, `ToggleSidebar`, `ToggleTerminal`, `ToggleSidePanel`, `ToggleSettings`, `FocusComposer`, `ToggleMessageStyle`, `PrevThread`, `NextThread`, `RefreshDaemon`).
- Upgraded `Settings → Keybindings` with click-to-record live `KeyDownEvent` capture, automatic conflict deduplication, live GPUI re-binding (`cx.clear_key_bindings()` + `KeyBinding::load(...)`), per-action reset, and **Reset All**.

### Right-Edge Horizontal-Dash Turn Minimap Navigation
- Refactored `workspace-scroll` so conversation events are direct children of `ScrollHandle`, enabling exact `scroll_to_top_of_item(idx)` navigation and viewport visibility tracking via `bounds_for_item(idx)`.
- Added a floating right-edge vertical rail of horizontal rounded dashes (`14×3px`), lighting up currently visible/active turns in crisp silver-white against muted dark-gray off-screen turns, with a hover preview tooltip (`#N · <prompt>`) and one-click jump.

## Verification

- `cargo test --workspace`: all 31 tests pass (including `dive-ui::keybindings::tests::keybinding_store_persists_overrides_dedups_conflicts_and_resets`).
- `cargo build -p dive-cli -p dive-ui`: clean build, zero warnings on `dive-ui`.
