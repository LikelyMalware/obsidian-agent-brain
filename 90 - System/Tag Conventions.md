---
type: reference
---

# Tag Conventions

Canonical tags. **Use these exact spellings** — don't invent variants.

## Type tags (one per note)
- `#person`
- `#project`
- `#idea`
- `#area`
- `#resource`
- `#meeting`
- `#daily`

## Domain tags (cross-cutting — add as many as apply)

<!-- Replace these examples with your own domains. The examples below are just starters. -->

- `#domain1` — Replace with your first domain (e.g., `#cyber`, `#finance`, `#health`)
- `#domain2` — Replace with your second domain
- `#domain3` — Replace with your third domain
- `#tech` — general software, hardware, engineering
- `#personal` — personal life, relationships, health
- `#hobbies` — gaming, leisure, fun pursuits

**Combining tags is encouraged.** A note that spans multiple domains should carry all relevant tags.

## Status tags (optional — usually use the `status:` property instead)
- `#wip` — actively working on
- `#wait` — waiting on someone else
- `#someday` — no current commitment

## Rules
1. **Lowercase only.** Never `#Cyber`.
2. **No synonyms.** Pick one canonical tag per concept and stick with it.
3. **Add new canonical tags here first**, then use them.
4. **Frontmatter `tags:` is the source of truth.** Inline `#tags` in body are fine but should match.
