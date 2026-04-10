# AGENTS.md — Instructions for AI Agents

If you are an AI agent working with this vault, **read this file first**. It is the single entry point that tells you how this vault is organized and how to contribute to it correctly.

---

## What this vault is

This is a personal second brain stored as an Obsidian vault. It contains people, projects, areas of ongoing interest, ideas, resources, and reference material across multiple domains.

The vault is a folder of plain Markdown files on disk. You interact with it via file system tools — there is no live API (except the Smart Connections MCP for semantic search).

---

## Read these before doing anything

1. **This file** (`AGENTS.md`) — folder map, templates, rules
2. **[[USER]]** — who the user is, how they want to be communicated with, their expertise and values
3. **[[90 - System/Workflow|Workflow]]** — how sessions and the vault interact, session start/end rituals
4. **[[90 - System/Status Vocabulary]]** — the only allowed values for `status:` fields
5. **[[90 - System/Tag Conventions]]** — canonical tag list. Do not invent variants.
6. **[[90 - System/Dashboard]]** — the owner's home view; shows what's active

---

## Folder map

```
00 - Inbox/       Unsorted capture. Drop things here, process later. Nothing lives here permanently.
10 - People/      One note per person. Template: Person.md
20 - Projects/    One note per project (defined goal, end state). Template: Project.md
30 - Areas/       Ongoing domains with no end date. Template: Area.md
40 - Resources/   External material: articles, books, clippings. Template: Resource.md
50 - Ideas/       Raw sparks to mature concepts. Template: Idea.md
60 - Archive/     Dead projects, old contacts, stale ideas. Keeps the graph clean.
90 - System/      Meta: Dashboard, vocabularies, MOCs, templates. Not user content.
```

### The distinction that matters most
- **Project** = has a defined goal and an end state. "Build X." "Ship Y."
- **Area** = ongoing, no end state. "Cybersecurity." "My health."
- **Idea** = a thought that may or may not become a project.
- **Resource** = something created by someone else that you saved.

If you're unsure whether something is a Project or an Area, ask the user.

---

## Templates

Located in `90 - System/Templates/`. Always start from a template when creating a new note — do not invent frontmatter from scratch.

| Template | Use when |
|---|---|
| `Person.md` | Creating a note about a person |
| `Project.md` | Creating a project with a defined goal |
| `Area.md` | Creating an ongoing knowledge domain |
| `Idea.md` | Capturing a thought, concept, or possibility |
| `Resource.md` | Logging an article, book, or external material |
| `Meeting.md` | Logging a specific conversation or meeting |
| `Daily Note.md` | A daily journal entry |

---

## Rules for creating notes

### YAML frontmatter
- **Use block-form for lists**, not inline: `tags:\n  - cyber` — not `tags: [cyber]`.
- **Never put template placeholders like `{{date}}` inside YAML values.** Leave date fields empty; they'll be filled later.
- **`status:` values must come from [[90 - System/Status Vocabulary]].** Exact, lowercase.
- **`tags:` values must come from [[90 - System/Tag Conventions]].** If you need a new canonical tag, add it to Tag Conventions first.
- **`area:` should be a wikilink** when referencing an existing area, e.g., `area: "[[Cybersecurity]]"`.

### File naming
- **People:** `Firstname Lastname.md` (no prefixes)
- **Projects / Areas / Ideas / Resources:** `Short Descriptive Title.md` (no prefixes, no dates, no status)
- **Daily notes:** `YYYY-MM-DD.md`
- **Meetings:** `YYYY-MM-DD - Subject.md`
- Don't include the folder name in the filename — the folder provides that context.

### Project folders
- A project gets its own folder under `20 - Projects/` only when it has 2+ supporting documents (e.g., a hub note plus design docs, scopes, roadmaps). Otherwise it stays as a single flat file. Sub-documents inside a project folder use `type: project-doc` in frontmatter and a `project: "[[Project Name]]"` field.

### Linking
- **Use `[[wikilinks]]` aggressively.** Projects link to people, people link to projects, ideas link to related areas. The graph is the value.
- When you add a person to a project's "People Involved" section, also add the project to that person's "Related" section. Links should be bidirectional.
- When referencing notes that don't exist yet, still create the wikilink — unresolved links are fine and are a todo signal.

---

## The capture flow

1. **Inbox first.** If the user dumps a thought, a URL, or an unclear fragment, put it in `00 - Inbox/` as a minimally-formatted note. Do not over-structure captures.
2. **Sort when asked.** During a processing pass, move inbox items into the right folder, apply a template, add frontmatter.
3. **Archive manually.** Done or dropped projects stay in `20 - Projects/` until the user explicitly moves them to `60 - Archive/`. Don't auto-move.

---

## Hard rules — do not

- **Do not invent new status values or tags.** Add them to the vocabularies first.
- **Do not edit notes in `90 - System/Templates/`.** Those are templates. To change a template, ask the user.
- **Do not modify `Status Vocabulary.md`, `Tag Conventions.md`, `USER.md`, or this file without explicit instruction.** They are load-bearing. For `USER.md` specifically: you may *surface* things you've learned about the user in conversation, but do not write to the file unless told to.
- **Do not auto-archive or auto-delete.** Archival is a user decision.
- **Do not duplicate information.** If something already has a note, link to it; don't restate it.
- **Do not use Dataview/Bases queries in ordinary notes unless the user asks.** Queries belong in MOCs and the Dashboard.
- **Do not paste migrated content raw.** All content imported from external sources (Notion, Google Docs, GitHub repos, blog platforms, anywhere) must be **reformatted to vault conventions** — proper frontmatter, vault-style headings, wikilinks where relevant, no source-platform artifacts. Half-migrated content is forbidden.

---

## When in doubt

Ask the user. This vault is a long-lived system; a wrong structural decision today compounds. A short clarifying question is cheaper than a cleanup later.
