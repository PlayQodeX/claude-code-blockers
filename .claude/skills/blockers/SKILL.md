---
name: blockers
description: Track external blockers that need user input (API keys, scope decisions, vendor selections, CPA reviews) outside the chat. Use when the user runs /blockers, /blockers <id>, /blockers resolved, /blockers add, or /blockers check. Also surface this skill proactively when a workstream is parked because of a missing key, a deferred architecture decision, or any "needs founder input" condition — offer to register it as a blocker.
---

# /blockers — workspace blocker registry

A workspace-scoped registry for things the assistant cannot resolve on its own — API keys, vendor selections, architectural decisions, regulatory engagements, anything that needs information from outside the chat.

**The user invokes this with `/blockers [subcommand]`. The skill is the file at `.claude/skills/blockers/` plus a hand-curated registry at the workspace root.**

---

## Files this skill reads and writes

| Path | Purpose | Editable by skill? |
|---|---|---|
| `<workspace-root>/blockers.md` | The registry. Hand-seeded once; the skill flips status fields as items resolve. | Yes — status fields and `resolvedAt` only. Never overwrites the body. |
| `<workspace-root>/blockers.config.yaml` | Workspace setup (apps, env file paths). Created once at install. | Read-only after install. |
| `<app>/.env`, `<app>/.env.local`, `<app>/.env.example` | Source of truth for resolved env-var blockers. | Read-only. The skill never writes secrets to any file. |

**Path resolution.** The skill always operates at the workspace root (the directory that contains `blockers.md`). If `blockers.md` is missing, the skill prompts the user to copy `.claude/skills/blockers/template-blockers.md` to the workspace root and `.claude/skills/blockers/template-config.yaml` to `blockers.config.yaml`.

---

## Subcommands

### `/blockers` (no args)

Default action. Print the table view of every **unresolved** blocker. One row per blocker:

```
ID                              APP        TYPE                  WORKSTREAMS BLOCKED          STATUS
W2.2.4-stripe-keys              auth       env-var               W2.2.4, W3.3.4, W3.3.5...    unresolved
W1.2.4-truelayer                ledger     env-var               W1.2.4 (TrueLayer)            unresolved
...
```

After the table, print a one-line summary: `N unresolved · M resolved-detected (awaiting confirmation) · K resolved`. End with: `Run /blockers <id> to focus one, or /blockers resolved to see the resolved log.`

### `/blockers <id>`

Focus one blocker. Display the full card (see "Display format" below). Then **interactively resolve based on type**:

- **`env-var` type:** confirm the env vars listed are now in the named env file. Run `/blockers check` against this single id (grep the env file for each var name). If all present → mark `resolved-detected` + ask user to confirm. If any missing → tell the user exactly which file + which var name to add. **NEVER prompt the user to paste the secret value into the chat. NEVER write the secret to any file.**
- **`architecture-decision` / `scope-decision` type:** prompt the user inline for the decision. The answer IS the resolution and gets persisted to the registry.
- **`external-engagement` type:** record the engagement status (e.g. "engaged with KPMG UK 2026-04-30, expected memo 2026-06-15"). Resolution timeline lives in the notes, not in the status field — these blockers stay `unresolved` until the deliverable lands.
- **`provider-port` type:** record where the provider keys live (env var name + file path) + that the port itself is mechanical work the next session can pick up.

After any state change, append a one-line entry to the `## Resolution log` section at the bottom of `blockers.md` with timestamp + actor (`user`) + `id` + new status + brief reason.

### `/blockers resolved`

Show the resolved log — the bottom section of `blockers.md`. Read-only; no prompts. Useful for sanity-checking what was unblocked when.

### `/blockers add`

Interactive add-a-new-blocker flow. Prompt for each field in order:

1. `id` (required, slug — typically `W<workstream>-<short-name>` or `<topic>-<artifact>`)
2. `title` (required)
3. `app` (required — must match a key in `blockers.config.yaml`)
4. `type` (required — one of: `env-var`, `architecture-decision`, `scope-decision`, `external-engagement`, `provider-port`)
5. `workstreams` (comma-separated workstream IDs that this blocker gates)
6. For `env-var`: list of env var names (one per line, blank to finish)
7. For `architecture-decision` / `scope-decision`: the decision being asked for
8. For `external-engagement`: engagement type + counterparty (e.g. "CPA review, UK Big Four")
9. `needed` (free text — what the user has to do/find/decide)
10. `unblocks` (free text — what work proceeds once this resolves)
11. `notes` (optional)

After confirmation, append a new YAML block to `blockers.md` under the `## Blockers` section.

### `/blockers check`

Pure scan, no prompts. For every `env-var` blocker:
1. Read the named env file.
2. Check whether each listed env var is present and non-empty.
3. If all vars present → flip status to `resolved-detected` (or stay there).
4. If any vars missing → keep status as `unresolved`.

Print a delta report: `2 blockers transitioned to resolved-detected, 0 stayed unresolved, 1 blocker has missing env file (auth/.env not found)`.

**Never reports the values of env vars** — only their presence. The output goes to the chat; treat it as a one-off audit.

---

## Hard rules

1. **Never write secrets anywhere.** Not to `blockers.md`, not to a log file, not to the chat output. Refuse if the user pastes a secret. Specifically refuse strings matching:
   - `sk_test_*`, `sk_live_*`, `pk_test_*`, `pk_live_*` (Stripe)
   - `AKIA*`, `ASIA*` (AWS)
   - Strings >40 chars of mixed-case alphanumerics + base64 chars
   - Anything the user labels as "secret", "key", "token", "password" inline
   When refused, tell the user: "drop that into `<app>/<env-file>` directly, then run `/blockers check`."
