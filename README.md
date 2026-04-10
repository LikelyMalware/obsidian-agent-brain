# Obsidian Agent Brain

**A ready-to-use Obsidian vault template that gives AI agents persistent memory, semantic search, and self-onboarding.**

Your AI agents have amnesia. Every time you start a new session, the agent knows nothing about you — your projects, your expertise, your preferences, your past decisions. You repeat yourself endlessly. Context is lost between sessions. The agent is powerful but forgetful.

This template fixes that.

## The Idea: Onboarding-as-Code

Instead of briefing your agent every session, you maintain a set of **persistent files** that agents auto-read at startup:

| File | What it does |
|------|-------------|
| `CLAUDE.md` | Auto-loaded by Claude Code at session start. Points the agent to everything else. |
| `AGENTS.md` | The vault's operating manual — folder structure, rules, templates, naming conventions. Any agent reads this and knows how the vault works. |
| `USER.md` | Your persistent identity — expertise, communication preferences, values, aesthetic. Agents adapt to *you* without being told each time. |
| `Workflow.md` | Session protocol — how to start, how to end, when to switch topics, how the vault and sessions interact. |

Combined with **semantic search** (via Smart Connections + MCP), agents can search your entire knowledge base by *meaning*, not just keywords.

The result: an agent that cold-starts into your full context in ~10 seconds. No briefing. No repeating yourself. Just a scope statement ("today we're working on X") and you're productive.

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  Your Obsidian Vault                 │
│                                                     │
│  CLAUDE.md ──→ auto-loaded at session start          │
│       │                                             │
│       ├──→ AGENTS.md   (vault structure + rules)    │
│       ├──→ USER.md     (who you are)                │
│       └──→ Workflow.md (session protocol)           │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │            Vault Content (PARA)              │    │
│  │                                             │    │
│  │  00-Inbox / 10-People / 20-Projects         │    │
│  │  30-Areas / 40-Resources / 50-Ideas         │    │
│  │  60-Archive / 90-System                     │    │
│  └─────────────────────────────────────────────┘    │
│                       │                             │
│              Smart Connections                       │
│              (embeddings index)                      │
│                       │                             │
└───────────────────────┼─────────────────────────────┘
                        │
                   MCP Server
                        │
                ┌───────┴────────┐
                │  Claude Code   │
                │  (or any agent)│
                └────────────────┘
```

## Quick Start

### 1. Clone this repo

```bash
git clone https://github.com/LikelyMalware/obsidian-agent-brain.git my-brain
cd my-brain
```

### 2. Open in Obsidian

If you don't have Obsidian yet, download it for free at [obsidian.md](https://obsidian.md).

Open Obsidian → "Open folder as vault" → select the cloned `my-brain` folder.

### 3. Install community plugins

In Obsidian:
1. Go to **Settings** (gear icon, bottom-left)
2. Go to **Community plugins**
3. Click **Turn on community plugins** if prompted
4. Click **Browse**
5. Search for and install each of these:

| Plugin | What it does | Required? |
|--------|-------------|-----------|
| **Smart Connections** | Creates semantic embeddings of your notes so agents can search by meaning | Yes |
| **Dataview** | Powers the Dashboard queries that give you overview tables of your vault | Yes |
| **Obsidian Git** | Auto-commits and pushes your vault to GitHub for backup | Recommended |

6. **Enable** each plugin after installing (toggle the switch)
7. Close settings. Smart Connections will start indexing your vault — you'll see a notice. Wait for it to finish.

### 4. Install the Smart Connections MCP server

This lets AI agents (like Claude Code) search your vault semantically from outside Obsidian.

In your terminal:

```bash
npm install -g @gogogadgetbytes/smart-connections-mcp
```

> **Prerequisite:** You need [Node.js](https://nodejs.org/) 18+ installed. If `npm` isn't recognized, install Node.js first.

### 5. Configure Claude Code

Tell Claude Code where your vault is and how to reach the MCP server:

```bash
claude mcp add smart-connections \
  -s user \
  -e VAULT_PATH="/full/path/to/my-brain" \
  -- smart-connections-mcp
