# 0017 — T3-Style Settled Sidebar View (`Working` Cards, `Settled` List & Pagination)

- **Date**: 2026-12-16
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Status**: Implemented & Verified

## Summary

Redesigned the flat sidebar mode into a T3-style **`Settled`** view (configured alongside **`Projects`** in `Settings → General → Sidebar`), replacing project-folder grouping with collapsible **`Working`** rich cards, collapsible **`Settled`** compact rows, deterministic 2-letter project monogram badges, and incremental **`Show N more`** pagination.

## Changes

### Project Monograms & Badges (`crates/dive-ui/src/app/helpers.rs`)
- Renamed `SidebarViewMode::Sessions` to `SidebarViewMode::Settled` (default view).
- Added `project_monogram` (multi-word initials such as `search_gold → SG`, single-word first+last letters such as `dive → DE`, `homelab → HB`, and `NP` for `No Project`) and `project_badge_palette` for deterministic tinted badges.

### Collapsible `Working` & `Settled` Sections (`crates/dive-ui/src/app/sidebar.rs`, `mod.rs`)
- **`Working` (collapsible)**: Flat chronological list across all projects (no folder grouping), each rendered as a 3-line rich card:
  - Line 1: Colored 2-letter monogram badge + project name + streaming pulse indicator + relative active time (swapping to `...` on hover).
  - Line 2: Session title with title-rewrite caret animation.
  - Line 3: Laptop icon + host name on the left, Ocean dot + provider brand mark on the right.
- **`Settled` (collapsible)**: Compact 1-line rows for settled (`archived`) sessions showing a muted monogram badge + truncated title + relative active time (swapping to `...` on hover).
- **Incremental `Show N more` pagination**: Both `Working` and `Settled` sections show 10 items by default and reveal a `⌄ Show N more` row (`min(25, remaining)`) when longer, expanding by +25 items per click (bypassed automatically while searching).

### Settings & Menu Copy (`crates/dive-ui/src/app/settings.rs`, `overlays.rs`, `actions.rs`)
- Updated `Settings → General → Sidebar` options to `Settled` / `Projects`.
- Updated thread menu action wording to `Settle` / `Reopen`.

## Verification

- `cargo build --workspace` and `cargo test --workspace` pass with zero warnings across all 12 crates.
- Smoke-launched `./target/debug/dive-ui` cleanly.
