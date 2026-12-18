# 0009 — Common Provider Presets, Custom Providers, Anthropic Protocol & Live Model Discovery

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Expanded Dive's multi-provider system end-to-end across all workspace layers (`dive-proto` → `dive-llm` → `dive-server` → `dive-cli` / `dive-ui`) so users can add **15 built-in common providers** with one click or configure arbitrary **custom providers** speaking either the **OpenAI Chat Completions** or **Anthropic Messages** wire protocol, complete with live `/models` endpoint discovery.

## Changes

### Layer 0 — `dive-proto`
- Added [`ProviderProtocol`](https://github.com/CeteFall/dive/blob/main/crates/dive-proto/src/runtime.rs) (`OpenAiCompatible` and `Anthropic`), `ProviderCategory` (`Cloud`, `Gateway`, `Local`), and `ProviderPreset`.
- Added a shared single-source-of-truth catalog (`builtin_provider_presets()` / `find_provider_preset()`) covering **15 common providers**:
  - **Cloud APIs**: DeepSeek, OpenAI, Anthropic, Google Gemini, xAI (Grok), Moonshot (Kimi), Zhipu (GLM), Qwen (DashScope).
  - **Gateways & Fast Inference**: OpenRouter, Groq, SiliconFlow.
  - **Local / Self-Hosted**: Ollama (Local), LM Studio (Local), vLLM / SGLang, LiteLLM Proxy.
- Extended `ProviderProfile` and `LocalIpcRequest::UpsertProvider` with backwards-compatible `#[serde(default)]` fields `protocol` and `preset_id`.
- Added `LocalIpcRequest::FetchProviderModels` and `LocalIpcResponse::ProviderModels(Vec<String>)` for live model discovery over local IPC without exposing saved API keys to clients.

### Layer 1 — `dive-llm`
- Extended `DeepSeekConfig` (aliased as `ProviderConfig`) with `protocol: ProviderProtocol` and `DeepSeekConfig::with_protocol(...)`.
- Implemented full **Anthropic Messages API** (`/messages`) support alongside the DeepSeek-native OpenAI-compatible path:
  - `x-api-key` + `anthropic-version: 2023-06-01` auth headers.
  - System prompt extraction, deterministic `BTreeMap` tool schemas (`input_schema`), `tool_use` + coalesced consecutive `tool_result` blocks, and extended thinking (`thinking.budget_tokens` mapped from `ReasoningEffort`).
  - `AnthropicSseAccumulator` for live SSE streaming of `thinking_delta`, `text_delta`, `input_json_delta`, and `cache_read_input_tokens`.
- Hardened OpenAI-compatible client compatibility across third-party and local servers:
  - Omits `Authorization` header cleanly when no API key is configured (local Ollama / LM Studio / vLLM).
  - Accepts both `reasoning_content` and `reasoning` deltas plus `prompt_tokens_details.cached_tokens` fallback.
  - Avoids emitting empty `reasoning_content: ""` on non-DeepSeek endpoints.
- Added `DeepSeekProvider::fetch_models()` querying `GET /models` across both OpenAI-compatible and Anthropic endpoints.

### Layer 3 — `dive-server`
- Persisted `protocol` and `preset_id` in `.dive/runtime.json` (`0600`) with automatic legacy backfill for existing `deepseek` / `ollama` entries.
- Added strict `http://` / `https://` URL validation, ordered model deduplication, and optional environment-variable API key seeding when adding a new preset without an explicit key.
- Added `WhaleDaemon::fetch_provider_models(...)` which resolves saved keys server-side when refreshing models for an existing provider.
- Updated presence status text to display the active provider's name instead of a hardcoded provider label.

### Layer 4 — `dive-cli` & `dive-ui`
- **`dive-cli`**: Added `dive providers` subcommands: `presets`, `list`, `add-preset`, `add-custom`, `use`, `fetch`, and `remove`.
- **`dive-ui`**:
  - Added a dedicated **Add Provider** section in `Settings → Models` with category filter pills (`All`, `Cloud`, `Gateways`, `Local`), a 2-column grid of all 15 common presets (showing `Added` checkmarks and `Anthropic` protocol badges), and a prominent **`+ Custom Provider`** card.
  - Added an **API Protocol** segmented switcher (`OpenAI Compatible` | `Anthropic Messages`) and a **`Fetch Models`** button with spinner animation + clickable discovered-model toggle chips in the provider form.
  - Added protocol/custom/local status badges on configured provider cards and a quick **`+ Add Provider...`** action in the composer's Provider/Model popover.
  - Simplified the sidebar header to match T3-style navigation: removed the inline folder-grouping toggle icon from the sidebar header (leaving only `Projects` + `+` in Projects view, and a clean `Sessions` label in Sessions view), and moved `Sidebar view` (`Projects` | `Sessions`) into a dedicated segmented control under `Settings → General → Sidebar` (defaulting to `Projects`).

## Verification

- `cargo test --workspace`: all 28 unit and E2E tests pass (including new `dive-proto` preset/legacy-serde tests, `dive-llm` Anthropic payload/SSE/mock-HTTP model discovery tests, and `dive-server` preset/custom/discovery persistence tests).
- `cargo build -p dive-cli -p dive-ui`: clean build on latest stable Rust (`1.100.1`), zero warnings on `dive-ui` and `dive-cli`.
- Live streaming tool-loop E2E test (`live_deepseek_tool_loop_over_local_ipc`) and CLI `dive providers list` / `dive providers fetch` verified against a live OpenAI-compatible LiteLLM gateway.
