# 0007 — Real-Time Token Streaming, Title Erase-and-Type Animation & Micro-Interactions

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Replaced blocking turn execution with true end-to-end token-by-token streaming across `dive-proto`, `dive-llm`, `dive-harness`, `dive-server`, and `dive-ui`, and introduced a zero-idle-CPU 60 FPS animation engine powering live streaming output, live tool progress, title rewrite erase-and-retype animations, and restrained macOS micro-interactions.

## Architecture Changes

### End-to-End Streaming Pipeline (Layers 0–4)
- **`dive-proto`** ([`rpc.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-proto/src/rpc.rs)):
  - Added `TurnStreamChunk` (`StepStarted`, `ReasoningDelta`, `ContentDelta`, `ToolInvoked`, `ToolCompleted`, `TitleGenerating`, `TitleUpdated`).
  - Added `LocalIpcRequest::SendPromptStream` and `LocalIpcResponse::StreamChunk` for multi-frame streaming over the local Unix socket.
- **`dive-llm`** ([`lib.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-llm/src/lib.rs)):
  - Added `ModelProvider::complete_stream(...)` (default fallback to `complete(...)` for mocks; overridden by `DeepSeekProvider` to stream live SSE deltas via `complete_streaming`).
- **`dive-harness`** ([`lib.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-harness/src/lib.rs)):
  - Added `HarnessEngine::run_turn_streaming(...)` emitting live `StepStarted`, `ReasoningDelta`, `ContentDelta`, `ToolInvoked`, and `ToolCompleted` chunks during multi-step tool execution.
- **`dive-server`** ([`lib.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-server/src/lib.rs), [`ipc.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-server/src/ipc.rs)):
  - Upgraded Unix-socket IPC framing to stream newline-delimited `StreamChunk` frames in real time before the terminal `TurnCompleted` frame, including live `TitleGenerating` and `TitleUpdated` notifications after turn 1.
- **`dive-ui`** ([`ipc_client.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-ui/src/ipc_client.rs), [`app.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-ui/src/app.rs), [`icons.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-ui/src/icons.rs)):
  - **Live Streaming Conversation**: adaptive 60 FPS token reveal for `reasoning_content` and `content`, live expandable reasoning with elapsed timer (`Thinking · 1.8s`), live tool rows (`Running <tool>` with GPU-rotated spinner transitioning into emerald checkmark), and a softly breathing streaming caret.
  - **Title Rewrite Erase-and-Type Animation**: two-phase `TitleRewriteAnim` (right-to-left erase with sweeping sky-blue caret, followed by left-to-right typing with subtle highlight settle) triggered on auto-title, `Generate title`, manual rename, and background sync changes, synchronized in both sidebar and top header bar.
  - **Micro-Interactions**: smooth ease-out sidebar collapse/expand (`252px ↔ 0px`) with synchronized topbar traffic-light padding interpolation; ease-out entrance fades & vertical glides for Settings modal, Composer popovers, and Thread `···` menu; GPU-rotated `Loader` icon; auto-fading confirmation toasts.
  - **Zero-Idle CPU**: the 16ms frame loop automatically halts as soon as all streams and transitions settle.

## Verification

- `cargo build -p dive-cli -p dive-ui`: zero warnings.
- `cargo test --workspace`: all 22 workspace tests pass.
- Live streaming E2E (`live_deepseek_tool_loop_over_local_ipc`): verified live `ContentDelta`, `ToolInvoked`, `ToolCompleted`, and `TitleUpdated` chunks streaming over `dive.sock`.
- Runtime smoke launch of `dive-ui`: clean startup, zero stderr errors.
