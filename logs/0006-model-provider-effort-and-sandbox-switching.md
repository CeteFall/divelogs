# 0006 — Multi-Provider, Model, Reasoning Effort & Sandbox Mode Switching

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Added end-to-end runtime switching for **Model Providers**, **Models**, **Reasoning Effort** (`Off`, `Low`, `Medium`, `High`, `Max`), and **Sandbox Modes** (`Read-only`, `Worktree`, `Full Access`) across the entire DAG (`dive-proto` → `dive-sandbox` / `dive-llm` / `dive-harness` → `dive-server` → `dive-ui`), backed by persistent `0600` configuration (`.dive/runtime.json`) with automatic legacy migration from `.dive/llm.json`.

## Architecture Changes

### Layer 0 — `dive-proto`
- Added [`crates/dive-proto/src/runtime.rs`](https://github.com/CeteFall/dive/blob/main/crates/dive-proto/src/runtime.rs):
  - `ReasoningEffort` (`Off`, `Low`, `Medium`, `High`, `Max`) with API wire mapping (`as_api_str`).
  - `SandboxMode` (`ReadOnly`, `WorktreeOnly`, `FullAccess`).
  - `ProviderProfile` (secret-free public view with `has_api_key` flag) and `RuntimeSettingsSnapshot`.
- Extended `LocalIpcRequest` with `GetRuntimeSettings`, `SelectProvider`, `SelectModel`, `SetReasoningEffort`, `SetSandboxMode`, `UpsertProvider`, and `DeleteProvider`, returning `LocalIpcResponse::RuntimeSettings(RuntimeSettingsSnapshot)`.

### Layer 1 & 2 — `dive-sandbox`, `dive-llm`, `dive-harness`
- **`dive-sandbox`**:
  - Added `SandboxPolicy::read_only(root)` (blocks `run_command` via `SandboxError::ReadOnlyBlocked`) and `SandboxPolicy::full_access(root)` (bypasses worktree path confinement and host env scrubbing when explicitly selected locally).
  - Kept `SandboxPolicy::strict(root)` as the default `WorktreeOnly` mode and enforced it unconditionally on remote `SubmitThreadPrompt` RPCs to preserve the zero-trust boundary.
- **`dive-llm`**:
  - Extended `CompletionRequest` with `reasoning_effort: ReasoningEffort` and serialized `"reasoning_effort"` into the OpenAI-compatible payload whenever reasoning is enabled and effort is not `Off`.
- **`dive-harness`**:
  - Blocked `write_file` in `ReadOnly` mode while keeping `read_file` and `list_dir` functional for read-only codebase inspection.
  - Added `HarnessEngine::with_reasoning_effort(...)` to propagate effort settings into every turn.

### Layer 3 — `dive-server` & `dive-cli`
- Replaced single-endpoint `llm.json` storage with multi-provider `PersistedRuntimeConfig` saved to `<data_dir>/runtime.json` (`0600` permissions).
- Automatic first-boot migration: if `runtime.json` does not exist and legacy `llm.json` is present, migrates the user's endpoint into an active provider profile alongside built-in `DeepSeek` and `Ollama (Local)` presets.
- Preserves existing API keys when updating a provider with a blank key field and prevents deleting the last configured provider.

### Layer 4 — `dive-ui`
- **Composer Quick-Switchers**:
  - Three interactive pills in the bottom composer bar (`<Provider> · <Model> ▾`, `Effort: <Level> ▾`, `<Sandbox> ▾`) opening floating click-away / `Esc`-dismissible popovers aligned directly above the composer.
  - Clear amber visual indicator whenever `Full Access` sandbox mode is active.
- **Settings → `Models` (`⌘3`)**:
  - Compact `Execution` card with segmented controls for `Reasoning effort` and `Sandbox mode`.
  - `Providers` list with one-click `Use`, icon `Edit`/`Delete`, and clickable model chips.
  - `Add / Edit Provider` form supporting multiple comma-separated models per provider.
- **Iconography & Chrome De-cluttering ([icons.rs](https://github.com/CeteFall/dive/blob/main/crates/dive-ui/src/icons.rs))**:
  - Introduced an embedded monochrome SVG icon module (`gpui::svg().data(...)`) replacing ASCII/Unicode placeholders (`>`, `v`, `✓`, `▾`, `×`, `···`) and verbose text buttons.
  - Fixed integrated macOS titlebar (`title: None`, `traffic_light_position: (16, 16)`) and moved the `Dive` brand mark into a cleanly aligned sidebar row while keeping top window chrome minimal (icon-only sidebar toggle & new-thread actions).
  - Removed redundant header chrome (hardcoded branch pill, duplicate model pill, `View:` toggle), verbose empty-state marketing copy/chips, and footer daemon noise (`mac-whale`, `0 peers`, `⌘,`), leaving a calm single-row `Settings` footer and borderless ghost-pill composer controls with an icon-only send button.

## Verification

- `cargo build -p dive-cli -p dive-ui`: clean build, zero warnings on `dive-ui`.
- `cargo test --workspace`: all unit and E2E tests pass, including:
  - `dive-sandbox`: `read_only_blocks_commands_and_full_access_allows_external_paths`
  - `dive-harness`: `read_only_allows_read_and_list_but_blocks_write_and_exec`
  - `dive-server`: `migrates_legacy_llm_json_and_switches_runtime_settings`
- Live DeepSeek E2E test verified `reasoning_effort` request acceptance, tool loop execution, and automatic session title generation.
