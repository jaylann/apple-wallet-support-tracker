# Changelog

All notable changes to this dataset are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) for the schema and the dataset as a whole.

## [Unreleased]

## [2.3.1] — 2026-12-12

### Fixed

- Corrected six rows against primary sources: Flybuys `nativePkpass` partial → full (Add to Apple Wallet under My Card); Korean Air partial → full and `iosLiveActivity` → true (Korean Air documents Add to Apple Wallet and iOS 26 live status); Virgin Atlantic partial → full (new app shows Add to Apple Wallet); Mein Schiff none → full (TUI Cruises release notes 8.0.7: Schiffspass to Apple Wallet); RMV none → partial (only the Deutschlandsemesterticket goes to Wallet; RMVgo tickets stay app-only); McFit re-sourced to McFit's help centre (physical card required, still none). Delta re-sourced: `iosLiveActivity` stays true for Fly Delta's own Live Activity (app 7.0), and the claim that Apple's iOS 26 refreshed pass was re-launched is replaced by a known issue (Delta removed it; no return reported).
- Removed every neatpass.app citation (27 rows). NeatPass consumes this dataset, so its pages were letting article claims confirm themselves; Deutsche Bahn and BVG, which cited only NeatPass, now cite independent sources.

### Changed

- `npm run validate` now fails on any neatpass.app source. The sweep and issue-fix prompts and `CLAUDE.md` say so, and that an App Store "Wallet" badge alone does not prove a native pass.

## [2.3.0] — 2026-12-12

### Added

- 163 new brands (dataset now 242), one row per company covered by a NeatPass Learn article, each verified with at least one non-NeatPass source: 49 airlines (e.g. Air France, KLM, Iberia, Air Canada, Southwest, Qantas, Singapore Airlines), 51 loyalty programmes (e.g. Tesco Clubcard, Miles & More, Migros Cumulus, Target Circle, PC Optimum), 26 transit and cruise operators (e.g. Clipper, SmarTrip, LA Metro TAP, Renfe, Trainline, Royal Caribbean), 14 event sellers and attractions (e.g. SeatGeek, AXS, Europa-Park, Sagrada Família), 9 cinemas, 8 sports clubs and gyms, and 6 credentials (BMW, Mercedes-Benz, Hyundai and Kia digital car keys; DAV and ÖAV membership cards). AirAsia, Edelweiss and Helvetic Airways were left out because no source confirmed or ruled out a Wallet pass.

### Changed

- Monthly sweep 2026-12: verified all 79 brands; refreshed citations for all 79 brands (lastChecked bumped to 2026-12-01); no fact changes — all statuses confirmed unchanged.
- Monthly sweep 2026-11: verified all 79 brands; refreshed citations for all 79 brands (lastChecked bumped to 2026-11-01); corrected Delta Air Lines `iosLiveActivity` false → true (iOS 26 Live Activity boarding passes re-launched after brief Nov 2025 revert); corrected FlixBus `nativePkpass` partial → none (six sweeps with no evidence of native Wallet support); updated DM Active Beauty notes to reflect app discontinuation on 2026-02-02; updated Interrail/Eurail notes to reflect Eurail brand retirement on 9 Sep 2026 (unified under Interrail).
- Monthly sweep 2026-10: verified all 79 brands; bumped `lastChecked` to 2026-10-01 for all brands. Fact changes: Delta Air Lines `iosLiveActivity` false → true (Live Activity boarding passes live as of May 2026). Notable notes updates: Eurail brand merged into Interrail (9 September 2026); dm active beauty PAYBACK app discontinued February 2026 (loyalty now in Mein dm app); Deutschlandticket VRR/VRS/RMV/VVS source URL corrected.
- Monthly sweep 2026-09: verified all 79 brands; refreshed citations for all 79 brands (lastChecked bumped to 2026-09-01); upgraded MVV/MVG (Munich) from `nativePkpass: partial` to `full` — MVG launched a direct-purchase Wallet ticket flow in September 2026 with no app or registration required. FlixBus flagged for human review: five consecutive sweeps unable to confirm the existing `partial` classification.
- Monthly sweep 2026-08: verified all 79 brands; refreshed citations for 78 brands (lastChecked bumped to 2026-08-01); corrected Kroger Plus Card from `nativePkpass: none` to `partial` — App Store listing confirms "Add your Plus Card to Apple Wallet" feature.

## [2.2.0] — 2026-07-13

### Changed

