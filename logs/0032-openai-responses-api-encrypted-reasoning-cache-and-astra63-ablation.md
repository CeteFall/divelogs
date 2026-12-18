# 0032 — OpenAI Responses API (`/v1/responses`), Developer-Role KV Caching, Subagent Lifecycle & `gpt-6.3-astra` 11-Run 4-Harness Ablation

- **Date**: 2026-12-18
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed
- **Archived Dataset**: `/tmp/jiegeosbench-astra63-20261218/report/` (`complete_comparison.html`, `dsh_four_way_comparison.html`, `jiegeosbench-astra63-all8-20261218.tar.gz`, plus `opt2-r1-C`, `dsh-r1`, `dsh-r2`)

## Motivation

Following the 4-way `deepseek-flash` ablation in [`0031`](0031-jiegeosbench-four-way-harness-ablation-dive-acp-pi-dsh.md) (where all 4 harnesses hit the same `12:24–14:34` single-stream decode floor with `0` subagent calls), we ran a strictly isolated, counterbalanced 4-harness ablation on **JiegeOSBench** switching the unified ModelHub model to **`gpt-6.3-astra (medium)`**:

- **Arm A**: `dive + ACP + codex` (`dive-server` → `dive-acp` → `@agentclientprotocol/codex-acp` v2.16.1 → `codex` 0.178.0, `/v1/responses`)
- **Arm B**: `codex` direct (`codex exec --json`, `/v1/responses`)
- **Arm C**: `dive-core` (baseline `/v1/chat/completions`, then P0+P1 `/v1/responses`, then final `input[0]` `developer`-role cache + lifecycle)
- **Arm D**: `@deepseek-ai/dsh@0.3.0-rc.4` headless (`dsh-llm-pi-ai` `/v1/responses`, isolated `DSH_HOME`)

All runs executed in isolated per-run directories (`--data-dir`, ephemeral `CODEX_HOME` without personal `auth.json`/plugins/MCP, ephemeral `DSH_HOME`, local transparent HTTP/SSE telemetry proxy forwarding strictly to `https://llm.modelhub.online/v1`, verified `isolation_ok: true` with zero edits to `~/.codex`, `~/.dsh`, or `.dive`).

## Key Diagnostic Findings (Baseline 6 Runs)

1. **Model Switch Shattered the `12–14m` Floor (-93% Output Tokens)**:
   - `gpt-6.3-astra (medium)` completed JiegeOSBench in **9.3K–11.3K total output tokens** and **668–784 LOC Rust** (vs `deepseek-flash` `140K–193K` output tokens / `3.6K–7.1K` LOC), reaching **02:33.9 first HTTP 200 / 03:28.5 total** on fast gateway replicas (~4.5× faster).
2. **Gateway Multi-Deployment Sticky Routing Explains Arm A vs Arm B Wall-Clock Gap**:
   - Direct upstream header probes (`x-afflux-deployment-name`) plus an interleaved 4-round A/B/A/B head-to-head test (`13.7s vs 13.1s`, `12.4s vs 11.7s`) proved ModelHub routes `gpt-6.3-astra` across fast (`~2s` TTFT, `~52 eff tok/s`) and slow (`~11s` TTFT, `~16 eff tok/s`) Azure deployments pinned per session via `prompt_cache_key`.
   - On gateway-invariant metrics, `dive + ACP + codex` matched or slightly beat `codex` direct (`9.8K` vs `10.7K` avg output tokens, `95.8%` vs `95.0%` warm KV cache, `18.6s` vs `16.5s` tool wall).
3. **Why Baseline `dive-core` (`/v1/chat/completions`) Lagged**:
   - **No `/v1/responses`**: `93%` of requests suffered `>5s` TTFB (`14–16s` median buffering, disabling SSE early read-only dispatch), zero cross-step encrypted reasoning replay (`reasoning.encrypted_content`), and no `prompt_cache_key` (`82.8–83.0%` warm cache).
   - **No `text.verbosity = "low"` & Ceremony Turns**: Final answers burned `1,613–2,018` tokens (`57–77s`) vs Codex's `284–415` tokens (`7.6s`).
   - **Subagent Polling & Orphan Risk**: Over-delegating small tasks + polling `subagent_output` 5–8 times per run inflated total calls and output volume.
   - **Hidden 701-Token Per-Step Cache Miss**: Even after switching to `/v1/responses`, placing `system_prompt` in top-level `instructions` caused an exact `701`-token (main) / `204`-token (subagent) prefix cache miss on every single step (`prev_in - cached_tokens == 701`), capping warm cache at `84–88%`.

