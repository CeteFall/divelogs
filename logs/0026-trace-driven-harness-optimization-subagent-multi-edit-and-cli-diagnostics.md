# 0026 — Trace-Driven Harness Optimization: Early-Exit Sandbox, Environment Injection, Subagents, Soft Compaction, `multi_edit` & `dive trace`

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Diagnosed a 45-minute `JiegeOSBench` session trace (`43dee349`, 210 steps, 99.76% KV cache hit rate, 24.4 min tool wall time + 20.7 min LLM time) and implemented the full P0/P1/P2 harness optimization roadmap:

1. **P0 — Early-Exit Process Control & Orphan-Pipe Safety (`crates/dive-sandbox`, `crates/dive-harness/src/tools.rs`)**:
   - Fixed `LocalProcessSandbox::run` to bound stdout/stderr pipe collection (`400ms`) with a shared buffer (preserving all partial output) and reap orphaned process groups (e.g. background `sleep` inheriting stdio pipes) instead of hanging indefinitely.
   - Extended `JobRegistry` (`RunOptions`, `PromoteReason`, `ForegroundOutcome::StoppedEarly`) and `run_command` / `job_output` with `idle_timeout_secs` (output-silence early return), `stop_on_pattern` / `until_pattern` (literal substring early return), and `kill_on_stop: true` (immediate process-group termination on one-shot emulator/crash runs), eliminating fixed 20–30s QEMU dead-waits.

2. **P0 — Cached Host Environment & Active Worktree Prompt Injection (`crates/dive-server/src/lib.rs`, `local_ipc.rs`)**:
   - Added a `OnceLock`-cached, zero-subprocess `PATH` probe (`cached_host_environment_summary`) injecting OS/arch, available build/debug tools (`timeout`, `gtimeout`, `rg`, `objdump`, `llvm-objdump`, `readelf`, `gdb`, `qemu-system-riscv64`, etc.), and explicit fallback guidance when GNU `timeout` is absent on macOS.
   - Always inject the thread's active `worktree_root` into `build_agent_system_prompt` (eliminating repeated `cd <repo> &&` prefixes) while keeping prompts byte-identical across steps for KV-cache stability, and relaxed mandatory per-step progress-note filler.

3. **P1 — Isolated `subagent` Tool & Large-Context Soft Compaction Cap (`crates/dive-harness/src/subagent.rs`, `context.rs`, `lib.rs`)**:
   - Added `SubagentTool` (`mode: "read_only" | "workspace"`, `max_steps`, `reasoning_effort`) backed by an ephemeral in-memory `SqliteStore` and child `JobRegistry`, deliberately omitting `subagent` from child registries to prevent recursion. Multiple `read_only` subagent calls execute concurrently through `HarnessEngine`'s parallel batch scheduler without polluting the parent KV context.
   - Added `SOFT_MID_TURN_COMPACTION_CAP_TOKENS` (`260_000`, configurable via `HarnessEngine::with_soft_compaction_tokens`) and raised mid-turn compaction cooldown to 8 steps so 400K/1M-window models checkpoint before hitting 350K–500K decode-speed degradation (~33% slowdown observed in trace).

