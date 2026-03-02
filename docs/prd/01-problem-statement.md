# Problem Statement

## Current State

Chris interacts with Seb (AI agent) primarily via **Telegram**. Supporting tools include TickTick (task delegation) and Obsidian (shared knowledge base). These tools work but are disconnected and designed for human-to-human use, not human-to-agent collaboration.

## Pain Points

### 1. Opacity — No Window into Agent Activity

When a task is delegated, Chris sends a message and waits. There is no visibility into:
- What the agent is currently doing
- Whether progress is being made
- How long it will take
- What tools are being called

The agent occasionally sends `send_message` updates, but this is manual and inconsistent.

**Impact:** Uncertainty leads to duplicate messages, re-asking, and reduced trust.

---

### 2. Fragmentation — Three Surfaces, No Unity

| Surface | Purpose | Problem |
|---|---|---|
| Telegram | Conversation | No context on tasks/memory |
| TickTick | Task delegation | No connection to chat or memory |
| Obsidian | Shared knowledge base | Read-only for Chris without opening the app |

There's no single place to see "everything Seb is doing and knows."

**Impact:** Context-switching overhead; easy to lose track of delegated work.

---

### 3. Unstructured I/O — Everything is Plain Text

Telegram only supports text (+ media). This limits:
- **Approvals** — agent can't present a structured "approve/reject" prompt; Chris must parse text
- **Multi-choice input** — no buttons or forms; everything is text commands
- **Structured output** — tables, code, rich data are rendered poorly in Telegram

**Impact:** Awkward UX for anything more complex than "send me a summary."

---

### 4. No Observability Without SSH

To inspect the system state, Chris currently must:
- SSH into the host to see scheduled tasks
- Open Obsidian separately to browse agent memory
- Look at TickTick to see delegated work

There's no "admin panel" for the agent.

**Impact:** High friction for power users; non-technical users couldn't use this system at all.

---

## Who Is This For?

**Primary:** Chris — technically sophisticated, wants deep integration and control.
**Secondary:** Anyone using Nanoclaw-style AI agents who wants a better interface than a chat app.

This is both a personal productivity tool and a potential product for the Claw / indie AI agent ecosystem.

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [02 - Features](./02-features.md)
