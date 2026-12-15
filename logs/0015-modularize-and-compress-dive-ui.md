# 0015 — Modularize & Compress `dive-ui` Architecture

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Decomposed the 11,038-line monolithic `crates/dive-ui/src/app.rs` into 9 focused, single-responsibility modules under `crates/dive-ui/src/app/`, extracted shared GPUI UI primitives and generic IPC dispatch helpers, and eliminated all remaining workspace unused-dependency warnings — reducing `dive-ui` app code by **3,656 lines (-33.1%)** with zero behavioral changes.

## Changes

### Structured Module Layout (`crates/dive-ui/src/app/`)
- `mod.rs` — `DiveApp` state struct, GPUI actions/keybindings registration, constructor, and root `Render` composition.
- `ui_kit.rs` — Shared compact GPUI building blocks (`icon_btn`, `popover_card`, `section_heading`, `divider`, `settings_card`, `pill_switch`, `menu_row`).
- `helpers.rs` — Domain view enums, timestamp/relative-time formatting, session search matching, image attachment decoding/caching, and animation/streaming state.
- `actions.rs` — Generic `spawn_ipc` / `spawn_runtime_ipc` helpers collapsing 20+ repetitive async IPC handlers, plus daemon sync, thread CRUD, provider management, projects, Ocean ACLs, and `@`/`$`/`/` composer trigger logic.
- `panels.rs` — Integrated Bottom Terminal (`⌘J`) execution/history/rendering and Right Side Panel (`Changes` Git diff viewer + `Activity` timeline).
- `sidebar.rs` — Session search toolbar, `Projects`/`Sessions` view grouping, and thread rows with hover-reveal menus and relative active timestamps.
- `workspace.rs` — Top bar, conversation scroll feed, live-scroll right-edge turn minimap, unified `Standard`/`Subtle` event renderer, and composer bar.
- `settings.rs` — Settings modal and `General`, `Keybindings`, `Models`, and `Ocean & Dive` tabs using shared segmented controls and setting row helpers.
- `overlays.rs` — Floating popovers (thread `...` menu, provider/model/effort/sandbox popovers, `@`/`$`/`/` autocomplete, project switcher, image lightbox).

### Workspace Manifest Hygiene
- Removed unused `base64` dependency from `crates/dive-auth/Cargo.toml` and unused `dive-workspace` dependency entry from `crates/dive-server/Cargo.toml` and `[workspace.dependencies]` in root `Cargo.toml` (keeping `crates/dive-workspace` as an active workspace member crate).

## Verification

- `cargo build --workspace` and `cargo test --workspace` pass with **zero compiler/manifest warnings across all 12 crates**.
- Smoke-launched `./target/debug/dive-ui` cleanly with zero startup errors.