4. **P2 — Atomic `multi_edit`, `dive trace` CLI Diagnostics & UI Integration (`crates/dive-harness`, `crates/dive-cli/src/trace.rs`, `crates/dive-ui`)**:
   - Added `MultiEditTool`: validates all hunks across one or more files purely in memory before committing to disk (0 partial writes on error), replacing brittle shell `python3 str.replace` / `sed` chains.
   - Added `dive trace <path> [--top N] [--json]` supporting `.tar.gz`, extracted directories, and `events.jsonl` to report wall-clock breakdown (LLM vs Tool vs Harness), KV-cache hit rate & drops, context-bucketed decode throughput (`tok/s`), tool breakdown, and slowest calls/steps.
   - Updated `dive-ui` (`helpers.rs`, `workspace.rs`, `text_input.rs`, `app/mod.rs`, `app/actions.rs`):
     - Added titles, diff previews, counts, and icons for `multi_edit` and `subagent`.
     - Upgraded `TextInput` with `.multiline(max_lines)` wrapped auto-expanding height (`1..=10` lines on `prompt_input`), internal vertical scroll + scrollbar thumb, `Shift+Enter` / `Alt+Enter` newline insertion, multiline paste preservation, vertical caret/selection movement (`Up`/`Down`/`Shift+Up`/`Shift+Down`), per-line `Home`/`End`, and multiline IME coordinates.
     - Fixed duplicate in-flight persisted `ToolGroup` appearing above `Working for ...` during live turns, aligned persisted turn work duration to start from `UserMessage`, included `Worked for ...` while streaming final answers, and surfaced a persistent total work-time badge (`Working ...` / `Worked ...`) in the topbar.
     - Redesigned conversation work-log expansion from first principles: eliminated all 7 nested vertical scrollboxes inside the conversation feed in favor of a single unified vertical scroll axis with left tree guide lines and progressive inline disclosure (`Show N earlier steps`, head+tail output preview + `Show full output`), restoring native trackpad momentum scrolling and accurate text selection everywhere.
     - Added a dedicated red/green diff renderer (`crates/dive-ui/src/diff.rs`) with line-level LCS diffing, unified diff parsing, old/new line numbers, `+N`/`-M` badges, and copy support across `edit_file`, `multi_edit`, `write_file`, unified-diff `run_command` outputs, markdown ```` ```diff ````/```` ```patch ```` blocks, and the side-panel Git Changes pane.
     - Enabled full compact Markdown & code-block rendering inside expanded work content (`crates/dive-ui/src/markdown.rs`, `crates/dive-ui/src/app/workspace.rs`): all Thinking/Thought-process blocks (persisted & live work groups, answer-streaming reasoning, standard/subtle thought drawers) and `subagent` / markdown tool outputs now render through `stabilize_streaming_markdown` + `render_markdown_compact` (syntax-highlighted code blocks with copy buttons, red/green diff blocks, inline code, lists, tables, links, math); `read_file` outputs render via `render_code_card` with path-inferred syntax highlighting; `run_command` inputs get bash syntax highlighting; and fixed an early `return` inside `render_markdown` when a ```` ```diff ```` block appeared alongside other Markdown blocks.

5. **Follow-up Trace Findings (`bf2c39cb`, 35.84 min full pass — Tool wall cut 64% from 24.4m → 8.8m)**:
   - **P0 — Compaction Truncation & Hot-Tail Preservation (`crates/dive-harness/src/context.rs`, `lib.rs`)**:
     - Diagnosed a post-compaction amnesia bug at step 74 where an always-reasoning model exhausted `max_tokens: Some(4096)` inside its thinking trace and cut off the persisted summary at 196 tokens mid-sentence.
     - Raised compaction `max_tokens` to `Some(16_384)`, added `finalize_compaction_summary` + `looks_like_truncated_summary` to auto-append the deterministic working-set snapshot (including `multi_edit` paths) whenever an LLM summary looks truncated/sparse, raised `SOFT_MID_TURN_COMPACTION_CAP_TOKENS` from `260_000` to `300_000`, and preserved up to `6` recent completed tool-step batches (capped at `24_000` tokens, with stripped verbose reasoning) verbatim across mid-turn `ThreadEvent::Compacted` boundaries while keeping KV-cache prefix stability invariant.
   - **P1 — System Prompt Execution Guidance (`crates/dive-server/src/lib.rs`)**:
     - Refined `build_agent_system_prompt` to encourage MVP-first iteration, converging once the user's goal and basic sanity checks pass, and preferring `write_file`/`read_file`/`search_text` over shell heredocs and `sed`/`grep` pipelines.
   - **P2 — Standard OpenAI SSE Usage Merging & Bare JSONL Trace Support (`crates/dive-llm/src/sse.rs`, `crates/dive-cli/src/trace.rs`)**:
     - Fixed `extract_openai_cache_hit_tokens` to take `.max()` across all four standard cache-hit fields so an explicit `0` in one field never masks a non-zero standard `cached_tokens` value, and made `SseAccumulator` merge usage counters monotonically across chunks (matching `AnthropicSseAccumulator`).
     - Updated `dive trace` to support both wrapped `{seq, payload}` exports and bare `ThreadEvent` JSONL files.

6. **Second-Round Trace Findings (`9957f689`, 18.88 min first HTTP 200 / 29.14 min full pass — 1 clean 7.2K-char compaction with zero amnesia)**:
   - **Async Background `subagent` (`crates/dive-harness/src/subagent.rs`, `crates/dive-server/src/lib.rs`, `crates/dive-ui`)**:
     - Added `SubagentRegistry`, `run_in_background: true` on `subagent`, and companion `subagent_output` tool (`wait_secs`, status listing, cancellation, and automatic cancellation on registry drop), enabling the parent agent to overlap slow builds/fetches/research in background child agents with main-line coding (matching DSH's async subagent pipeline).
   - **Fast `web_search` Fallback (`crates/dive-llm/src/provider.rs`)**:
     - Bounded `web_search_via_deepseek_server_tool` with `"reasoning_effort": "low"`, `"max_tokens": 2048`, and a 20s request timeout (eliminating the 43.3s thinking stall observed in trace `9957f689`).
   - **1M-Context Soft Compaction Headroom (`crates/dive-harness/src/context.rs`)**:
     - Raised `SOFT_MID_TURN_COMPACTION_CAP_TOKENS` from `300_000` to `380_000` so 300K–360K runs on 1M-window models finish with zero compactions and an unbroken KV prefix cache.
   - **Per-Tool Accurate `ToolCompleted` Timestamps (`crates/dive-harness/src/lib.rs`)**:
     - Recorded each tool's exact `Utc::now()` completion timestamp as it finishes inside `execute_tool_batch` / `execute_parallel_run`, eliminating sibling-batch latency skew in `dive trace`.

7. **Third-Round Trace Findings (`c4893147`, 15.41 min first HTTP 200 / 20.36 min full pass — 0 compactions, 99.65% KV cache hit rate)**:
   - **Default `bash` + Standard Non-Interactive Unix Env (`crates/dive-harness/src/tools.rs`)**:
     - Switched `run_command` shell execution on Unix to `/bin/bash` (cached via `OnceLock`, falling back to `/bin/sh`) so `set -o pipefail`, process substitution, and bash idioms work out of the box.
     - Set standard Unix non-interactive env defaults (`NO_COLOR=1`, `PAGER=cat`, `GIT_PAGER=cat`) only when unset in the environment, avoiding brittle post-hoc output stripping while letting CLI tools suppress TTY progress bars and pagers natively.
   - **Broader Safe Read-Only Shell Parallelism (`crates/dive-harness/src/tools.rs`)**:
     - Safely widened `is_read_only_shell_command` to recognize `cd <dir> && ...` read-only chains and common binary/inspection utilities (`sed -n` without `-i`, `readelf`/`llvm-readelf`, `objdump`/`llvm-objdump`, `nm`/`llvm-nm`, `addr2line`, `strings`, `size`, `otool`, `lsof`, `ps`, `pgrep`, `xxd`/`hexdump`/`od`, checksum tools) while strictly rejecting redirects, `;`, `||`, single `&`, command substitution, and mutators.
   - **Whitespace-Tolerant `edit_file` & `multi_edit` New-File Creation (`crates/dive-harness/src/tools.rs`)**:
     - Added a unique trailing-whitespace/CRLF-normalized line-window fallback in `apply_string_replacement` (only when exact match misses and `!replace_all`, still rejecting ambiguous matches), preventing wasted retry turns from invisible whitespace drift.
     - Allowed `multi_edit` hunks with `old_string: ""` to atomically create brand-new files (including parent directories) alongside edits in the same call.
   - **Event-Driven Background Completion Notices & Lighter Background Subagent Reasoning (`crates/dive-sandbox/src/jobs.rs`, `crates/dive-harness/src/subagent.rs`, `crates/dive-harness/src/lib.rs`, `crates/dive-server`)**:
     - Added `JobRegistry::take_completed_notices` and `SubagentRegistry::take_completed_notices` and wired both into `HarnessEngine` to append one-shot `[background notice]` footers to the last tool result of each batch without mutating earlier messages (100% KV-cache safe), removing blind polling cycles.
     - Stepped default `reasoning_effort` down one notch (`Max -> High`, `High -> Medium`) for background subagents when not explicitly specified.
   - **SSE Early Read-Only Tool Dispatch & Doom-Loop Guard (`crates/dive-llm/src/sse.rs`, `crates/dive-harness/src/lib.rs`)**:
     - Added `StreamDelta::ToolCallReady(ToolCall)` in both OpenAI (`SseAccumulator`, fired as soon as a subsequent tool call index arrives) and Anthropic (`AnthropicSseAccumulator`, fired on `content_block_stop`).
     - Added speculative read-only prefetching in `HarnessEngine` (strictly when `authorizer.is_none()` and `tool.is_read_only_call(&args)`), overlapping read-only tool execution with the remainder of the SSE tool-call stream and reusing completed handles in `execute_parallel_run` with zero double execution and automatic abort on stream error/cancel.
     - Added `DoomLoopTracker` to append a single `[loop-guard]` nudge to the newest tool result after 3 consecutive identical failing tool calls, resetting on any successful file mutation.
   - **Accurate Per-Tool Timestamps in `dive trace` (`crates/dive-cli/src/trace.rs`)**:
     - Swapped `parse_ts` precedence to prefer `payload["timestamp"]` over SQLite batch-insert `created_at` so `dive trace` reflects true per-tool completion durations.

8. **Tasks & Subagents Session Visibility + Breadcrumb Drill-Down (`crates/dive-proto`, `dive-store`, `dive-harness`, `dive-server`, `dive-ui`)**:
   - **Live Subagent Telemetry & Clean Child Transcript Persistence**:
     - Added `SubagentRunStatus`, `SubagentActivity`, `ThreadEvent::SubagentUpdated` (ignored by LLM context replay so zero KV-cache/prompt impact), `TurnStreamChunk::SubagentUpdated`, and `LocalIpcRequest::CancelSubagent`.
     - Persisted subagent child transcripts under their own `child_thread_id` in `SqliteStore` without adding top-level `threads` rows (keeping the main sidebar clean, with cascade cleanup in `delete_thread`), while streaming real-time step/token/elapsed/activity updates and supporting live Stop cancellation.
   - **Dive-Native Session UI (inspired by latest `deepseek-harness` `sessionPanel` / `ui-subagent` / `tool-todo`)**:
     - Upgraded the responsive dockable/floating **Workspace Card** and right-panel **Activity** tab with collapsible **Tasks** (progress rail + `done/total` pill + 3-state Lucide icons) and **Subagents** (live status/mode/`bg` tags, telemetry, Stop button, click-to-inspect) sections that stay hidden when unused.
     - Added a sleek 1-line **Docked Plan Strip** directly above the composer (expands inline to full checklist, auto-hides once all tasks finish) plus subtle Topbar status pills.
     - Upgraded expanded work-log cards for `todo_write` (inline checklist card) and `subagent` / `subagent_output` (status/metrics bar + `Inspect →` action).
     - Added a **Subagent Breadcrumb Bar & Sibling Switcher** (`← Main Session / sub-N · task ▾`) with live polling, Refresh/Stop controls, and `Esc` return, reusing Dive's single-axis work-log, diff, and code-block renderer.
   - **Follow-Up Polish & True Parallel `workspace` Subagent Fan-Out (`Run #4: 14.13m first HTTP 200 / 17.76m total, 3.74m tool wall`)**:
     - Deduplicated the Tasks UI (removed duplicate topbar task badge, keeping only the docked composer Plan Strip & Workspace Card), auto-hid both once `done == total`, and removed noisy red `· N failed` counters from collapsed work-group headers (non-zero exploratory commands like `grep`/`pkill` no longer clutter the summary bar).
     - Fixed a key parallel-scheduling bottleneck: added `Tool::supports_parallel_batch` (overridden to `true` on `SubagentTool` while keeping `is_read_only_call` strict for SSE speculative prefetch & dedup) so multiple sibling `mode: "workspace"` subagents execute genuinely concurrently instead of serially, multiplying effective LLM decode throughput across workers.
     - Injected `cached_host_environment_summary()` into child subagent prompts, kept default `reasoning_effort` faithfully inherited from the parent while guiding the coordinator model to choose `reasoning_effort` per subtask difficulty (`low`/`medium` for routine prep/builds vs `high`/`max` for complex systems work), raised default subagent step budget (`24 -> 36`, max `80`), and strengthened Coordinator + Parallel Workers decomposition guidance in the system prompt and `subagent` schema.

