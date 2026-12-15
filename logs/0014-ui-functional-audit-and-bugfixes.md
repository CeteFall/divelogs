# 0014 — UI/UX Functional Audit, Live E2E Verification & Bug Fixes

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Conducted a comprehensive functional & UX audit across all recently added `dive-ui` features (sidebar search, action menu, minimap navigation, bottom terminal, right side panel, custom keybindings, `@`/`$`/`/` triggers, and streaming composer controls), fixing 8 concrete interaction defects and verifying end-to-end streaming over the local Unix IPC daemon.

## Fixes

1. **Red Stop Button Live Turn Cancellation** (`crates/dive-ui/src/ipc_client.rs`, `crates/dive-ui/src/app.rs`):
   - Added cooperative cancellation (`Arc<AtomicBool>`) with 200ms read-timeout polling in `IpcClient::call_streaming` (`StreamCallOutcome::Completed` / `Cancelled`).
   - Clicking the red Stop button (`composer-send-btn` while `sending_prompt == true`) now aborts the active stream cleanly within ≤200ms instead of being a no-op.
2. **Live Scroll Tracking for Right-Edge Turn Minimap** (`crates/dive-ui/src/app.rs`):
   - Attached `.on_scroll(cx.listener(|_, _, _, cx| cx.notify()))` to `workspace-scroll` so the right-edge horizontal-dash minimap updates active turn highlights in real time during mouse wheel / trackpad scrolling.
3. **Accurate Cursor Positioning on Sidebar `...` Menu** (`crates/dive-ui/src/app.rs`):
   - Captured `ev.position.y` on `...` click (`thread_menu_y`, clamped to viewport) so `thread-action-popover` opens next to the clicked session row instead of jumping to fixed `top: 86px`.
4. **Horizontally Scrolled `TextInput` Click Placement & Compact Sizing** (`crates/dive-ui/src/text_input.rs`):
   - Persisted `last_scroll_x` during paint and applied it in `index_for_mouse_position` and `character_index_for_point` so clicking inside long scrolled prompts or search text places the caret accurately.
   - Added `TextInput::compact()` (`text_xs`, `18px` line height, `py_0p5`) for the sidebar `Search` bar and Bottom Terminal input so text never clips vertically.
5. **Bottom Terminal Hardening & Command History** (`crates/dive-ui/src/app.rs`):
   - Added `↑` / `↓` command history navigation (`terminal_history`, `terminal_history_idx`) wired to `terminal_input`'s `InputNavEvent`.
   - Switched shell command wrapper to multiline `{\n<cmd>\n} 2>&1` so commands with trailing `# comments` never break shell syntax.
   - Updated `stop_terminal_command` to terminate child process trees (`pkill -TERM -P <pid>` + `kill -TERM <pid>`) without leaving orphan subprocesses.
6. **Autocomplete & Popover Overlay Polish** (`crates/dive-ui/src/app.rs`):
   - Made `@`/`$`/`/` candidate list scrollable (`max_h(236px)`, `overflow_y_scroll`), added `.occlude()` + `stop_propagation`, and adjusted bottom offsets when image attachment thumbnails are present.
7. **Project Skills Sync on Direct Submit** (`crates/dive-ui/src/app.rs`):
   - Refreshed `skills_cache` synchronously when switching projects before `expand_skills_in_prompt` so `$custom-skill` works even when submitted directly without opening autocomplete.
8. **Custom Keybinding Conflict Safety (`cmd-k`)** (`crates/dive-ui/src/app.rs`):
   - Only bind the fallback `cmd-k` alias for `FocusComposer` if the user has not assigned `cmd-k` to another customizable action in `keybindings.json`.

## Verification

- `cargo test --workspace` (35 passed, 0 failed, 1 live-env ignored) and `cargo build -p dive-cli -p dive-ui` with **zero warnings** in `dive-ui`.
- Verified terminal wrapper across `# comments`, `cd` tracking, and non-zero exit codes.
- Verified live `dive` daemon over Unix IPC (`get_runtime_settings`, `create_thread`, `send_prompt_stream` streaming 15 chunks end-to-end, `list_threads` `updated_at` refresh, and `delete_thread` cleanup).
- Smoke-launched `./target/debug/dive-ui` cleanly with zero startup panics.
