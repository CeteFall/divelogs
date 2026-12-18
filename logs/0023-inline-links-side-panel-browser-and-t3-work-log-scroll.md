# 0023 — Inline Links, Integrated Side-Panel Browser & T3-Style Work Log Scroll

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Upgraded `dive-ui` link rendering, added a native macOS integrated Side Panel browser with configurable open behavior, and refined the collapsible Thinking & Work Log layout and nested scroll behavior to match T3 Code ergonomics:

1. **Rich Inline Link Rendering & Click Hitboxes (`crates/dive-ui/src/markdown.rs`, `selectable_text.rs`, `app/workspace.rs`)**:
   - Upgraded the Markdown inline parser to handle nested emphasis inside link labels (`[**Title**](url)`), balanced parentheses in URLs, optional link titles, `<https://...>` autolinks, and bare URLs.
   - Added smart title formatting (e.g., `owner/repo#42` for GitHub issues/PRs, clean domain/path fallbacks) and automatic title resolution from `web_search`/`web_fetch` outputs and live browser page titles, paired with inline Globe/GitHub icons.
   - Fixed multi-line wrapped link hitboxes, modifier-aware link clicks, and hover URL previews.

2. **Native macOS Side Panel Browser & Link Settings (`crates/dive-ui/src/browser.rs`, `app/panels.rs`, `app/settings.rs`, `appearance.rs`)**:
   - Added a native macOS `WKWebView` embedded via GPUI 0.3 `NativeView` under a dedicated **Browser** tab in the right-hand side panel, complete with Back/Forward/Reload/External-Open toolbar, editable URL bar, live progress bar, `WKUIDelegate` handling for `target="_blank"`, and drag-resizable side-panel width.
   - Added persisted link-open settings in `~/.dive/appearance.json` and Settings → General (`link_open_target`: `SidePanel` default vs `DefaultBrowser`; `cmd_click_inverts_link_target`: `true` default so `⌘+Click` opens in the alternate target).

3. **Borderless Two-Level Collapsible Thinking/Work Log & Nested Scroll Chaining (`crates/dive-ui/src/app/workspace.rs`, `app/mod.rs`, `app/actions.rs`, `app/helpers.rs`, `appearance.rs`)**:
   - Interleaved chronological `LiveWorkEntry` thinking bursts (`🧠`) and tool/command rows (`>_`) inside both live `Working for ...` and finished `Worked for ...` groups, each independently expandable into a bounded `max_h(240–260px)` viewport.
   - Removed heavy outer borders/boxes on expanded thinking, tool output, work-group lists, and standalone `Thought process` blocks in favor of clean borderless indentation.
   - Fixed GPUI 0.3 nested scroll double-scrolling by tracking per-container `ScrollHandle` instances and attaching `handle_nested_scroll` in `.on_scroll(...)`: inner containers consume wheel events exclusively while scrollable in the wheel direction, then seamlessly chain propagation to parent/outer scroll containers once top or bottom is reached.
   - Changed `Working` to default collapsed (`working_expanded: false`) and persisted the user's last expand/collapse preference in `~/.dive/appearance.json`.

## Verification

- `cargo test -p dive-ui`: 13/13 passing (including nested scroll boundary chaining, link parsing/smart titles, browser URL normalization, and persisted appearance defaults).
- `cargo clippy -p dive-ui --all-targets -- -D warnings && cargo fmt --check`: zero warnings.
