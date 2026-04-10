# CLAUDE.md — Auto-loaded by Claude Code at session start

This is an **Obsidian vault** designed for AI agent collaboration. It serves as a persistent second brain — agents read from it, write to it, and search it semantically.

## First steps for every session

1. Read `AGENTS.md` — vault structure, folder map, templates, rules
2. Read `USER.md` — who the user is, their expertise, communication preferences, values
3. Read `90 - System/Workflow.md` — how sessions and the vault interact, start/end rituals
4. **Wait for the user's scope statement** before loading anything else

## Key resources (load on demand, not upfront)

- `90 - System/Status Vocabulary.md` — allowed `status:` values
- `90 - System/Tag Conventions.md` — canonical tags
- `90 - System/Dashboard.md` — home view with Dataview queries

## Semantic search is available

The **Smart Connections MCP server** is configured. Use it to search the vault semantically instead of relying only on keyword grep.

**Search protocol:**
- **Default: use semantic search (Smart Connections MCP) only.** Trust the embeddings. That's why they exist.
- **Do NOT run keyword grep alongside semantic search by default.** Running both every time defeats the purpose of having embeddings.
- **Fall back to keyword grep only when:** semantic results are insufficient (too few hits, low confidence scores, or the query needs an exact literal match — a specific name, a hash, an exact config key).

## Vault path

Update this to your actual vault path:
`<YOUR_VAULT_PATH>`
