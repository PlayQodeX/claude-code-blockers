# Blockers

External blockers that need information or action from outside the assistant. Hand-curated. Read by the `/blockers` skill.

See `blockers.config.yaml` for the apps/env-files this registry references.

---

## Blockers

<!-- Add one block per blocker. Format:

## [your-blocker-id] Short title

```yaml
id: your-blocker-id
title: Short title
app: <app-key from config>
type: env-var | architecture-decision | scope-decision | external-engagement | provider-port
status: unresolved
workstreams: [W2.2.4, W3.3.4]
envVars:                      # only for type: env-var
  - SOME_API_KEY
  - SOME_WEBHOOK_SECRET
source: docs/plans/x.md § Y
unblocks: |
  Free text describing what work proceeds once this resolves.
needed: |
  Free text describing what the user has to do, find, or decide.
notes: |
  Optional free text.
dependsOn: []                 # optional list of blocker ids this depends on
```

Free-text body below the YAML block — editable by the user, never overwritten by the skill.
-->

---

## Resolution log

<!-- Append-only log. The skill writes one line per state change.
Format: `YYYY-MM-DD HH:MM <tz> | <id> | <old-status> → <new-status> | <actor> | <reason>`
-->
