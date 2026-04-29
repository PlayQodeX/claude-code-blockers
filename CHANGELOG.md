# Changelog

## v2 — 2026-04-29

### Added
- **Numerical `id` field** with per-app prefix (e.g. `LD-0001` for Ledger blocker #1). Auto-allocated by `/blockers add`. Immutable + monotonic — once allocated, never reused. The `id` accepts the same blocker as the human `name` for any subcommand argument.
- **`name` field** carries the human-readable slug that previously lived in `id` (e.g. `stripe-sandbox-keys`). Used for `dependsOn` references and log lines.
- **`date` field** records the day the blocker was identified (`YYYY-MM-DD`). Set once at registration; never edited.
- **`daysOpen` derived field** computed live on every render: today − `date` for unresolved blockers, `resolvedAt` − `date` for resolved ones. Surfaces aging.
- **`urgency` field** with the standard dev priority scale: `P0` (critical) → `P1` (high) → `P2` (medium) → `P3` (low). Drives the table view sort order.
- **`prefix` field per app** in `blockers.config.yaml` — 2-letter UPPERCASE, unique across apps. Drives the numerical id allocation.

### Changed
- **Table view sort order**: P0 first, then P1, P2, P3 — within each urgency band, oldest blockers (highest `daysOpen`) surface higher.
- **Subcommand argument**: `/blockers <id-or-name>` now accepts either the numerical id or the human name interchangeably.
- **Resolution log format** now carries both `id` and `name` per row.

### Migration from v1

Existing v1 entries need three new YAML fields each: `id`, `urgency`, `date`. The prior v1 `id` becomes `name`. There is no programmatic migration; hand-edit the registry once.

For a workspace with N apps, also add a `prefix:` line to each app entry in `blockers.config.yaml` — pick 2 unique letters per app.

---

## v1 — 2026-04-28

Initial release. Single `id` field (slug-based), no urgency, no date tracking, no numerical ids.