## General-Purpose Changes Implemented

1. **Layer 0 (`dive-proto`)**:
   - Added `ProviderProtocol::OpenAiResponses` (`"open_ai_responses"`, `is_responses()`, `ALL` updated) alongside `OpenAiCompatible`, `Anthropic`, and `Acp`.
2. **Layer 1 (`dive-llm`)**:
   - Added `ResponsesSseAccumulator` (`sse.rs`) parsing `/v1/responses` SSE frames (`output_text.delta`, `reasoning_summary_text.delta`, `function_call_arguments.*`, immediate `StreamDelta::ToolCallReady` for early read-only prefetch, `type: "reasoning"` encrypted content capture into `reasoning_signature`, and `usage` / `cached_tokens`).
   - Added `build_responses_payload` and `complete_responses` (`provider.rs`) with `include: ["reasoning.encrypted_content"]`, encrypted reasoning item replay, `prompt_cache_key`, `parallel_tool_calls: true`, `store: false`, `text: { "verbosity": "low" }`, and **leading `role: "developer"` placement of `system_prompt` inside `input[0]`** so the entire system prompt prefix is cached on every step.
   - Added `prompt_cache_key: Option<String>` to `CompletionRequest` (`lib.rs`) plus round-trip unit tests.
3. **Layer 1 (`dive-acp`)**:
   - Updated `AcpTurnTranslator` (`translate.rs`) to accumulate incremental `ToolCallUpdate` output chunks and extract `formatted_output` / `aggregated_output` / `stdout`+`stderr` from `raw_output`, fixing empty tool outputs from `@agentclientprotocol/codex-acp`.
4. **Layer 2 (`dive-harness`)**:
   - Bound `thread_id` as `prompt_cache_key` in `HarnessEngine` (`lib.rs`, giving main threads and each subagent independent sticky cache keys).
   - Added an RAII `SubagentTurnGuard` in `HarnessEngine::run_turn_cancellable` that automatically cancels any still-running background subagents on turn exit (normal completion, step limit, cancellation, error, or dropped future).
   - Upgraded `SubagentRegistry::take_completed_notices` (`subagent.rs`) to inline a concise result preview (up to 1,600 chars) directly into the one-shot completion notice, eliminating redundant `subagent_output` polling turns.
5. **Layer 3–4 (`dive-server`, `dive-cli`, `dive-ui`)**:
   - Refined `build_agent_system_prompt` (`dive-server/src/lib.rs`) with general-purpose selective subagent guidance, no ceremony-only post-verification turns, and concise final responses.
   - Wired `ProviderProtocol::OpenAiResponses` in `dive-cli` (`CliProtocol::OpenaiResponses`) and `dive-ui` (`settings.rs` badge & `actions.rs` placeholder).

## Before vs After Results (11 Isolated Runs across 4 Harnesses, `gpt-6.3-astra medium`)

