# 0012 — Composer Triggers (`@ files`, `$ skills`, `/ commands`) & Unified Model/Effort Bar

- **Date**: 2026-12-15
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Upgraded the `dive-ui` composer into a command-driven authoring surface supporting inline `@ files`, `$ skills`, and `/ commands` autocomplete with keyboard navigation (`↑` / `↓` / `Tab` / `Enter` / `Esc`), paired with a streamlined composer toolbar displaying a paperclip attachment trigger on the left and a unified `[Brand Mark] <Model> <Effort>` selector plus circular send/running button on the right.

## Changes

### Composer Trigger Engine (`crates/dive-ui/src/composer_triggers.rs`)
- **`@ files`**: Detects trailing `@<query>` tokens and fuzzy-ranks relative file paths from the active project directory using an asynchronous, bounded recursive walker (up to 2,500 files, skipping `.git`, `target`, `node_modules`, `.dive`, `dist`, `build`, `.next`, `__pycache__`, and `.venv`).
- **`$ skills`**: Discovers workspace and user `SKILL.md` definitions from `<project>/.dive/skills/*/SKILL.md`, `<project>/.agents/skills/*/SKILL.md`, and `~/.dive/skills/*/SKILL.md` (parsing YAML frontmatter `name` & `description`), merged with 6 built-in engineering skills (`$review`, `$explain`, `$test`, `$refactor`, `$debug`, `$commit`). On submit, referenced `$skill` tokens automatically append concise skill instructions to the outgoing prompt.
- **`/ commands`**: Supports 10 leading slash commands (`/new`, `/clear`, `/model`, `/effort`, `/sandbox`, `/terminal`, `/changes`, `/settings`, `/title`, `/compact`) selectable from autocomplete or executed directly on `Enter`.

### TextInput Navigation & Change Events (`crates/dive-ui/src/text_input.rs`)
- Added `InputChangedEvent` emitted on text insertions, deletions, IME updates, undo, and redo so the composer reacts live to `@`, `$`, and `/` tokens.
- Added `InputNavEvent` (`Up`, `Down`, `Tab`) wired via GPUI actions (`NavUp`, `NavDown`, `NavTab`) so users can navigate and accept completions without leaving the composer.

### Streamlined Composer Toolbar & Unified Model/Effort Display (`crates/dive-ui/src/app.rs`, `crates/dive-ui/src/icons.rs`)
- Updated the composer placeholder to `"Ask anything. @ files, $ skills, / commands"`.
- Added SVG icons `Icon::Paperclip`, `Icon::FileCode`, and `Icon::CommandIcon`.
- Redesigned the composer bottom bar:
  - **Left**: minimal paperclip button (`Icon::Paperclip`) with active attachment count badge, alongside the subtle Sandbox / No-Project indicator.
  - **Right**: unified `[Brand Mark] <Active Model> <Effort>` trigger (provider-tinted emblem, bright model name, muted effort label) and circular Send (`Icon::ArrowUp`) / Running (`Icon::Square` on red circle) button.
- Integrated an inline **Effort** segmented control (`Off` / `Low` / `Medium` / `High` / `Max`) directly inside the right-aligned `ProviderModel` popover, while keeping `/effort` linked to the dedicated `Effort` popover.
- Added the floating `render_composer_autocomplete_overlay` card above the composer (respecting sidebar width, side panel width, and bottom terminal height) with `Esc` dismissal priority.

## Verification

- Added unit tests in `composer_triggers::tests` (`parses_file_skill_and_slash_triggers`, `discovers_workspace_skill_md_and_expands_prompt`).
- Verified `cargo test --workspace` (33 passed, 0 failed, 1 live-endpoint ignored) and `cargo build -p dive-cli -p dive-ui` with zero warnings in `dive-ui`.
