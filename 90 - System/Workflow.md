---
type: reference
---

# Workflow — How sessions and the vault interact

> Operational guidance for both the user and any agent working with this vault. Read this in addition to `AGENTS.md` (which covers *what's in* the vault) and `USER.md` (which covers *who the user is*). This file covers *how to actually work*.

---

## Mental model

> **The vault is persistent state. Sessions are ephemeral workspaces. Agents are stateless workers.**

This is the same architecture that powers most reliable software: a database + workers that read/write from it. The vault holds the long-term truth. Each session loads what it needs, does its focused work, writes the important stuff back, and ends. The next session starts fresh and pulls fresh context from the vault.

Internalize this and the operational rules below all follow naturally:
- *"Should I keep the same conversation going across topics?"* → No. The vault carries state for you.
- *"Won't a new session lose context?"* → No. `AGENTS.md` + `USER.md` + the relevant area note give it everything it needs in seconds.
- *"Should I have a different agent per topic?"* → No. You need a different *session* per topic. Same agent, different scope.

---

## Six operational rules

### 1. One session per focused work block. Topic switches = session boundaries.
When work shifts from one domain to another (blog → finance, real estate → game dev, etc.), **start a new session**. The cost of starting fresh is tiny — agents auto-load `AGENTS.md` and read `USER.md` in seconds. The cost of mixing contexts is **degraded output quality** — agents start blending considerations that shouldn't blend, and reasoning in one domain ends up tinged with priorities from another.

### 2. Begin every session with a one-line scope statement.
The first user message in a new session should specify the topic. Not "hi" or "let's talk." Specifically: *"Today we're working on the blog — finishing the OpenClaw publication"* or *"Today we're working on the Germany property exit."* That single sentence tells the agent which area note to load, which project notes to read, and what to ignore. **Don't make the agent guess from the second message.**

### 3. End every meaningful session by writing back to the vault.
Before closing a session, ask: *"Is there anything I learned, decided, or surfaced in this session that should live in the vault?"* If yes, write it before ending. If no, close cleanly. **The session's job is to leave the vault smarter than it found it.** Skip this step and the second brain stops growing.

### 4. For parallel work on different domains, run parallel sessions in different terminals.
Need to make blog progress *and* think through a finance decision today? Open two Claude Code terminals. One in "blog mode," one in "finance mode." They share the vault but not the conversation. This gives you true parallelism without context pollution. **This is the closest thing to "specialized agents" you actually need.**

### 5. Don't create custom subagent definitions until the simple pattern fails.
Claude Code lets you define specialized subagents (`security-reviewer`, `blog-editor`, etc.). It's tempting. **Don't do it preemptively.** The complexity isn't worth it until vanilla session-per-topic has failed in identifiable, repeatable ways. The vault + `AGENTS.md` + `USER.md` already specializes any session to you. Add agent-definition complexity only when the simple pattern provably falls short.

### 6. Use `/clear` mid-session to switch topics without restarting the terminal.
If a session is already running and the topic needs to change without closing the terminal, type `/clear`. It resets the conversation context (so no bleed between topics) while keeping the working directory and tools loaded. Functionally equivalent to starting a new session, just faster.

---

## Working memory vs long-term memory

A useful way to think about the split:

| | Working memory | Long-term memory |
|---|---|---|
| **Where it lives** | The current session's context window | The vault on disk |
| **What it holds** | The active task, what was just said, in-flight reasoning | Identity, history, decisions, lessons, references |
| **Limits** | Finite — quality drops when overloaded | Effectively unbounded |
| **Lifespan** | Until session ends | Permanent until deliberately removed |
| **How to load** | Build through conversation | `AGENTS.md` + `USER.md` + relevant area/project notes |

Use sessions the way humans use focus blocks: one topic at a time, switch deliberately, transition cleanly.

---

## Session-start checklist (for any new agent)

When starting a session in this vault, in order:

1. **Read `AGENTS.md`** — the operational rules and folder map
2. **Read `USER.md`** — who the user is and how he wants to be communicated with
3. **Read `90 - System/Status Vocabulary.md` and `90 - System/Tag Conventions.md`** — for any work that touches frontmatter
4. **Read this file (`Workflow.md`)** if you haven't already
5. **Wait for the user's scope statement** in his first message
6. **Read the relevant area note** for the stated scope (e.g., `30 - Areas/likelymalware.md` for blog work)
7. **Read any directly-named project or person notes** that come up
8. **Begin work**

Do not pre-load everything. Load on demand based on the scope statement.

---

## Session-end checklist

Before ending a meaningful session:

1. **Surface anything new learned about the user** that should go into `USER.md` (per the user-only-update policy in `USER.md`)
2. **Write any new lessons, decisions, or facts** into the relevant project/area notes
3. **Update `last-contact` dates** on people notes if there were real interactions
4. **Update next actions** on active project notes to reflect the new state
5. **Flag anything ambiguous** that wasn't resolved, so the next session has a clean handoff