| Run | Harness & Protocol | First 200 (`M5`) | Total (`M6`) | Post-200 Tail | Final Answer | TTFT Med | Tool Wall | Out Tok | Warm Cache% | `prev_in - c` | Subagents (Conc) | Tool Err | Kernel LOC |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `r1-C` | `dive-core` baseline (`/chat`) | `07:42.1` | `10:57.0` | `03:14.9` | `2018t / 76.9s` | `19.9s` | `6.6s` | 16,948 | 82.8% | lag/miss | 2 (`1.65×`) | 0/59 | 994 |
| `r2-C` | `dive-core` baseline (`/chat`) | `09:09.5` | `12:35.7` | `03:26.2` | `1613t / 57.3s` | `21.1s` | `4.8s` | 29,492 | 83.0% | lag/miss | 2 (`2.01×`) | 0/74 | 1,274 |
| `opt-r1-C` | `dive-core` P0+P1 (`/responses` top `instructions`) | `06:54.2` | `07:25.5` | **`00:31.2`** | `322t / 9.2s` | `7.1s` | `2.9s` | 17,343 | 84.3% (main 88.3%) | `701` | 1 (`1.77×`) | 0/66 | 1,134 |
| `opt-r2-C` | `dive-core` P0+P1 (`/responses` top `instructions`) | `07:44.3` | `10:04.8` | `02:20.5` | `315t / 10.2s` | `8.7s` | **`1.8s`** | 19,993 | 88.4% (main 88.9%) | `701` | 1 (`1.75×`) | 0/70 | 1,208 |
| **`opt2-r1-C`** | **`dive-core` final (`input[0]` `developer` + lifecycle)** | **`04:40.4`** | **`06:24.5`** | `01:44.1` | **`330t / 11.6s`** | **`4.5s`** | `11.8s` | **`15,226`** | **`95.4%` (peak `98.5%`)** | **`3`** | 0 (`1.00×`) | **0/79** | 1,051 |
| `r1-A` | `dive+ACP+codex` (slow pool) | `08:19.3` | `11:07.2` | `02:47.9` | `284t / 23.1s` | `11.7s` | `19.0s` | 9,325 | 95.7% | `3` | 0 (`1.00×`) | 2/27 | 745 |
| `r2-A` | `dive+ACP+codex` (slow pool) | `07:25.5` | `09:56.9` | `02:31.4` | `376t / 19.0s` | `9.9s` | `18.3s` | 10,297 | 95.9% | `3` | 0 (`1.00×`) | 6/27 | 853 |
| `r1-B` | `codex` direct (fast pool) | `02:33.9` | `03:53.8` | `01:20.0` | `415t / 7.7s` | `3.1s` | `22.4s` | 11,286 | 94.8% | `3` | 0 (`1.00×`) | 0/21 | 973 |
| `r2-B` | `codex` direct (fast pool) | `02:39.5` | `03:28.5` | `00:49.0` | `329t / 7.6s` | `2.8s` | `10.6s` | 10,068 | 95.2% | `3` | 0 (`1.00×`) | 2/24 | 819 |
| `dsh-r1` | `@deepseek-ai/dsh 0.3.0-rc.4` (`/responses`) | `03:52.7` | `07:13.3` | `03:20.5` | `832t / 15.1s` | `3.7s` | `4.7s` | 43,146 | 92.9% | `3` | 3 (`2.35×`) | 1/43 | 2,595 |
| `dsh-r2` | `@deepseek-ai/dsh 0.3.0-rc.4` (`/responses`) | `06:11.8` | `10:11.0` | `03:59.2` | `1154t / 29.0s` | `4.1s` | `8.2s` | 29,940 | 95.4% | `3` | 2 (`1.53×`) | 1/68 | 1,631 |

### Impact Summary

- **KV Cache Miss Eliminated (`701 → 3` tokens/step)**: Moving `system_prompt` into `input[0]` (`role: "developer"`) lifted `dive-core` warm KV cache hit rate from `82.8% → 88.4% → 95.4%` (peaking at `98.5%`), matching Codex (`94.8–95.9%`) and `dsh` (`92.9–95.4%`).
- **Nearly 2× Real Wall-Clock Speedup on `dive-core`, Outperforming Latest `dsh 0.3.0-rc.4` on Same Model**: Total completion time dropped from `11:46` baseline mean (`10:57 / 12:36`) to **`06:24.5`** (`M5: 04:40.4`), beating both `dsh 0.3.0-rc.4` runs (`07:13.3 / 10:11.0`, mean `08:42`) at ~40% of `dsh`'s output token volume (`15.2K` vs `36.5K` mean) and 2.5× fewer LLM calls (`40` vs `100–105`).
- **`dsh 0.3.0-rc.4` Multi-Agent Orchestration Tradeoff**: Unlike `deepseek-flash` (0 subagent calls in `0031`), `gpt-6.3-astra` activated `dsh`'s full 23-tool suite (`create_goal`, `2–3` concurrent subagents achieving `2.35×` concurrency and `03:52.7` first HTTP 200 on Run 1, `8–10` `send_message` calls, `12–16` `todo_write`, `7–9` `apply_patch`), producing thicker kernels (`1,631–2,595` LOC) at the cost of `3.4×` Codex's output volume and a `03:21–03:59` post-200 tail.
- **Tool Reliability**: Across all 5 `dive-core` runs, Dive achieved **`348/348` (0.0% tool errors)** vs `1/43` & `1/68` on `dsh` and `0–6` on Codex.

## Verification

- `cargo test --workspace`: all tests passing across all 12 crates, including `dive_llm::tests::responses_sse_captures_encrypted_reasoning_and_replays_with_cache_key` and `dive_harness::subagent::tests::completed_notice_inlines_result_preview_once_and_cancels_on_cancel_all`.
- `cargo build --release -p dive-cli`: clean build with 0 warnings.
- Live isolated E2E verification (`opt2-r1-C`): `status: ok`, `isolation_ok: true`, verified 3× HTTP 200 OK from unmodified Alpine `nginx 1.28.3` inside QEMU.
