# Features

## MVP Feature Set (v1.0)

> Scope: Chat, Task Dashboard, Knowledge Base (read-only), Push Notifications

---

## Chat

IRC-style conversation interface with the agent.

### Requirements

| ID | Feature | Priority | Notes |
|---|---|---|---|
| C1 | Send and receive text messages | P0 | Core functionality |
| C2 | Streaming responses (token-by-token) | P0 | Key UX differentiator from Telegram |
| C3 | Persistent message history | P0 | Survive app restarts |
| C4 | "Agent is thinking" indicator | P0 | Show when agent is active |
| C5 | Tool call activity feed | P1 | Collapsible panel showing what tools are being called in real-time |
| C6 | Internal thought visibility (toggle) | P1 | Show/hide `<internal>` tagged content |
| C7 | Message threading / topics | P1 | Mirror Telegram topic structure |
| C8 | Media send (images, files) | P2 | Future |
| C9 | Message search | P2 | Future |

### Definition of Done

- [ ] User can send a message and receive a streaming response
- [ ] Tool activity feed shows in real-time while agent is working
- [ ] Message history loads on app open
- [ ] Agent "working" state is clearly indicated

---

## Task Dashboard

Unified view of all agent tasks — scheduled tasks and TickTick todos.

### Requirements

| ID | Feature | Priority | Notes |
|---|---|---|---|
| T1 | List all scheduled tasks (cron/interval/once) | P0 | Read from Nanoclaw API |
| T2 | Create new scheduled task | P1 | |
| T3 | Pause / resume / delete scheduled task | P1 | |
| T4 | View TickTick "Seb" project tasks | P0 | |
| T5 | Create TickTick task | P1 | |
| T6 | Mark TickTick task complete | P1 | |
| T7 | Task run history / last execution log | P2 | |
| T8 | Next scheduled run countdown | P1 | |

### Definition of Done

- [ ] All active scheduled tasks visible in dashboard
- [ ] TickTick Seb project tasks listed alongside scheduled tasks
- [ ] Can create a new task from the app and see it fire
- [ ] Can delete/pause a scheduled task

---

## Knowledge Base

Read-only view of the agent's Obsidian vault (the `seb/` folder).

### Requirements

| ID | Feature | Priority | Notes |
|---|---|---|---|
| K1 | Browse folder structure | P0 | |
| K2 | Read markdown notes with rendering | P0 | |
| K3 | Follow `wikilinks` between notes | P1 | |
| K4 | Search notes by keyword | P1 | |
| K5 | Edit notes | P2 | Future — read-only in MVP |

### Definition of Done

- [ ] Can browse seb/ folder and open any note
- [ ] Markdown renders properly (headers, tables, code blocks)
- [ ] Wikilinks are tappable and navigate to linked note

---

## Push Notifications

### Requirements

| ID | Feature | Priority | Notes |
|---|---|---|---|
| N1 | Notification when agent sends a message | P0 | |
| N2 | Notification when delegated task completes | P1 | |
| N3 | Actionable notifications (reply inline) | P1 | |
| N4 | Notification grouping by topic/thread | P2 | |

---

## Structured Prompts (v1.1)

> Out of MVP scope, but critical for v1.1

The agent can push structured UI components to the app:

- **Multiple choice** — "Which of these approaches should I take? [A] [B] [C]"
- **Approval flow** — "I'm about to do X. Approve / Reject"
- **Form input** — agent requests structured data (e.g., date picker, text field)
- **Progress indicator** — long-running tasks show a progress bar

---

## Live Activities (v1.1)

Display agent status on the iOS lock screen / Dynamic Island:
- Current task name
- Progress indicator
- Elapsed time
- Quick action: "Cancel"

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [03 - Success Criteria](./03-success-criteria.md)
- [04 - Technical Architecture](./04-technical-architecture.md)
