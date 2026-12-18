# 0029 — Configurable Context Windows, Thinking Signatures, Mainstream Compaction Alignment & Tasks Dock Auto-Collapse

- **Date**: 2026-12-17
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed

## Summary

Eliminated hardcoded context-window and output-token limits across all layers in favor of provider configuration + `/models` metadata auto-discovery, added end-to-end Anthropic/DeepSeek thinking `signature` capture and passback for lossless multi-step KV-cache preservation, aligned compaction thresholds and hot-tail budgets with mainstream harness conventions (`80%` trigger, proportional hot-tail sizing), and fixed the Unified Execution Dock Tasks (`Plan`) drawer not auto-collapsing upon checklist or turn completion.

## Key Changes

1. **Configurable & Auto-Discoverable Context Windows and Max Output Tokens (`dive-proto`, `dive-llm`, `dive-harness`, `dive-server`, `dive-cli`, `dive-ui`)**:
   - Unified default model context window resolution in `dive_proto::runtime::default_model_context_window` and added shorthand parsing (`parse_token_count_shorthand`, e.g., `128k`, `200k`, `1m`, `1048576`).
   - Added `context_window`, `max_output_tokens`, and discovered `model_context_windows: BTreeMap<String, usize>` to `ProviderProfile` (`resolve_context_window` priority: explicit provider override → `/models`-discovered metadata → canonical model default).
   - Added `fetch_models_with_metadata()` in `dive-llm` to parse `context_length` / `context_window` / `max_context_length` / `input_token_limit` from OpenAI/Anthropic/OpenRouter-style `/models` responses and cache them automatically in `dive-server`.
   - Wired `active_context_window` and `active_max_output_tokens` through `dive-server` into main, no-project, and `SubagentRegistry` child `HarnessEngine` instances; removed the duplicate `model_context_window` table in `dive-ui`.
   - Exposed `--context-window` and `--max-output-tokens` flags on `dive providers add-preset` / `add-custom` in `dive-cli` and added matching fields in the GPUI Settings → Models form.

2. **Thinking `signature` Persistence & Passback (`dive-proto`, `dive-llm`, `dive-harness`)**:
   - Added backward-compatible `reasoning_signature: Option<String>` to `InferenceMessage`, `InferenceResponse`, and `ThreadEvent::ToolInvoked`.
   - Updated Anthropic Messages SSE (`signature_delta`) and non-streaming parsers in `dive-llm` to capture cryptographic thinking signatures and echo signed `thinking` blocks back on both Claude and DeepSeek-on-Anthropic upstreams (while continuing to safely omit unsigned thinking on strict Claude endpoints).
   - Preserved `reasoning_signature` alongside `reasoning_content` across intra-turn history replay in `dive-harness` and cleared it when stripping reasoning in compacted hot tails or hard-budget drops.

3. **Mainstream Compaction Threshold & Proportional Hot-Tail Alignment (`dive-harness`)**:
   - Aligned default `COMPACTION_TRIGGER_PCT` from `82%` → `80%` and exposed `HarnessEngine::with_compaction_trigger_pct(pct)` (clamped `50..=95`).
   - Replaced the hardcoded `92%` override ceiling with derived `hard_compaction_override_pct(trigger_pct) = (trigger_pct + 10).min(95)`.
   - Replaced flat hardcoded hot-tail token caps (`10_000` / `3_000` / `1_500`) with proportional scaling: `hot_tail_token_budget(budget) = (budget / 10).clamp(2_000, 32_000)` and proportional per-output / write-arg folding thresholds so 128K, 200K, and 1M context windows all scale smoothly without thrashing.

4. **Tasks (`Plan`) Dock Auto-Collapse on Completion (`dive-ui`)**:
   - Added edge-triggered completion tracking (`execution_dock_plan_all_completed` + `should_auto_collapse_plan_tab` + `sync_execution_dock_plan_completion`) so an expanded Tasks drawer automatically collapses as soon as all checklist items transition to `completed` mid-turn, or whenever the active turn completes, fails, or is cancelled—without interfering with manual re-inspection or open subagent transcript tabs.
   - Also reset execution dock state cleanly when deleting the active thread.

5. **Validation on Full End-to-End Trace (`deepseek-flash` on ModelHub)**:
   - Verified zero-bottleneck harness behavior over a 194-step, 222-tool-call, 390K-context session: **0 compactions**, **99.66% KV-cache hit rate** (0 cache drops), **193/193 thinking signatures captured**, **285.8 tok/s** effective output throughput, and **0.6s total harness/IPC/DB overhead** across 41.7 minutes (`~3ms/step`).

## Verification

- `cargo clippy --offline --workspace --all-targets -- -D warnings`: 0 warnings across all 11 crates.
- `cargo test --offline --workspace`: all unit & E2E tests passing (`dive-proto`, `dive-llm` 18/18, `dive-harness` 32/32, `dive-server` 6 + 3 e2e, `dive-ui` 22/22 incl. `plan_tab_auto_collapses_when_tasks_complete_or_turn_ends`, plus all remaining crates).
- `cargo build --release --offline -p dive-cli -p dive-ui`: release binaries compiled cleanly.
