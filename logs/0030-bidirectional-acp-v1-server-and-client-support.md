# 0030 — Bidirectional ACP (Agent Client Protocol v1) Server & Client Support

- **Date**: 2026-12-17
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Added full bidirectional **Agent Client Protocol (ACP v1)** support across Layers 0–4 while strictly preserving Dive's acyclic Cargo workspace DAG:

1. **Dive Core as an ACP v1 Agent Server** (`dive-acp`, `dive-harness`, `dive-server`, `dive acp`): Exposes Dive's model-facing core (`HarnessEngine` + `ModelProvider` + `SandboxRunner` + `EventStore`) over stdio JSON-RPC 2.0 NDJSON so any external ACP host (Zed, T3 Code, OpenCode, Claude/Codex orchestrators, or another Dive instance) can invoke Dive directly.
2. **Dive as an ACP v1 Client for Any External Harness** (`dive-acp`, `dive-harness`, `dive-server`, `dive-cli`, `dive-ui`): Allows Dive to invoke any external ACP-compliant coding harness — with built-in presets for `agy`, `pi`, `opencode`, `codex`, `claude`, `gemini-acp`, and `dive-acp`, plus arbitrary custom `command` + `args` + `env` — both as a first-class thread backend in Dive UI/CLI and via the `acp_delegate` tool inside Dive's own agent loop.

## Key Changes

1. **Layer 0 Contracts (`dive-proto`)**:
   - Added `ProviderProtocol::Acp`, `ProviderCategory::Acp`, `split_cli_args`, and optional backward-compatible `acp_command`, `acp_args`, `acp_env` fields to `ProviderPreset`, `ProviderProfile`, `LocalIpcRequest::UpsertProvider`, and `LocalIpcRequest::FetchProviderModels`.
   - Added built-in ACP harness presets (`agy`, `pi`, `opencode`, `codex`, `claude`, `gemini-acp`, `dive-acp`) alongside unrestricted custom ACP agent configuration.

2. **New Layer 1 Crate (`dive-acp`)**:
   - Built on `agent-client-protocol-schema` v1.26 (`default-features = false`), depending only on `dive-proto` to preserve strict DAG layering.
   - `transport`: Bidirectional Tokio NDJSON JSON-RPC 2.0 multiplexer supporting simultaneous Client→Agent and Agent→Client requests, concurrent notifications (`session/update`, `session/cancel`), and clean EOF/crash diagnostics with exit status and stderr capture.
   - `server`: `AcpAgentServer` + `AcpAgentBackend` + `AcpUpdateEmitter` handling `initialize`, `authenticate`, `session/new`, `session/load`, `session/resume`, `session/list`, `session/delete`, `session/set_title`, `session/close`, `session/set_mode`, `session/set_config_option`, `session/prompt` (spawned concurrently so `session/cancel` never head-of-line blocks), and `session/cancel`.
   - `client`: `AcpClient` + `AcpAgentSpec` + `AcpClientHandler` + `AcpClient::probe`, supporting subprocess stdio and in-memory duplex streams, live `session/update` streaming, and concurrent reverse Agent→Client callbacks (`session/request_permission`, `fs/*`, `terminal/*`).
   - `translate`: Lossless bidirectional conversion between ACP `ContentBlock`/`SessionUpdate`/`Plan`/`ToolCall` and Dive `ImageAttachment`/`FileAttachment`/`TurnStreamChunk`/`ThreadEvent`.

3. **Layer 2 Core Harness Integration (`dive-harness`)**:
   - `CoreAcpBackend` (`acp_server.rs`): Directly wraps Dive's model-facing `HarnessEngine` + `EventStore` + `SandboxRunner` + `ModelResolver` as an `AcpAgentBackend`, advertising `loadSession`, `image`, `embeddedContext`, `worktree`/`read_only`/`full_access` modes, and `model`/`reasoning_effort` config options.
   - `SandboxAcpClientHandler` & `AcpDelegateTool` (`acp_tool.rs`): Confines external ACP agents' reverse `fs/read_text_file`, `fs/write_text_file`, `terminal/*`, and `session/request_permission` callbacks under Dive's `SandboxPolicy`, and exposes `acp_delegate` as a parallelizable tool for Dive's native harness.

4. **Layer 3 Runtime Assembly (`dive-server`)**:
   - `AcpSessionManager` (`acp.rs`): Maintains persistent per-`(ThreadId, provider_id)` external ACP sessions with automatic recycling on config/worktree/sandbox changes, live streaming to `dive-ui`/CLI, cooperative `session/cancel`, and durable SQLite persistence.
   - Added `WhaleDaemon::build_core_acp_backend` and `WhaleDaemon::configured_acp_agent_resolver`, extended `upsert_provider` / `fetch_provider_models` (probing ACP agents via `AcpClient::probe`), and wired `acp_delegate` into workspace `HarnessEngine` instances.

5. **Layer 4 CLI & GPUI Desktop App (`dive-cli`, `dive-ui`)**:
   - `dive-cli`: Added `dive acp` / `dive acp serve` (stdio ACP server with tracing routed strictly to `stderr`), `dive acp run`, `dive acp probe`, and `dive providers add-acp` (plus `--cmd`/`--arg` overrides on `add-preset`).
   - `dive-ui`: Added the `ACP` preset filter tab, `ACP Agent` protocol selector in Settings → Providers, dedicated ACP Command & Arguments fields, `Probe ACP` discovery button, and `ACP` badges on provider cards and preset tiles.

## Verification

- `cargo test --workspace`: all tests passing across all 12 crates, including `dive-acp` duplex round-trip + concurrent cancel test, `dive-harness` `core_acp_backend_full_session_lifecycle` & `sandbox_acp_client_handler_enforces_fs_terminal_and_readonly`, and `dive-server` `persists_preset_and_custom_acp_providers_in_runtime_json`.
- Real subprocess stdio E2E probe: `./target/release/dive acp probe --cmd ./target/release/dive --arg acp --arg --ephemeral` verified full ACP v1 handshake, `Dive Core Harness` info, capabilities, modes, models, and config options.
- Release build (`cargo build --release -p dive-cli -p dive-ui`) compiled cleanly with 0 warnings.