2. **Auto-detected resolution is provisional.** `resolved-detected` is the auto state; only the user's explicit confirmation flips it to `resolved-confirmed`. A stray env var should never silently mark a blocker done.
3. **Never delete a blocker from `blockers.md`.** Resolution is a status flip + log append, not a deletion. The audit trail is load-bearing.
4. **Cross-app aware display.** Always show the `app` field in the table view AND the focused-card view. A blocker that affects multiple apps lists each one separated by ` + ` (e.g. `auth + admin`).
5. **Lifecycle integration:** when a blocker resolves to `resolved-confirmed`, scan `blockers.md` for any other blockers whose `dependsOn` field references the resolved id, and list them as "now potentially unblocked." Then offer to open the next round of work that the unblocked workstream(s) cover. Do NOT touch `wealth-migration.md` or any other plan file from this skill — surfacing the next step is enough; the user runs the actual work through normal session flow.

---

## Status values

- `unresolved` — initial state.
- `resolved-detected` — automated detection (env-var scan) flipped this. Awaiting user confirmation.
- `resolved-confirmed` — user confirmed the blocker is resolved. Logged in the resolution log.
- `superseded` — the requirement changed. Body of the entry should explain how.
- `wontfix` — the workstream this gates is being deprioritised or deprecated. Body should explain.

State transitions:
- `unresolved` → `resolved-detected` (auto, env-var only)
- `unresolved` → `resolved-confirmed` (user, any type)
- `resolved-detected` → `resolved-confirmed` (user)
- `resolved-detected` → `unresolved` (user, if the auto-detection was wrong)
- any → `superseded` or `wontfix` (user)

---

## Display format

### Table row (list view)

```
ID                              APP        TYPE                  WORKSTREAMS BLOCKED          STATUS
```

Fixed-width columns. Truncate workstreams if more than 3 fit (`W2.2.4, W3.3.4, W3.3.5 +1 more`).

### Focused card (single blocker)

```
[<id>] <title>
  App(s):              <app> (or app1 + app2)
  Type:                <type>
  Workstreams blocked: <comma-separated>
  Status:              <status>
  Source:              <plan or doc reference>

  Needed:
    <free text — what the user has to do>

  Resolution target:
    [env-var]  Drop these vars in <app>/<envFile>:
      - VAR_NAME_ONE
      - VAR_NAME_TWO
    [architecture-decision]  Answer the question inline.
    [external-engagement]  Track engagement status in notes.
    [provider-port]  Drop keys then a future session does the port work.

  Unblocks once resolved:
    <free text — what work proceeds>

  Notes:
    <optional free text>

  Resolution log:
    <if any history exists, last 3 entries>
```

---

## Registry file format (`blockers.md`)

Markdown with YAML blocks. The skill reads YAML between `---` fences and renders the surrounding markdown verbatim. Top of file holds the `## Configuration` section (a pointer to `blockers.config.yaml` for human reference); `## Blockers` holds one block per blocker; `## Resolution log` is append-only at the bottom.

A blocker entry:

````markdown
## [id] Title here

```yaml
id: W2.2.4-stripe-keys
title: Public invoice pay route + Stripe handoff
app: auth
type: env-var
status: unresolved
workstreams: [W2.2.4, W3.3.4, W3.3.5, W4.4.4]
envVars:
  - STRIPE_PUBLISHABLE_KEY
  - STRIPE_SECRET_KEY
  - STRIPE_WEBHOOK_SECRET
source: ledger/docs/plans/wealth-migration.md § W2.2.4
unblocks: |
  Public invoice pay route, Stripe Connect onboarding, marketplace payment+payout, advisor per-seat billing.
needed: |
  Sign up for a Stripe sandbox account at https://dashboard.stripe.com/test/apikeys, copy the publishable key, secret key, and webhook signing secret into auth/.env.
notes: |
  The same Stripe account covers all four workstreams; different products/price IDs within the account.
```
````

Body text below the YAML block is free-form notes editable by the user. The skill never overwrites it; only the YAML's `status` and `resolvedAt` fields.

---

## Workspace config file format (`blockers.config.yaml`)

```yaml
# Apps in this workspace. Each entry maps an app key to its repo path
# (relative to workspace root) and its env file (relative to workspace
# root). The skill uses these to:
#   - validate that a blocker's `app:` field is known
#   - locate the env file when running /blockers check on env-var blockers
#   - render the env-var resolution target in the focused card

apps:
  - key: ledger
    path: ./ledger
    envFile: ./ledger/.env
  - key: admin
    path: ./admin
    envFile: ./admin/.env.local
  - key: auth
    path: ./auth
    envFile: ./auth/.env
  # ... add one entry per app/repo in your workspace

# Optional: where the registry file lives. Defaults to ./blockers.md.
# Override only when you want the registry under e.g. ./docs/blockers.md.
registry: ./blockers.md
```

For single-repo projects, `apps` may have one entry with `key: app` and `path: .`; the skill works the same way.

---

## When to invoke this skill proactively

When the assistant hits a wall that the user could resolve but the assistant cannot — a missing API key, a deferred architecture decision flagged in a plan file, a "needs founder input" comment, an external regulatory dependency — offer:

> "This is parked on <X>. Want me to register it as a blocker so /blockers tracks it?"

Do NOT auto-register. The user opts in. Auto-registration would clutter the registry with speculative blockers.
