# Blockers

External blockers that need information or action from outside the assistant. Hand-curated. Read by the `/blockers` skill.

See `blockers.config.yaml` for the apps/env-files/prefixes this registry references.

---

## Blockers

<!-- Add one block per blocker. Format:

## [PREFIX-NNNN] your-blocker-name — Short title

```yaml
id: PREFIX-NNNN          # auto-allocated by /blockers add
name: your-blocker-name  # human-readable slug
title: Short title
app: <app-key from config>
type: env-var | architecture-decision | scope-decision | external-engagement | provider-port
urgency: P0 | P1 | P2 | P3
status: unresolved
date: YYYY-MM-DD         # date the blocker was identified
workstreams: [W2.2.4, W3.3.4]
envVars:                 # only for type: env-var
  - SOME_API_KEY
  - SOME_WEBHOOK_SECRET
source: docs/plans/x.md § Y
unblocks: |
  Free text describing what work proceeds once this resolves.
needed: |
  Free text describing what the user has to do, find, or decide.
notes: |
  Optional free text.
dependsOn: []            # optional list of blocker NAMES (not ids) this depends on
```

Free-text body below the YAML block — editable by the user, never overwritten by the skill.
-->

---

## Resolution log

<!-- Append-only log. The skill writes one line per state change.
Format: `YYYY-MM-DD HH:MM <tz> | <id> | <name> | <old-status> → <new-status> | <actor> | <reason>`
-->
