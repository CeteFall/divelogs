# 0021 — Security Hardening, 11-Crate Modularization & Smooth Streaming / Selection UX

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Completed

## Summary

Addressed architecture/security review findings across the workspace and eliminated streaming flicker, scroll fighting, and non-selectable chat text in `dive-ui`:

1. **Workspace Cleanup & Modularization (`Cargo.toml`, `AGENTS.md`, `dive-llm`, `dive-server`)**:
   - Removed the unused `dive-workspace` crate, tightening Dive to an **11-crate** acyclic DAG.
   - Split monolithic crate entrypoints into focused submodules:
     - `dive-llm`: `provider.rs`, `repair.rs`, `sse.rs`
     - `dive-server`: `config.rs`, `rpc.rs`, `local_ipc.rs`
   - Tightened zero-trust boundaries across `dive-auth`, `dive-net`, `dive-sandbox`, and `dive-server` (capability + repo scope enforcement, host tool approval hook, bounded RPC timeouts, and symlink-safe path confinement).

2. **Flicker-Free Streaming & Synchronous Scroll Pinning (`crates/dive-ui/src/app/workspace.rs`, `actions.rs`, `markdown.rs`)**:
   - Stabilized incremental Markdown inline parsing during streaming and removed the stray streaming cursor bar.
   - Replaced async `scroll_to_bottom()` races in animation ticks with synchronous pre-paint pinning inside `render_conversation_column`, fixed double-counted scroll deltas, added axis-locked scrolling (`.restrict_scroll_to_axis()`), and added a floating circular jump-to-bottom (`↓`) button whenever the user scrolls up during streaming.

3. **Native I-Beam Selection, Calm Toasts & Material File Badges (`crates/dive-ui/src/selectable_text.rs`, `markdown.rs`, `icons.rs`)**:
   - Built `selectable_text.rs` on GPUI `TextLayout` + `CursorStyle::IBeam`, supporting drag selection across paragraphs and code blocks, word/paragraph multi-click selection (English identifiers & CJK), theme-matched highlight, and `⌘C` copy.
   - Replaced full-width bright status banners with compact, calm top-right floating toast pills (no layout shift).
   - Muted inline link colors to calm teal, neutralized inline code pills, and rendered clickable file references with Material-style file-type SVG icons and `filename.ext · Lstart–end` formatting.

## Verification

- `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace`: zero warnings, all 49 tests passing (including `selectable_text::tests::*`, `markdown::tests::parses_file_links_with_line_ranges_and_material_icons`, and `markdown::tests::stabilizes_partial_streaming_inline_markdown`).
