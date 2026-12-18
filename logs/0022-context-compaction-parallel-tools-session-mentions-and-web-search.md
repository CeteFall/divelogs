# 0022 — Context Compaction, Parallel Tool Execution, Inline `@` Session Mentions & Web Search

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Overhauled core harness context management, tool execution throughput, cross-session referencing, and live web access across `dive-proto`, `dive-store`, `dive-sandbox`, `dive-llm`, `dive-harness`, `dive-server`, and `dive-ui`:

1. **Persistent Context Compaction & Budget Enforcement (`crates/dive-harness/src/context.rs`, `dive-proto`, `dive-llm`)**:
   - Added `ThreadEvent::Compacted` checkpoints and `InferenceMessage.is_error` (and removed unused `ThreadEvent::ReasoningDelta`).
   - Implemented `TokenCalibrator`, explicit output/system/tool-schema budget accounting, persistent LLM-summarized compaction checkpoints, semantic stale-read invalidation & deduplication, and intra-turn head+tail pruning enforcing a hard `total <= budget` invariant.
   - Propagated `is_error` cleanly to Anthropic `tool_result` blocks and OpenAI `[tool_error]` prefixes, coalesced adjacent Anthropic `user` messages, and added per-thread turn serialization (`thread_turn_lock`) in `WhaleDaemon` plus a calm `Context compacted` divider in `dive-ui`.

2. **Parallel Read-Only Tool Execution & I/O Efficiency (`crates/dive-harness/src/lib.rs`, `tools.rs`, `dive-sandbox`, `dive-store`, `dive-llm/src/sse.rs`)**:
   - Parallelized consecutive read-only tool calls within mixed read/write batches using arg-aware `Tool::is_read_only_call` (including a conservative read-only shell classifier for `git status/diff/log`, `rg`, `ls`, etc.), with sequential `ToolAuthorizer` gating, in-batch deduplication, `Semaphore(6)` concurrency limiting, panic-to-`is_error` isolation, real-time `ToolCompleted` event streaming, and cached tool schemas.
   - Raised sandbox timeouts (`120s` default / `300s` max, per-command `timeout_secs`) while preserving partial stdout/stderr on timeout via concurrent bounded pipe drainers.
   - Expanded `read_file` to 1,000 lines with total line count, optimized `search_text` with zero-alloc ASCII case-insensitive matching, made `find_files` metadata-only, batched `SqliteStore::append_events` in a single transaction via `spawn_blocking`, and switched SSE parsing to O(n) UTF-8-safe byte-buffered framing.

3. **Inline `@` Session Mentions (`crates/dive-ui/src/text_input.rs`, `composer_triggers.rs`, `dive-harness`)**:
   - Added atomic inline session mentions inside `TextInput` (`[XX] Session Title` with project monogram badge, single-backspace delete, undo/redo, and `@session:<id>` serialization on submit) plus clickable matching chips in sent user messages.
   - Implemented backend `resolve_referenced_sessions_async` to inject `<referenced_session>` transcripts into system context for the LLM.

4. **Web Search & Web Fetch (`crates/dive-llm/src/provider.rs`, `dive-harness/src/tools.rs`, `dive-server`)**:
   - Added `ModelProvider::web_search` and `web_fetch` supporting upstream `POST {base_url}/tools/search` & `/tools/fetch` with automatic fallback to DeepSeek server-side `deepseek_web_search` on `/chat/completions` for search and direct HTTP GET (accepting `application/json`, `text/markdown`, `text/plain`, `text/html`, `*/*`) with HTML-to-text extraction for fetch.
   - Registered `web_search` and `web_fetch` as read-only tools in both Project and No-Project modes with matching icons and labels in `dive-ui`.

## Verification

- `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings && cargo test --workspace`: zero warnings, all 49 tests passing (including compaction checkpoint replay, budget invariant, mixed read/write parallel execution, `@session` context resolution, timeout partial output preservation, and `web_search`/`web_fetch` fallback tests).
