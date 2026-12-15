# Divelogs — Agent Guidelines & Project Memory

This repository (`CeteFall/divelogs`) stores important development logs, architecture decision records (ADRs), RFCs, and milestone journals for [`CeteFall/dive`](https://github.com/CeteFall/dive).

## Workflow Rules (Mandatory)

- Every significant development milestone or architectural change in `~/github/CeteFall/dive` MUST have a corresponding devlog entry here under `logs/`.
- **Cross-repo PR pairing**: Whenever a PR is opened in `CeteFall/dive`, open a corresponding reference PR in `CeteFall/divelogs` and cross-link both PRs:
  - Include `Dive PR: CeteFall/dive#<number>` (or full GitHub URL) in the devlog frontmatter/header and in this repo's PR description.
  - Link back to this repo's PR (`CeteFall/divelogs#<number>`) from the `CeteFall/dive` PR description.
- Name log files sequentially with zero-padded numeric prefixes and kebab-case slugs:
  - `logs/0001-short-topic-slug.md`
- Always double-sign commits with both DCO sign-off and cryptographic signature: `git commit -s -S`.