```

Replace `/full/path/to/my-brain` with the actual path to your vault folder.

> **How to find your vault path:** In your terminal, `cd` into the vault folder and run `pwd`. Copy that output.

### 6. Start using it

```bash
cd /path/to/my-brain
claude
```

Claude Code auto-reads `CLAUDE.md`, which tells it to load `AGENTS.md`, `USER.md`, and `Workflow.md`. Your agent now knows:
- How the vault is structured
- What conventions to follow
- How to search your notes semantically

**First thing to do:** Fill in `USER.md` with your own information. The template has section headers with instructions — just follow them. This is how the agent learns who *you* are.

### 7. (Optional) Set up GitHub backup

If you installed Obsidian Git:
1. Create a **private** GitHub repo for your vault
2. In your vault folder: `git init && git remote add origin <your-repo-url>`
3. In Obsidian, go to **Settings → Obsidian Git** and configure:
   - **Vault backup interval:** `10` (minutes)
   - **Auto push after backup:** `ON`
   - **Pull updates on startup:** `ON`

Now every change auto-syncs to GitHub.

---

## What's in the vault

### Onboarding files (the core of the system)

| File | Purpose |
|------|---------|
| `CLAUDE.md` | The bootstrap. Auto-loaded by Claude Code. Points to everything else. Edit the vault path, then leave it alone. |
| `AGENTS.md` | The vault's operating manual for agents. Folder map, rules, templates, naming conventions. Edit this as your vault evolves. |
| `USER.md` | **Your identity file.** Fill this in first. Expertise, domains, communication preferences, values. Agents read this to adapt to you. |
| `90 - System/Workflow.md` | Session protocol. How to start/end sessions, when to switch topics, the "vault is state, sessions are workspaces" mental model. |

### Folder structure (PARA-based)

| Folder | What goes in it |
|--------|----------------|
| `00 - Inbox/` | Unsorted captures. Process regularly — nothing lives here permanently. |
| `10 - People/` | One note per person. Use the Person template. |
| `20 - Projects/` | Active work with defined goals. Use the Project template. Gets its own subfolder when it has 2+ supporting docs. |
| `30 - Areas/` | Ongoing domains with no end date (e.g., "Cybersecurity," "Finance"). Use the Area template. |
| `40 - Resources/` | External reference material — articles, books, clippings. Use the Resource template. |
| `50 - Ideas/` | Raw sparks to mature concepts. Subdirectories for: projects, content, investments, learning, general. |
| `60 - Archive/` | Dead projects, old contacts, stale ideas. Keeps the graph clean. |
| `90 - System/` | Meta: Dashboard, vocabularies, templates, workflow docs. Not user content. |

### Templates (in `90 - System/Templates/`)

Seven starter templates: Person, Project, Idea, Area, Resource, Meeting, Daily Note. Each has frontmatter headers and section scaffolding ready to fill in.

### Conventions

- `Status Vocabulary.md` — allowed values for the `status:` frontmatter field
- `Tag Conventions.md` — canonical tags. Customize these for your own domains.
- `Dashboard.md` — Dataview queries that give you overview tables (active projects, recent people, inbox count, etc.)

---

## How sessions work

The key mental model:

> **The vault is persistent state. Sessions are ephemeral workspaces. Agents are stateless workers.**

- **One session per focused work block.** When you switch topics, start a new session or use `/clear`.
- **Begin every session with a scope statement:** *"Today we're working on [topic]."* This tells the agent what to load.
- **End sessions by writing back:** Before closing, anything learned or decided goes into the vault. The session's job is to leave the vault smarter than it found it.
- **Parallel sessions for parallel work.** Two terminals, two topics, no context bleed.

Full details in `90 - System/Workflow.md`.

---

## Customization

This template is a starting point. Adapt it:

- **`USER.md`** — fill in your identity, domains, expertise, preferences
- **`Tag Conventions.md`** — replace the example domain tags with your actual domains
- **`AGENTS.md`** — update if you add new folders, conventions, or structural rules
- **Add new templates** in `90 - System/Templates/` for note types specific to your work
- **Add areas and projects** as your vault grows — the structure scales naturally

---

## What you'll need

| Tool | Cost | Required? |
|------|------|-----------|
| [Obsidian](https://obsidian.md) | Free | Yes |
| [Claude Code](https://claude.ai/code) | Requires Anthropic subscription | Yes (or adapt for other agents) |
| [Node.js](https://nodejs.org/) 18+ | Free | Yes (for the MCP server) |
| [Git](https://git-scm.com/) | Free | Recommended (for backup) |

---

## Credits

Built by [LikelyMalware](https://likelymalware.com). Architecture developed through real daily use as a personal second brain for threat intelligence, real estate, game development, and brand management.

Read the full story: [Your AI Agents Have Amnesia. Here's How I Fixed That.](https://likelymalware.com/blog/agent-brain-obsidian)

---

## License

MIT — use it however you want.
