# Claw — Executive Summary

> A native iOS app that replaces Telegram as the primary interface for interacting with AI agents built on Nanoclaw-style infrastructure.

## The Problem

Communicating with an AI agent over Telegram works, but the experience is fundamentally limited:

- **Opacity** — the human can't see what the agent is working on between messages
- **Fragmentation** — tasks (TickTick), memory (Obsidian), and chat (Telegram) are three separate surfaces with no unified view
- **No structure** — all input/output is freeform text; no rich prompts, approvals, or structured responses
- **No observability** — scheduled tasks, agent memory, and system state require SSH access to inspect

## The Solution

*Claw* is a purpose-built iOS app that serves as a rich, unified interface for AI agent interaction:

| Feature | Today (Telegram) | Claw |
|---|---|---|
| Chat | ✓ | ✓ Enhanced |
| See agent working in real-time | ✗ | ✓ Live activity stream |
| View scheduled tasks | ✗ | ✓ Built-in task dashboard |
| Browse agent memory/knowledge base | ✗ | ✓ Integrated knowledge view |
| Structured prompts & approvals | ✗ | ✓ Rich UI components |
| iOS Live Activities | ✗ | ✓ Lock screen status |
| Push notifications | Limited | ✓ Rich, actionable |

## MVP Scope

The MVP focuses on three core pillars:

1. **[Chat](./02-features.md#chat)** — IRC-style conversation with message history, streaming responses, and internal thought visibility
2. **[Task Dashboard](./02-features.md#task-dashboard)** — view, create, and manage scheduled tasks and TickTick todos
3. **[Knowledge Base](./02-features.md#knowledge-base)** — read-only view of the agent's Obsidian memory

Full feature breakdown: [02 - Features](./02-features.md)
Success criteria: [03 - Success Criteria](./03-success-criteria.md)
Technical approach: [04 - Technical Architecture](./04-technical-architecture.md)
Testing strategy: [05 - Testing Strategy](./05-testing-strategy.md)
Timeline: [06 - Timeline & Milestones](./06-timeline-and-milestones.md)

## Key Risks

- [Real-time sync](./07-risks-and-assumptions.md#real-time-sync) between app and Nanoclaw host is the core technical challenge
- Apple review may complicate approval for AI agent interfaces
- Real-time sync between app and Nanoclaw host is the core technical challenge (see risks doc)

## Recommendation

Build MVP in **native Swift (SwiftUI)**. Ship chat + task dashboard first; add knowledge base and Live Activities in v1.1.

---
*PRD authored by Seb, March 2026*
