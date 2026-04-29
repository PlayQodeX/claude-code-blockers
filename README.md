<p align="center">
  <img src="./assets/readme-banner.png" alt="claude-code-blockers" width="100%">
</p>

# claude-code-blockers

A Claude Code skill that tracks **external blockers** — API keys, vendor selections, architectural decisions, regulatory engagements — that the assistant cannot resolve without information from outside the chat. Hand-curated registry, auto-detection of resolved env-var blockers, hard rule against ever writing secrets to disk or chat.

## What it solves

When you're shipping multi-workstream work and a workstream parks because you don't have a Stripe key / haven't picked an OCR vendor / haven't engaged a CPA / haven't decided where some piece of UI lives, the conversation forgets. Two weeks later the keys arrive and nobody remembers the four workstreams that were waiting on them.

`/blockers` is the structured ledger that survives across sessions. Hand-edit a markdown file once per blocker; the assistant maintains the rest.

## Install

In your workspace root:

```bash
# 1. Drop the skill into your workspace
git clone https://github.com/playqodex/claude-code-blockers /tmp/blockers
cp -r /tmp/blockers/.claude/skills/blockers .claude/skills/

# 2. Copy the templates
cp /tmp/blockers/.claude/skills/blockers/template-config.yaml ./blockers.config.yaml
cp /tmp/blockers/.claude/skills/blockers/template-blockers.md  ./blockers.md

# 3. Edit blockers.config.yaml -- for each app set a unique 2-letter
#    `prefix` plus the repo `path` and `envFile` paths
# 4. Run /blockers in Claude Code -- the skill registers automatically
```

For a single-repo project, `blockers.config.yaml` has one app entry pointing at `.`. For a multi-app monorepo, add one entry per app — see the [`examples/`](./examples) folder.

## Subcommands

| Command | What it does |
|---|---|
| `/blockers` | Table view of every unresolved blocker, sorted by urgency (P0 first), then days-open desc within each band. |
| `/blockers <id-or-name>` | Focus one blocker. Accepts the numerical id (`LD-0001`) or the human name (`stripe-sandbox-keys`). Interactively resolve based on type. |
| `/blockers resolved` | Read-only resolved log. |
| `/blockers add` | Interactive add-a-new-blocker flow. Auto-allocates the numerical id from the chosen app's prefix. |
| `/blockers check` | Pure scan; no prompts. Auto-flips env-var blockers to `resolved-detected` when their vars appear in the configured env file. |

## Blocker fields

Every blocker carries:

| Field | Purpose |
|---|---|
| `id` | Numerical app-prefixed id, e.g. `LD-0001`. Auto-allocated. Immutable + monotonic — once allocated, never reused. |
| `name` | Human-readable slug, e.g. `stripe-sandbox-keys`. Used in `dependsOn` references and log lines. |
| `title` | One-line description. |
| `app` | App key from `blockers.config.yaml`. |
| `type` | One of the five blocker types below. |
| `urgency` | `P0` (critical) → `P3` (low). |
| `status` | `unresolved` → `resolved-detected` → `resolved-confirmed` (also `superseded`, `wontfix`). |
| `date` | Date the blocker was identified (`YYYY-MM-DD`). Set once; never edited. |
| `daysOpen` | Computed live: today − `date` (or `resolvedAt` − `date` for resolved blockers). |
| `workstreams`, `envVars`, `source`, `unblocks`, `needed`, `notes`, `dependsOn`, `resolvedAt` | See [`SKILL.md`](./.claude/skills/blockers/SKILL.md) for full spec. |

## Urgency scale

- **P0** — Critical. Production blocked, money on the line, or cannot ship anything.
- **P1** — High. Blocks an active or near-term workstream (current quarter).
- **P2** — Medium. Blocks a planned workstream (next quarter or two).
- **P3** — Low. Blocks future / nice-to-have work; safe to defer indefinitely.

## Five blocker types

| Type | When to use | Resolution path |
|---|---|---|
| `env-var` | Missing API key, secret, or environment variable | Drop the named vars into the named env file. `/blockers check` auto-detects. |
| `architecture-decision` | Open call about how something is structured | Answer the question inline. Answer is persisted to the registry. |
| `scope-decision` | Open call about product/business scope (pricing, tier thresholds, vendor choice) | Same as architecture-decision but for non-technical scope. |
| `external-engagement` | Waiting on a third party (auditor, CPA, vendor procurement) | Track engagement status in notes. Stays `unresolved` until the deliverable lands. |
| `provider-port` | Have the keys; just need the mechanical wrapper code | Resolves once keys exist; the port itself becomes a normal session task. |

## Hard rules wired in

- **Never writes secrets to disk or chat.** Refuses if you paste a secret value inline. Tells you to drop it into the env file directly, then re-run `/blockers check`. Specifically refuses Stripe (`sk_*`, `pk_*`), AWS (`AKIA*`, `ASIA*`), and any string >40 chars of mixed-case alphanumerics + base64 chars.
- **Auto-detected resolution is provisional.** `resolved-detected` is the auto state from `/blockers check`; only your explicit confirmation flips it to `resolved-confirmed`. A stray env var should never silently mark a blocker done.
- **Never deletes a blocker.** Resolution is a status flip + log append. The audit trail is load-bearing.
- **Numerical ids are immutable + monotonic.** Once `LD-0007` is allocated, that number is permanently associated with that blocker even if it's later marked `wontfix` or `superseded`. New blockers always get the next available number.
- **Always shows the app name.** Both in the table view and the focused-card view. A blocker that affects multiple apps lists each one separated by ` + `.
- **Lifecycle integration.** When a blocker resolves to `resolved-confirmed`, the skill scans for other blockers that depend on it (via the `dependsOn` field — references the human `name`, not the numerical id) and lists them as "now potentially unblocked." Then offers to start the next round of work. Never auto-edits plan files or changelogs.

## Status values

```
unresolved → resolved-detected (auto, env-var only)
unresolved → resolved-confirmed (user, any type)
resolved-detected → resolved-confirmed (user)
resolved-detected → unresolved (user, if the auto-detection was wrong)
any → superseded | wontfix (user)
```

## Files

| Path | Owner | Editable by skill? |
|---|---|---|
| `.claude/skills/blockers/SKILL.md` | Skill | Read-only at runtime. |
| `<workspace-root>/blockers.config.yaml` | You | Read-only at runtime. Edit by hand to add/remove apps. |
| `<workspace-root>/blockers.md` | You + skill | Hand-seeded; the skill flips `status` + `daysOpen` + appends to the resolution log. Body text is never overwritten. |
| `<app>/.env` (or whatever you set) | You | Read-only. The skill never writes to env files. |

## Example configurations

See [`examples/`](./examples) for:
- `single-repo-config.yaml` — one app
- `multi-repo-config.yaml` — monorepo with 8 apps (Atlas Labs pattern)

## Changelog

See [`CHANGELOG.md`](./CHANGELOG.md).

## License

MIT — see [LICENSE](./LICENSE).

## Compatibility

Claude Code (Anthropic CLI). Skill discovery happens automatically on workspace open; the `/blockers` command becomes available once `.claude/skills/blockers/SKILL.md` is present.
