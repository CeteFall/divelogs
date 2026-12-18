# 0020 — Real PTY Terminal, Appearance Themes, Font Controls, Settings Redesign & Sidebar Ergonomics

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Upgraded `dive-ui` with a genuine interactive PTY terminal, dialect-inspired themes, independent font management, reorganized Settings, and polished T3-matched sidebar/composer ergonomics:

1. **Real PTY Terminal (`crates/dive-ui/src/terminal.rs`, `app/panels.rs`)**:
   - Replaced the command-line wrapper with a real pseudo-terminal powered by `portable-pty 0.9` + `vt100 0.18`.
   - Supports full interactive shell sessions (`$SHELL`), ANSI color/style rendering, dynamic grid resize, raw keyboard/Ctrl sequences, and clean process teardown.

2. **Appearance Themes, Independent Fonts & Reorganized Settings (`crates/dive-ui/src/appearance.rs`, `app/settings.rs`)**:
   - Added dialect-inspired built-in themes with live switching and persisted appearance configuration.
   - Added independent **UI**, **Code Block**, and **Terminal** font family and size controls with both system font browsing and arbitrary custom font input.
   - Reorganized Settings into clean, logical sections (Appearance, Providers & Models, Workspace & Sandbox, Keybindings, Ocean & Peers).

3. **T3-Aligned Sidebar, Settled Flow & Context Menus (`crates/dive-ui/src/app/sidebar.rs`, `actions.rs`, `overlays.rs`)**:
   - Immediately creates and displays a new session in the sidebar on the first submitted prompt instead of waiting for model completion/title generation.
   - Aligned `Settled` grouping, unread/read state tracking, and smooth slide animations when sessions move between `Working`, active, and `Settled` sections; removed intrusive cross-window settle banners.
   - Replaced per-row three-dot buttons with right-click context menus featuring automatic viewport-edge clamping so menus never clip off-screen.
   - Eliminated startup sidebar latency when loading persisted sessions on restart.

4. **Model/Provider/Favorites Popover & Calm Bottom Telemetry Bar (`crates/dive-ui/src/app/overlays.rs`, `workspace.rs`)**:
   - Built a searchable Model & Provider picker popover with a dedicated **Favorites** tab and an interactive **Reasoning Effort** slider.
   - Added a low-contrast, DeepSeek-Harness-inspired telemetry strip below the composer showing turns/steps, throughput, token usage, cache hit ratio, and context budget utilization without competing for visual attention.

## Verification

- `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace`: zero warnings, all 49 tests passing.
