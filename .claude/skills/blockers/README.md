# /blockers — workspace blocker registry skill

A Claude Code skill for tracking external blockers — API keys, vendor selections, architectural decisions, regulatory engagements — that the assistant cannot resolve without user input. Hand-curated registry, auto-detection of resolved env-var blockers, hard rule against ever writing secrets to disk or chat.

## What it solves

When you're shipping multi-workstream work and a workstream parks because you don't have a Stripe key / haven't picked an OCR vendor / haven't engaged a CPA / haven't decided where the advisor portal lives, the conversation forgets. Two weeks later the keys arrive and nobody remembers the four workstreams that were waiting on them. `/blockers` is the structured ledger that survives across sessions.

## Install

1. Copy `.claude/skills/blockers/` into the `.claude/skills/` directory of your workspace.
2. Copy `template-config.yaml` to `<workspace-root>/blockers.config.yaml`. Edit the `apps` list — for each app, set a unique 2-letter `prefix` (used for blocker ids), the repo `path`, and the `envFile` path.
3. Copy `template-blockers.md` to `<workspace-root>/blockers.md` (or wherever you set `registry:` in the config).
4. Optionally seed the registry with one or more blockers via `/blockers add`.

## Subcommands

- `/blockers` — list every unresolved blocker (table view, sorted P0 → P3, oldest first within each band).
- `/blockers <id-or-name>` — focus one blocker. Accepts numerical id (`LD-0001`) or human name (`stripe-sandbox-keys`). Interactively resolve based on type.
- `/blockers resolved` — show the resolved log.
- `/blockers add` — interactive add-a-new-blocker flow.
- `/blockers check` — pure scan; no prompts. For every env-var blocker, check whether the named env vars are present in the configured env file. Auto-flips status to `resolved-detected` (which the user then confirms).

## Blocker fields (v2)

Every blocker carries:

| Field | Purpose |
|---|---|
| `id` | Numerical app-prefixed id, e.g. `LD-0001`. Auto-allocated by `/blockers add`. Immutable + monotonic. |
| `name` | Human-readable slug, e.g. `stripe-sandbox-keys`. Used in `dependsOn` references and log lines. |
| `title` | One-line description. |
| `app` | App key from `blockers.config.yaml`. |
| `type` | One of `env-var`, `architecture-decision`, `scope-decision`, `external-engagement`, `provider-port`. |
| `urgency` | `P0` (critical) → `P3` (low). |
| `status` | `unresolved` → `resolved-detected` → `resolved-confirmed` (also `superseded`, `wontfix`). |
| `date` | Date the blocker was identified (`YYYY-MM-DD`). |
| `daysOpen` | Computed live: today − `date`. |
| `workstreams` | Workstream IDs gated by this blocker. |
| `envVars`, `source`, `unblocks`, `needed`, `notes`, `dependsOn`, `resolvedAt` | See SKILL.md for full spec. |

## Urgency scale

- **P0** — Critical. Production blocked, money on the line, or cannot ship anything.
- **P1** — High. Blocks an active or near-term workstream (current quarter).
- **P2** — Medium. Blocks a planned workstream (next quarter or two).
- **P3** — Low. Blocks future / nice-to-have work; safe to defer indefinitely.

## Hard rules

- Never writes secrets anywhere — not to the registry, not to a log, not to chat.
- Refuses if you paste a secret value inline. Tells you to drop it into the env file directly, then re-run `/blockers check`.
- Auto-detected resolution is provisional (`resolved-detected`); only your explicit confirmation flips it to `resolved-confirmed`.
- Never deletes a blocker — resolution is a status flip + log append.
- Numerical ids are immutable + monotonic; once `LD-0007` is allocated, that number is permanently associated with that blocker even if it's later marked `wontfix` or `superseded`.
- Always shows the app name in the table view AND the focused card.

## Five blocker types

| Type | Resolution path |
|---|---|
| `env-var` | Drop the named vars into the named env file. `/blockers check` auto-detects. |
| `architecture-decision` | Answer the question inline. Answer is persisted to the registry. |
| `scope-decision` | Same as architecture-decision but for product/business scope (pricing, tier thresholds, etc.). |
| `external-engagement` | Track engagement status in notes. Resolution timeline lives in notes; the entry stays `unresolved` until the deliverable lands. |
| `provider-port` | Drop the keys (env-var part) AND a future session does the mechanical port work. |

## Files this skill touches

- `<workspace-root>/blockers.md` — the registry. Reads everything; only writes the `status`, `resolvedAt`, and `daysOpen` YAML fields.
- `<workspace-root>/blockers.config.yaml` — workspace setup. Read-only at runtime.
- `<app>/<envFile>` — env files referenced by env-var blockers. Read-only.

The skill never touches plan files (`docs/plans/*.md`), changelogs, or any other workspace state.

## Lifecycle integration

When a blocker resolves to `resolved-confirmed`, the skill scans for other blockers that depend on it (via the optional `dependsOn` field — references the human `name`, not the numerical id) and lists them as "now potentially unblocked." It also offers to start the next round of work on the unblocked workstream(s) via the normal session flow. It does NOT auto-edit plan files or session logs — surfacing the next step is enough.

## License

MIT — see [LICENSE](../../LICENSE) at the repo root if you cloned from GitHub.
