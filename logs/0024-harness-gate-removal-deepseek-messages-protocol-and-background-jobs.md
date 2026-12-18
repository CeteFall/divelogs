# 0024 — Harness Gate Removal, DeepSeek Messages Protocol & Background Jobs

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Audited real multi-hour coding benchmark (`JiegeOSBench`) sessions, removed artificial harness bottlenecks, achieved full OpenAI + Anthropic/DeepSeek Messages protocol and KV-cache compatibility (verified live against LiteLLM `deepseek-flash`), and closed the core tooling gaps with `deepseek-harness`:

1. **Session Failure Audit & Removal of Artificial Gates (`crates/dive-harness`, `dive-server`, `dive-sandbox`, `dive-llm`, `dive-ui`)**:
   - Removed hardcoded `.with_max_steps(Some(100))` / `Some(25)` caps in `dive-server` and the 180s local Unix socket idle timeout in `dive-ui/src/ipc_client.rs`.
   - Fixed `model_context_window` recognition for `deepseek-flash` / `deepseek-v4` / `gemini` / `gpt-4.1` (`1_000_000` tokens instead of `128_000`) and raised `output_reserve` cap to `65_536`.
   - Added proactive mid-turn compaction (`should_persist_mid_turn_compaction` + User continuation anchor after `ThreadEvent::Compacted`) and fixed `enforce_hard_budget` ordering so newest tool outputs are never crushed to 160 chars before older steps are trimmed/dropped.
   - Raised tool/sandbox/LLM limits (`MAX_TOOL_OUTPUT_BYTES` 64 KB, `read_file` 2,000-line default window, removed `build`/`dist` from `SKIP_DIRS`, walk 20k, find 500, search 250/400 chars, concurrency 16, 300s default sandbox & LLM read timeout, non-zero shell exit codes returned via `Ok(...)` instead of tool error, `AGENTS.md` cap 32k chars), and fixed `web_fetch` HTTP 415 errors by removing `text/markdown` from `Accept`.

2. **OpenAI + Anthropic / DeepSeek Messages Protocol & KV-Cache Parity (`crates/dive-llm/src/provider.rs`, `sse.rs`, `lib.rs`)**:
   - Live probing against LiteLLM (`homelab:4000`, `deepseek-flash`) showed the backend was hitting KV cache (~88.4–93.1%), while OpenAI streaming stripped `prompt_cache_hit_tokens` and under-reported `completion_tokens`, whereas `/v1/messages` streaming returned exact `cache_read_input_tokens` and `output_tokens` (0.13s cached step latency).
   - Upgraded `build_anthropic_payload` to pass back unsigned `{"type": "thinking", "thinking": ...}` blocks in `[thinking?, text?, tool_use*]` order for DeepSeek targets (preserving KV prefix cache and multi-step reasoning continuity without breaking official Claude's signed thinking requirement), send DeepSeek-native `thinking: {"type": "enabled"}` + `output_config: {"effort": "low"|"high"|"max"}` + `65_536` default `max_tokens` (removing artificial `budget_tokens` caps), and inject `cache_control: {"type": "ephemeral"}` breakpoints on tools/system/recent user messages for standard Anthropic Claude models.
   - Normalized `anthropic_messages_url` / `models_endpoint_url` for `/v1`, `/anthropic` (`https://api.deepseek.com/anthropic`), and bare host bases; merged `cache_read_input_tokens` / `input_tokens` / `output_tokens` from Anthropic `message_delta`; added `completion_tokens.max(reasoning_tokens)` handling in OpenAI usage parsing; and enabled `web_search` DeepSeek server-tool fallback when DeepSeek models run over `ProviderProtocol::Anthropic`.

3. **Background Jobs, Spill-to-File, Fast Regex Search, `todo_write` & Disjoint Parallel Writes (`crates/dive-sandbox/src/jobs.rs`, `dive-harness`, `dive-server`, `dive-ui`)**:
   - Implemented `JobRegistry` in `dive-sandbox` with Unix process-group isolation (`process_group(0)` + `kill -KILL -pgid`), 2 MB rolling output buffers with incremental read cursors, and drop cleanup.
   - Added `run_in_background: true` and foreground timeout auto-promotion (`run_or_promote` — promotes slow builds/QEMU to a tracked background job instead of killing them) to `run_command`, plus `job_output`, `job_list`, and `job_kill` tools wired to a daemon-shared `JobRegistry`.
   - Added `.dive/spill/<label>-<ts>-<seq>.log` spill-to-file for truncated tool outputs, upgraded `search_text` with `regex` + `context_lines` (`rg` backend with pure-Rust fallback), added session-scoped `todo_write` checklist tool, enabled parallel execution of consecutive `write_file`/`edit_file` calls targeting strictly disjoint paths, and updated agent system prompt and `dive-ui` tool labels/icons.

## Verification

- `cargo fmt --check && cargo test --workspace && cargo test -p dive-ui && cargo clippy --workspace --all-targets -- -D warnings`: zero warnings, all workspace tests passing (`dive-llm` 12, `dive-sandbox` 7, `dive-harness` 16, `dive-server` 6, `dive-ui` 13, plus `dive-auth`/`dive-island`/`dive-net`/`dive-proto`/`dive-store`).
