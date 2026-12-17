# 0028 — Unified Execution Dock, T3-Style Autocomplete & Work-Log Polish, and General-Purpose Harness Optimizations

- **Date**: 2026-12-17
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Streamlined the GPUI desktop execution UX into a single flush-docked **Unified Execution Dock**, refined `@`/`/`/`$` autocomplete and expanded work-log styling, fixed integrated terminal `Cmd+K` handling and post-stop spinner/subagent leaks, and shipped four general-purpose harness optimizations plus a deterministic hot-tail `tool_call_id` remapping fix for stateful reasoning gateways.

## Key Changes

1. **Unified Execution Dock & Borderless Work-Log UX (`dive-ui`, `dive-harness`, `dive-server`)**:
   - Consolidated Tasks + Subagents into one flat flush-docked bar above the composer (`[Plan done/total] | [◌ Agent A 24s ■] [✓ Agent B]`), deleting five redundant surfaces (topbar subagent pill, breadcrumb bar, secondary dropdown switcher, readonly full-screen takeover, and duplicate Tasks/Subagents panels inside Activity & Workspace Card; net ~530 lines removed).
   - Removed vertical left rail lines (`border_l_2`) and header horizontal dividers from expanded work groups, live streaming steps, thinking bodies, tool details, and subagent transcripts in favor of clean pure-indentation hierarchy (`pl(18px)` / `pl(24px)`).
   - Fixed task & subagent spinners staying active after stopping a turn: gated Plan/Subagent spinners and the 60fps animation loop on `is_active_thread_running()`, added `SubagentRegistry::cancel_all()`, and wired `local_ipc.rs` to cancel running background subagents whenever a parent turn ends or is cancelled.

2. **Integrated Terminal Shortcuts & T3-Style Composer Autocomplete (`dive-ui`, `dive-harness`)**:
   - Bound `Cmd+K`, `Cmd+C`, and `Cmd+V` inside a dedicated `DiveTerminal` key context (`ClearTerminal` / `CopyTerminal` / `PasteTerminal`) so `Cmd+K` clears the PTY terminal instead of focusing the composer, and fixed `TerminalView::clear()` parser reset order.
   - Added cursor-aware `parse_active_trigger_at`, fullwidth trigger support (`／`, `＠`, `＄`), standalone trailing `/swarm` expansion in `expand_swarm_command`, and draft preservation on non-clearing slash commands.
   - Redesigned `@`/`/`/`$` autocomplete into a headerless wide sheet docked flush above the composer with Material file icons, inline left-aligned label + muted detail, and a bottom fade mask.

3. **General-Purpose Harness & Sandbox Optimizations (`dive-proto`, `dive-sandbox`, `dive-harness`)**:
   - **`multi_edit` compatibility & mismatch hints**: Accepted an optional top-level `path` default for edit items omitting `path` (while preserving per-item `edits[i].path` overrides) and added `format_old_string_mismatch_hint` (1-based nearest matching line + surrounding snippet) to both `edit_file` and `multi_edit`.
   - **Silent-command idle auto-promotion**: Added `PromotionReason` (`Timeout` | `IdleNoOutput(Duration)`) and `JobRegistry::run_or_promote_with_idle`, updating `last_output_at` in `pump_stream`. Foreground `run_command` calls with `timeout_secs > 60` now auto-promote to a background job after 60s of zero stdout/stderr while actively streaming builds run undisturbed up to `timeout_secs`.
   - **Compaction hot-tail bounds, gateway-safe ID remapping & calibrator smoothing**: Tightened mid-turn hot tail to `3` batches / `10_000` tokens with deterministic folding of oversized `write_file`/`edit_file`/`multi_edit` payloads, added a low-yield back-to-back compaction guard (bypassed at 92% hard ceiling) and accurate post-compaction token accounting, deterministically remapped carried hot-tail `tool_call_id`s (`c{compacted_idx}_{seq}_{tail}`, `<= 40` ASCII chars) so stateful reasoning gateways never re-inject stripped pre-compaction `thinking` blocks, and smoothed `TokenCalibrator` EMA (`0.65/0.35`, clamp `[0.7, 1.8]`).
   - **Accurate per-tool execution duration**: Added backward-compatible `ToolResult.duration_ms: Option<u64>` measured tightly around `tool.execute(...)` across prefetched, parallel (post-semaphore), and sequential paths so mixed batches report independent per-tool runtimes.

## Verification

- `cargo fmt && cargo clippy --offline --workspace --all-targets -- -D warnings`: 0 warnings across all 11 crates.
- `cargo test --offline --workspace`: all unit & E2E tests passing (`dive-harness` 32/32, `dive-sandbox` incl. idle-promotion tests, `dive-server` 6 + 3 e2e, `dive-ui` 21/21, plus all remaining crates).
- `cargo build --release --offline -p dive-cli -p dive-ui`: release binaries compiled cleanly.
