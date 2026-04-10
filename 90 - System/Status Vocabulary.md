---
type: reference
---

# Status Vocabulary

The **only** allowed values for the `status:` frontmatter field. Queries depend on these exact strings.

## Projects
- `todo` — committed to doing, haven't started yet
- `active` — currently working on it
- `paused` — intentionally on hold, will resume
- `stalled` — nothing happening, needs a decision
- `done` — goal reached, keep for reference
- `dropped` — abandoned, kept for lessons learned

## Ideas
- `raw` — just captured, not thought through
- `developing` — actively exploring, adding notes
- `mature` — well-formed, ready to become a project or be archived
- `parked` — interesting but not pursuing now
- `archived` — dead idea, kept for reference

## People
- `active` — currently in regular contact
- `dormant` — haven't talked in a while but relationship exists
- `archived` — no longer relevant

## Rules
1. **Lowercase, exact spelling.** Queries are case-sensitive.
2. **If you need a new status**, add it here first.
3. **`done`/`dropped` projects stay in `20 - Projects/`** until you archive them manually. Don't auto-move.
