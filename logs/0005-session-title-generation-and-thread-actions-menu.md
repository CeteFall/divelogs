---
id: 0005
date: 2026-12-15
title: DeepSeek Session Title Generation, Thread Actions Menu & Settings Modal
status: completed
dive_pr: https://github.com/CeteFall/dive/pull/1
---

# 0005 — DeepSeek Session Title Generation, Thread Actions Menu & Settings Modal

## 1. Summary

Added full session lifecycle management, automatic & on-demand DeepSeek session title generation, persistent local provider configuration, and a centered Settings modal overlay to `dive-ui` and `dive-server`.

## 2. Implemented Capabilities

- **SQLite Thread Metadata & Lifecycle** (`crates/dive-proto`, `crates/dive-store`):
  - Extended `ThreadSummary` with `pinned` and `archived` flags (plus idempotent `ALTER TABLE` SQLite migrations).
  - Added full store operations: `get_thread`, `rename_thread`, `set_thread_pinned`, `set_thread_archived`, `set_thread_shared`, `duplicate_thread` (clones all persisted `ThreadEvent`s into a new thread), and `delete_thread`.
- **Automatic & On-Demand Session Title Generation** (`crates/dive-server`):
  - `LocalIpcRequest::GenerateThreadTitle` summarizes the session transcript using the configured DeepSeek/LLM provider and sanitizes quotes/markdown/punctuation.
  - **Thinking-mode token budget lesson**: DeepSeek thinking models spend initial tokens inside `reasoning_content`; setting `max_tokens: 48` caused empty `content` and fallback triggers. Raising `max_tokens: 512` yielded crisp real titles (e.g., `"Checking Cargo.toml Existence in Directory"`).
  - Automatically generates a clean title right after the first completed turn in a fresh thread.
- **Session `···` Action Menu & Sidebar Organization** (`crates/dive-ui`):
  - Added `···` trigger buttons on every sidebar thread row and in the active thread header bar, opening a floating macOS popover with:
    - `Generate title`, `Rename` (inline rename bar with `Enter`/`Esc`), `Pin / Unpin`, `Share in Ocean / Make local only`, `Duplicate thread`, `Copy thread ID`, `Archive / Restore`, and `Delete thread`.
  - Sidebar now separates `PINNED` threads at the top and collapses `Archived (N)` at the bottom.
- **Settings Modal & Local Provider Persistence**:
  - Converted Settings into a centered elevated modal dialog over a dimmed backdrop (`General`, `Keybindings`, `Models`, `Ocean & Dive`) with macOS pill toggle switches and compact segmented controls.
  - Persisted local provider settings in `.dive/llm.json` (`0600`, gitignored), automatically loaded on daemon startup and pre-filled in Settings → `Models`.
