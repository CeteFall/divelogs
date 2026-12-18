---
id: 0004
date: 2026-12-15
title: DeepSeek Thinking-Mode Tool-Calling Protocol & GPUI Taffy Layout Hardening
status: completed
dive_pr: https://github.com/CeteFall/dive/pull/1
---

# 0004 — DeepSeek Thinking-Mode Tool-Calling Protocol & GPUI Taffy Layout Hardening

## 1. DeepSeek Thinking-Mode Tool-Call Protocol Fix

Live testing against a DeepSeek thinking-mode endpoint surfaced two real protocol bugs in `dive-harness` / `dive-llm`:

1. **Missing `assistant.tool_calls` message before `role: "tool"`**:
   - Previously, `events_to_messages` skipped `ThreadEvent::ToolInvoked`, emitting orphan `role: "tool"` messages without a preceding `role: "assistant"` message carrying `tool_calls`.
2. **Mandatory Intra-Turn `reasoning_content` Pass-Back**:
   - In DeepSeek thinking mode, upstream APIs reject step 2 of a tool-calling loop with HTTP 400 (`The reasoning_content in the thinking mode must be passed back to the API`) unless the intermediate `role: "assistant"` tool-call message within the **active turn** includes its `reasoning_content`.
   - Across **previous completed turns**, `reasoning_content` should still be omitted to preserve DeepSeek prompt cache hits and prevent reasoning drift.

### Resolution
- Added `reasoning_content: Option<String>` and `tool_calls: Vec<ToolCall>` to `InferenceMessage` (`crates/dive-proto/src/rpc.rs`) and `reasoning_content` to `ThreadEvent::ToolInvoked` (`crates/dive-proto/src/thread.rs`).
- Updated `HarnessEngine::run_turn` (`crates/dive-harness/src/lib.rs`) to emit all `ToolInvoked` events for a step before executing tools, and updated `events_to_messages(events, current_turn_id)` to attach `reasoning_content` strictly for the active turn's tool calls while stripping it from completed prior turns.
- Added an env-gated live E2E test `live_deepseek_tool_loop_over_local_ipc` (`crates/dive-server/tests/ocean_e2e.rs`) verified end-to-end over local Unix socket IPC (`ConfigureLlm` → `CreateThread` → `SendPrompt` with `list_dir` → `GetThreadEvents`).

## 2. GPUI / Taffy Flexbox Layout & Scroll Hardening

Fixed layout instability and misalignment when messages arrive, wrap, or scroll in `dive-ui`:

- **Sidebar & Chrome Stability** (`crates/dive-ui/src/app.rs`):
  - Added `.flex_shrink_0()` to the sidebar, integrated macOS titlebar headers, toast banners, right-side action groups, and the bottom floating composer so growing content never crushes chrome or shifts alignment.
  - Added `.min_w_0()` and `.truncate()` to thread titles and top-bar headers so long titles never push controls off-screen.
- **Scroll Viewport & Message Containment**:
  - Replaced row-flex centering on `#workspace-scroll` with a `.flex_1().min_h_0().min_w_0().w_full().overflow_y_scroll()` viewport + `.mx_auto().w_full().max_w(px(780.0)).min_w_0()` inner column and `ScrollHandle` auto-scroll-to-bottom.
  - Added `.min_w_0()` + `.overflow_hidden()` to all message cards, reasoning accordions, and tool output blocks, capping expanded tool outputs at `max_h(220px)` with internal vertical scrolling.
  - Added optimistic immediate display of user messages + `"Thinking..."` indicator upon send.
- **TextInput Horizontal Clipping & Scroll** (`crates/dive-ui/src/text_input.rs`):
  - Added `.min_w_0().overflow_hidden()` and horizontal `scroll_x` cursor tracking so long prompts, URLs, and 64-char `WhaleId`s clip cleanly inside their field without bleeding over sibling buttons.
