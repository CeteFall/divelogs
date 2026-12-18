# 0018 — Harness Reliability, Unlimited Step Loop, Progress Briefs & Merged Tool Groups

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Problem Diagnosis

Inspecting a real multi-step repository analysis session in `.dive/dive.sqlite` surfaced four coupled issues across `dive-harness`, `dive-server`, and `dive-ui`:

1. **Frequent tool failures**:
   - `RunCommandTool` only accepted `{ program, args }` without a shell, forcing models to compose fragile `sh -c` wrappers; `grep`/`rg` returning exit code `1` on empty matches with empty stderr was unconditionally treated as `is_error: true`.
   - No built-in `find_files` or `search_text` workspace tools existed, and the 1-line system prompt omitted host OS context (causing BSD `find -printf` failures on macOS).
2. **Rigid 12-step hard cap**:
   - `HarnessEngine::max_steps` was hardcoded to `12`, aborting deep codebase analyses mid-turn with `MaxStepsExceeded(12)` and zero final answer.
   - `IpcClient::call_streaming` used a fixed 180s total turn deadline rather than an inactivity timeout.
3. **No progress brief before/during operations**:
   - When a model emitted assistant prose alongside `tool_calls`, `HarnessEngine` discarded `resp.content` completely and hardcoded `content: String::new()` in `events_to_messages`.
   - `ActiveStreamState` did not separate intermediate briefs from final answer streaming.
4. **Noisy unmerged tool timeline**:
   - Every `ToolInvoked` and `ToolCompleted` event rendered as its own row (`Ran run_command`, `run_command completed`, ...), producing 16–90+ rows per turn.

## Changes

### Layer 0 — `dive-proto`
- Added backward-compatible `#[serde(default, skip_serializing_if = "Option::is_none")] brief: Option<String>` to `ThreadEvent::ToolInvoked`.

### Layer 2 — `dive-harness`
- **Unlimited step loop (`crates/dive-harness/src/lib.rs`)**:
  - Replaced hardcoded `max_steps: 12` with `max_steps: Option<usize>` defaulting to `None` (aligned with `deepseek-harness` and T3 Code: runs until natural completion or user cancellation).
  - Added `.with_max_steps(Option<usize>)`; when an explicit cap is configured and reached, executes a final tool-less synthesis pass before returning `MaxStepsExceeded`.
  - Persisted `resp.content` as `brief` on the first `ThreadEvent::ToolInvoked` of each step and restored it in `events_to_messages`.
- **Upgraded tool suite (`crates/dive-harness/src/tools.rs`)**:
  - Upgraded `RunCommandTool` to accept a shell `command` string (with legacy `program`/`args` + automatic shell fallback), bounded output truncation (`24 KB`), and non-error handling for `exit_code == 1 && stderr.trim().is_empty()`.
  - Added pure-Rust sandboxed `find_files` and `search_text` tools (skipping `.git`, `target`, `node_modules`, `.dive`, returning clean non-error empty results).
  - Added default 400-line safe window + truncation hint to `read_file`.

### Layer 3 — `dive-server`
- Enriched the default coding harness system prompt with host OS guidance (e.g. macOS BSD userland note), preferred tool usage, and concise 1-sentence progress brief instructions before tool batches.

### Layer 4 — `dive-ui`
- **Inactivity stream deadline (`crates/dive-ui/src/ipc_client.rs`)**: Refreshed the 180s deadline on every received `StreamChunk`.
- **Merged expandable tool groups & briefs (`crates/dive-ui/src/app/{helpers,workspace,actions}.rs`, `icons.rs`)**:
  - Grouped consecutive `ToolInvoked` + `ToolCompleted` runs into a single collapsible T3-style summary row (`▸ Ran 5 commands and read 2 files`, plus subtle `· N failed` only when failures occur).
  - Clicking expands paired compact rows (`✓ Read Cargo.toml`, `✓ Ran git log --oneline -20`), each individually expandable for raw args and scrollable output.
  - Surfaced explicit step briefs (with fallback to concise reasoning snippet for legacy sessions) above the tool group and inside live `render_streaming_block`, flushing intermediate `ContentDelta` into `step_briefs` on `ToolInvoked` so briefs never pollute the final answer.
  - Updated right-edge turn minimap indexing to track grouped rendered child positions.

## Verification

- `cargo build --workspace && cargo test --workspace`: zero warnings, all 34 tests passing across all 12 crates.
- Live E2E IPC verification against local daemon with a multi-step repository analysis prompt: completed cleanly in `26` steps, `46/46` tool calls succeeded (`0` errors), `3` explicit Chinese progress briefs persisted, `4,211`-char final answer delivered.
- Smoke-launched `./target/debug/dive-ui` against local `.dive/` daemon cleanly.
