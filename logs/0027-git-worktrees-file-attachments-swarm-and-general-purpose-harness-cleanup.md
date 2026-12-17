# 0027 — Isolated Git Worktrees, File Attachments, `/swarm`, Incremental Todos & General-Purpose Harness Cleanup

- **Date**: 2026-12-17
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Added first-class isolated Git worktree sessions, end-to-end file attachments (with provider Files API upload and inline fallback), the `/swarm` slash command, and incremental `todo_write` updates across the workspace, then audited and stripped all benchmark-specific overfitting from the harness, sandbox, LLM provider, CLI, and test suites so Dive stays strictly general-purpose.

## Key Changes

1. **Isolated Git Worktree Sessions (`dive-proto`, `dive-store`, `dive-server`, `dive-cli`, `dive-ui`)**:
   - Added `GitWorktreeInfo`, `WorktreeListSnapshot`, and thread worktree metadata (`project_root`, `worktree_branch`, `managed_worktree`) across protocol, SQLite persistence, and local IPC (`ListWorktrees`, `CreateWorktree`, `RemoveWorktree`, `PruneWorktrees`, atomic worktree creation on `CreateThread`, and optional worktree cleanup on `DeleteThread`).
   - Added `crates/dive-server/src/worktree.rs` managing Dive-scoped Git worktrees safely (dirty-worktree guards, primary checkout protection, branch cleanup).
   - Added `dive worktrees list|create|remove|prune` and `dive threads create --worktree|--branch|--base` CLI commands, plus GPUI worktree creation/management UI, sidebar grouping under `project_root`, and branch search.

2. **End-to-End File Attachments & Provider Files API (`dive-proto`, `dive-llm`, `dive-harness`, `dive-server`, `dive-ui`)**:
   - Added `FileAttachment` support across `ThreadEvent::UserMessage`, `InferenceMessage`, RPC, and local IPC, with context token estimation and old-turn stripping.
   - Added multipart `/files` upload with per-file caching and automatic inline text / PDF base64 fallback in `DeepSeekProvider` (both OpenAI-compatible and Anthropic Messages protocols), plus GPUI composer file attachment management.

3. **`/swarm` Command & Incremental `todo_write` Updates (`dive-harness`, `dive-ui`)**:
   - Added the `/swarm <task>` slash command, expanding at inference time into a clean coordinator directive while keeping persisted user messages unaltered.
   - Added incremental `updates` (`id` + `status`) to `TodoWriteTool` and `Tool::sync_thread_history` hydration across turns, plus UI live/persisted work-log disclosure improvements and multi-stream tracking.

4. **General-Purpose Harness & Codebase Cleanup (De-Overfitting)**:
   - **Host Environment & System Prompts (`dive-server`, `dive-harness`)**: Replaced hardcoded `PATH` tool probing, macOS `find -printf` notes, and GNU `timeout` absence warnings in `cached_host_environment_summary()` with a minimal `- Host: <OS>, arch=<arch>` summary. Cleaned up `build_agent_system_prompt()`, `SubagentTool` schema (`default 24`, `max 64`), and `/swarm` guidance to be neutral and general-purpose.
   - **Sandbox & Command Tools (`dive-sandbox`, `dive-harness`)**: Removed specialized early-stop options (`idle_timeout_secs`, `stop_on_pattern`, `kill_on_stop`, `until_pattern`, `RunOptions`, `PromoteReason`, `ForegroundOutcome::StoppedEarly`) in favor of standard `timeout_secs`, `run_in_background`, 30s auto-promotion, `job_output(wait_secs)`, `job_list`, and `job_kill`. Trimmed binary-disassembly tools (`readelf`/`objdump`/`nm`/`addr2line`/`otool`/`xxd`/`hexdump`/`od`) from the read-only shell parallel whitelist.
   - **Protocol-Accurate Compaction & Context Accounting (`dive-proto`, `dive-llm`, `dive-harness`, `dive-ui`)**: Added `finish_reason: Option<String>` to `InferenceResponse` (populated from OpenAI `finish_reason` and Anthropic `stop_reason`), replacing brittle trailing-punctuation truncation heuristics (`looks_like_truncated_summary`) with `is_truncated_summary` (`length`/`max_tokens`, empty output, or unbalanced code fences). Removed the benchmark-tuned `380_000` default soft compaction cap (`soft_compaction_tokens` now defaults to `None`, compacting strictly at 82% of the model context window) and removed internal/non-public model names (`deepseek-flash`, `deepseek-v4`) from context-window lookups.
   - **Harness & Provider Simplification (`dive-harness`, `dive-llm`, `dive-cli`)**: Removed `TodoStalenessTracker` urgent UI-nagging reminders, removed hardcoded `reasoning_effort`/`max_tokens` overrides on the `web_search` fallback call, deleted the external-archive-only `dive trace` subcommand (`crates/dive-cli/src/trace.rs`), and sanitized test fixtures and comments across all crates.

## Verification

- `cargo fmt && cargo clippy --offline --workspace --all-targets -- -D warnings && cargo test --offline --workspace`: zero warnings, all 94 unit/E2E tests passing across all 11 crates (`dive-auth` 3, `dive-harness` 29, `dive-island` 1, `dive-llm` 17, `dive-net` 1, `dive-proto` 3, `dive-sandbox` 9, `dive-server` 6 + 3 e2e, `dive-store` 1, `dive-ui` 21; 1 live-endpoint test ignored).
