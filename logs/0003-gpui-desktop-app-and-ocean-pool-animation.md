---
id: 0003
date: 2026-12-15
title: Native GPUI 0.3 Desktop App (T3-Inspired Workspace, Subtle/Standard Modes & Settings Tabs)
status: completed
dive_pr: https://github.com/CeteFall/dive/pull/1
---

# 0003 — Native GPUI 0.3 Desktop App

## 1. Summary

Built and verified a serious, focused native macOS desktop application (`dive-ui`) powered by Zed's standalone **GPUI 0.3** + Metal renderer while maintaining the strict Layer 4 thin-client architecture (zero dependency on `dive-server`, `iroh`, `rusqlite`, or `dive-sandbox`; all state flows through `dive-proto` JSON-lines IPC over `.dive/dive.sock`).

## 2. Design Direction & Product Refinement

- **Serious Engineering Workspace**: Removed all pixel-art visuals and Ocean Pool banners from the main workspace UI. The main workspace stays calm, distraction-free, and focused on coding Threads, diffs, and DeepSeek reasoning.
- **Dedicated Settings Architecture** (`General & Messages` · `Models` · `Ocean & Dive`):
  - **General & Messages**: Live toggle between **`Subtle (T3-style)`** (quiet full-width user prompts + compact collapsible single-line reasoning & tool rows so final answers stay prominent) and **`Standard`** (classic chat bubbles + structured inline reasoning & tool cards), plus default reasoning expansion control.
  - **Models**: In-app DeepSeek / vLLM / SGLang / Ollama configuration (`Base URL`, `Model ID`, quick presets `deepseek-reasoner` / `deepseek-chat`, `API Key`) applied live via `LocalIpcRequest::ConfigureLlm`.
  - **Ocean & Dive**: Dedicated tab housing Whale Ed25519 identity (with Copy ID), live Ocean peer roster, Island relay status, Zero-Trust Peer capability management (`Inference` / `Collaborate` / `Delegate` / `Revoke`), and Host Approvals (`Approve` / `Deny`).
- **Native macOS IME Text Input & Full Keyboard Shortcuts** (`crates/dive-ui/src/text_input.rs`, `crates/dive-ui/src/app.rs`):
  - Text editing: `⌥⌫`/`^W` (delete word), `⌘⌫`/`^U` (delete to line start), `^K` (delete to line end), `⌥←/→` (word jump), `⌘←/→`/`^A`/`^E` (line start/end), `⌘Z`/`⌘⇧Z` (undo/redo), `Cmd+C/V/X/A`, Chinese/English IME composition, and `Enter`/`⌘Enter` submit.
  - App & workspace navigation: `⌘N` (new thread), `⌘B` (toggle sidebar with traffic-light-safe topbar padding), `⌘,` (toggle Settings), `Esc` (close Settings / dismiss toast), `⌘L`/`⌘K` (focus composer), `⌘⇧M` (toggle Subtle/Standard message style), `⌘[`/`⌘]` & `^Tab` (prev/next thread), `⌘1/2/3` (jump to thread or Settings tab), `⌘R` (sync daemon), `⌘W` (close window), `⌘H` (hide app), `⌘Q` (quit), plus an in-app **Keyboard Shortcuts** reference card in Settings → General.
- **Zero-Friction Auto-Daemon Startup** (`crates/dive-ui/src/ipc_client.rs`):
  - Automatically launches the sibling `dive` daemon (`dive up --data-dir .dive`) if `.dive/dive.sock` is offline, with all IPC requests executing off the UI thread.

## 3. Engineering Notes & Bug Fixes

1. **`gpui_platform 0.3.0` Silent Invisible Text (`font-kit` Feature Gate)**:
   - **Root Cause**: `gpui_platform 0.3.0` defaults (`default = ["multithreaded"]`) do not enable `font-kit`, compiling out `gpui_platform_apple::AppleTextSystem` so GPUI silently falls back to a no-op text system.
   - **Fix**: Enabled `gpui_platform = { version = "0.3", features = ["font-kit"] }` in workspace `Cargo.toml`.
2. **Adjacently Tagged Serde Enums for IPC/RPC Sequence Variants**:
   - Updated `RpcResponse` and `LocalIpcResponse` in `crates/dive-proto/src/rpc.rs` to `#[serde(tag = "...", content = "data")]` so `Vec<...>` variants serialize cleanly.
3. **Verification**:
   - `cargo build -p dive-cli -p dive-ui` (0 warnings on `dive-ui`), `cargo test --workspace` (`19/19` tests passing), `AppleTextSystem` symbol verification, and macOS Metal window + auto-daemon launch verification.
