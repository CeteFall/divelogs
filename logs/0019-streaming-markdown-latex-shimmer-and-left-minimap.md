# 0019 — Streaming Markdown & LaTeX Renderer, T3 Shimmer Working Stack, Left Turn Minimap & Icon-Only Actions

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Polished the workspace conversation UX in `dive-ui` to eliminate mid-stream typography jumps and add rich live Markdown + LaTeX rendering:

1. **Dynamic Streaming Markdown & LaTeX Math (`crates/dive-ui/src/markdown.rs`)**:
   - Built a zero-extra-dependency, streaming-safe Markdown + LaTeX renderer powered by GPUI 0.3 `StyledText` + `HighlightStyle`:
     - Block elements: ATX headings (`H1`–`H6`), fenced code blocks (` ``` ` / `~~~`, streaming-safe while unclosed, with syntax highlighting and an icon-only copy button), GFM pipe tables, blockquotes, nested ordered/unordered/task lists, horizontal rules, and display math (`$$...$$` / `\[...\]`).
     - Inline formatting: `**bold**`, `*italic*`, `***bold italic***`, `~~strikethrough~~`, `` `inline code` `` pills, `[label](url)` links, and inline LaTeX (`$...$` / `\(...\)`) with Unicode Greek/operators/superscripts/subscripts.
     - Structured GPUI Display Math AST renderer supporting vertical stacked fractions (`\frac`), radicals (`\sqrt`), stacked limits on big operators (`\sum`, `\prod`, `\int`, `\lim`), sub/superscripts, and matrices/cases (`pmatrix`, `bmatrix`, `cases`, `aligned`).
   - Wired into both persisted `AssistantMessage` bubbles and live streaming answers.

2. **T3-Style Calm Shimmer Working Stack & Inline Brief (`crates/dive-ui/src/app/workspace.rs`, `icons.rs`)**:
   - Added T3-matched icons: `Icon::Brain` (thinking/brief), `Icon::Hammer` (merged tool summary), and per-tool action icons (`Eye` for `read_file`, `Terminal` for `run_command`, `Search` for `search_text`, `Folder` for `list_dir`/`find_files`, `Pencil` for `write_file`).
   - Replaced noisy live tool expansion with a calm T3-style working stack: `Working for ...` header + hairline divider, single-line completed tool summary (`🔨 Ran ... · brief…` with `.whitespace_nowrap()` + `.truncate()`), single-line `🧠` brief/reasoning preview, and a bottom active row (`👁 Read ...` or `🧠 Thinking`) animated with a smooth left-to-right `StyledText` shimmer glow (`shimmer_text`).
   - Held short single-line pre-tool narration inline in `text_xs()` during active tool turns so no mismatched `text_sm()` line pops out mid-stream.
   - Merged persisted `render_tool_group` into a strictly single-line `▸ 🔨 <summary> [· N failed] [· brief…]` row with zero unexpected line wrapping.

3. **Left-Edge Per-Turn Navigation & Icon-Only Copy Buttons**:
   - Moved `render_turn_minimap` to the left edge (`left(px(10.0))`) with left-aligned ticks and right-popping hover previews, avoiding any conflict with the right-side Workspace Context Card.
   - Simplified message hover Copy buttons (and code-block copy buttons) to crisp icon-only controls (`Icon::Copy` → emerald `Icon::Check`).

## Verification

- `cargo build --workspace && cargo test --workspace`: zero compiler warnings, all 35 tests passing across all 12 crates (including `markdown::tests::parses_streaming_markdown_and_latex_blocks_without_panicking`).
- Smoke-launched `./target/debug/dive-ui` against the local `.dive/` daemon cleanly.