9. **Run #5 Trace Analysis, Live `todo_write` Sync & Subagent File-Ownership Ergonomics (`Run #5: 15.83m first HTTP 200 / 19.91m total, 48.0% parallel steps, 100 steps, 1 tool err, 0.3s harness`)**:
   - **Run #5 Trace Insights**:
     - Harness metrics reached a new best: step count dropped `116 -> 100`, parallel step ratio jumped **3.7x** (`12.9% -> 48.0%`), total prompt tokens dropped **28%** (`21.3M -> 15.25M`, `0` compactions, `0` prompt drops), tool errors fell to **`1/161`** (99.4% first-try success), and harness/IPC overhead was **`0.3s (0.0%)`**.
     - Wall-clock regressed ~2m vs Run #4 purely due to one outlier `Step 32` monolith planning turn (`169.3s`, `38,040` completion tokens / `129K` chars of `<think>` for a single `todo_write` + 2 commands), with `subagent` still at `0` calls (`203.3K` single-stream completion tokens @ `221.1 tok/s` = `15.33m` physical decode floor) and `todo_write` only invoked at `6.91m` (start) and `19.87m` (end).
   - **Live `todo_write` Progress Sync & UI Turn-End Auto-Collapse (`crates/dive-harness`, `dive-server`, `dive-ui`)**:
     - Marked `TodoWriteTool::supports_parallel_batch` as `true` and updated its schema + system prompt so milestone updates run in parallel with the next tool call at zero extra round-trips.
     - Added `TodoStalenessTracker` in `HarnessEngine` (seeded from persisted history): when an active checklist (`done < total`) goes 10 steps without an update, appends a one-shot KV-cache-safe `[todo notice]` footer onto the newest tool result (never mutating earlier messages).
     - Added `is_active_thread_running()` guard to both the Docked Plan Strip (`workspace.rs`) and Workspace Card Tasks section (`panels.rs`) so stale checklists automatically collapse once a turn finishes even if the model forgets the final `todo_write`.
   - **Subagent Disjoint File Ownership & Anti-Monolith-Stall Prompting (`crates/dive-harness/src/subagent.rs`, `crates/dive-server/src/lib.rs`)**:
     - Added optional `files: string[]` parameter to `SubagentTool::schema()` and injected an explicit `## Assigned File Ownership` block into child worker prompts so concurrent `mode: "workspace"` workers have crisp non-overlapping write boundaries; synced `max_steps` schema docs (`1..=80, default 36`).
     - Restructured `build_agent_system_prompt` with a dedicated `## Fast Convergence & Parallelism` section explicitly discouraging giant single-turn upfront design monologues and giving a concrete Coordinator + `files`-partitioned `subagent` fan-out workflow.

## Verification

- `cargo fmt --check && cargo clippy --offline --workspace --all-targets -- -D warnings && cargo test --offline --workspace && cargo build --release --offline -p dive-cli -p dive-ui`: zero warnings, all workspace + UI tests passing (`dive-harness` 28, `dive-ui` 20, `dive-llm` 14, `dive-sandbox` 10, `dive-server` 5+2 e2e, `dive-auth` 3, `dive-cli` 2, `dive-island` 1, `dive-store` 1).
- Verified `./target/release/dive trace` directly against archived `JiegeOSBench` `.tar.gz` traces (`43dee349`, `bf2c39cb`, `9957f689`, `c4893147`, and Run #5 `39530ef1`).