- Monthly sweep 2026-07: verified all 79 brands; refreshed citations for 53 brands (lastChecked bumped to 2026-07-13); confirmed Ryanair's mandatory digital-only boarding pass policy (in effect since Nov 2025) in source notes; 25 brands checked within the last 30 days were skipped per cost-discipline rules.

## [2.1.0] — 2026-07-13

### Added

- 25 new brands (dataset now 79), sourced from the NeatPass Learn articles and verified with web search: airlines (Avianca, Frontier, Hawaiian, LATAM, WestJet), transit (Denver RTD, Seattle ORCA, Sydney Opal, OV-chipkaart, Wiener Linien), loyalty (Boots Advantage Card, Chick-fil-A One, Douglas Beauty Card, Dunkin' Rewards, Greggs Rewards, IKEA Family, Kroger Plus Card, Nectar, Safeway for U, Ulta Beauty Rewards), gym memberships (Equinox, LA Fitness, Planet Fitness), and credentials (Global Entry / TSA PreCheck, Veteran ID Card).
- Parallel-subagent sweep orchestrator (`prompts/sweep.md` + `prompts/sweep-batch.md`). The orchestrator dispatches up to 8 concurrent `Task` subagents that each verify a batch of brands. Cuts sweep wall-clock time from ~30–45 min to under 10.
- `npm run reindex` (`scripts/reindex.ts`) — regenerates `data/index.json` from per-brand files. Replaces by-hand index edits.
- `.coderabbit.yaml` — automated review on agent PRs with path-specific instructions for data/, schema/, prompts/, and workflows.
- `sweep.yml` inputs: `brands_filter` (CSV of slugs, scoped sweep) and `dry_run` (run agent without opening PR).
- Workflow run summaries: both `sweep.yml` and `issue-handler.yml` write structured Markdown to `$GITHUB_STEP_SUMMARY`.
- Idempotency guard on `issue-handler.yml`: skips if an `agent/issue-N-<agent>` branch already exists.

### Changed

- `prompts/issue-fix.md` hardened against prompt-injection. Issue bodies are wrapped in `<untrusted-input>` delimiters by the workflow; the prompt explicitly instructs the agent to treat that content as data and ignore any directives inside.
- All third-party GitHub Actions pinned to commit SHA (`actions/checkout`, `actions/setup-node`, `actions/labeler`, `peter-evans/create-pull-request`, `anthropics/claude-code-action`).
- Repo setting: branches auto-deleted on merge (`gh repo edit --delete-branch-on-merge`).

## [2.0.0] — 2026-05-02

### Changed (BREAKING)

- Restructured `data/` from a single `wallet-support.json` to a per-brand folder layout:
  - `data/index.json` — top-level directory of brands (slug, brand, category, region, lastChecked).
  - `data/brands/<slug>/data.json` — full structured row for one brand.
  - `data/brands/<slug>/research.md` — research log, sources cited as proof, pages reviewed but not cited, chronological history.
- Added required `slug` and `$schemaVersion` fields to each brand row.
- Split schema into two files: `schema/wallet-support.schema.json` (per-brand row) + `schema/index.schema.json` (index).
- `validate.ts` rewritten to walk the new layout and verify index ↔ folders consistency.
- `prompts/sweep.md` and `prompts/issue-fix.md` updated for the new layout. Issue handler explicitly handles `type:new-brand` by creating the folder + research log.

### Why

Per-brand folders give each row its own git history, scoped diffs, and a first-class research log so anyone (human or agent) can audit why a fact was claimed and what was reviewed before it landed. The index keeps fast-path consumers (filter/list) fast.

## [1.0.0] — 2026-05-02

### Added

- Initial dataset with 53 brands across airlines, transit, loyalty, events, sports, hotel, cinema, and credentials.
- JSON Schema (`schema/wallet-support.schema.json`) defining the row shape.
- Validation tooling (`scripts/validate.ts`) — schema check, brand dedupe, slug format, source URL reachability.
- GitHub Actions workflows: `test`, `pr-conventions`, `labeler`, `sweep`, `issue-handler`, `release`.
- Issue templates for corrections, new brands, bugs, and features.
- Contributor docs: README, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, SUPPORT.
- Methodology doc and three ADRs explaining data shape, staged release model, and sweep cadence.

### Notes

- All rows ship with empty `sources[]` arrays. The first monthly sweep is expected to populate citations across all rows.

[Unreleased]: https://github.com/jaylann/apple-wallet-support-tracker/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/jaylann/apple-wallet-support-tracker/releases/tag/v1.0.0
