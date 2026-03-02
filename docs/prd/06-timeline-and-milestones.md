# Timeline & Milestones

> Assumes: Chris + Seb collaborating. Chris handles Xcode/native setup and final TestFlight deployment; Seb writes code, tests, and manages the repo.

## Milestone Overview

| Milestone | Target | Description |
|---|---|---|
| M0 — Foundation | Week 1 | Repo setup, Nanoclaw API layer, auth |
| M1 — Chat MVP | Week 2-3 | Working chat with streaming |
| M2 — Task Dashboard | Week 4 | Scheduled tasks + TickTick view |
| M3 — Knowledge Base | Week 5 | Obsidian vault browser |
| M4 — Polish & Testing | Week 6 | QA, performance, accessibility |
| M5 — TestFlight | Week 7 | Internal distribution, dogfood |

Total estimated: **7 weeks** to TestFlight

---

## Detailed Breakdown

### M0 — Foundation (Week 1)

- [ ] Create GitHub repo (`seb-writes-code/claw-ios`)
- [ ] Xcode project scaffold (SwiftUI, Swift Concurrency)
- [ ] Nanoclaw: add REST API server (Express or Hono) with auth middleware
- [ ] Nanoclaw: implement `/api/messages` GET + POST endpoints
- [ ] Nanoclaw: implement WebSocket server for streaming
- [ ] App: API client with JWT auth, stored in Keychain
- [ ] App: basic navigation shell (Chat / Tasks / Knowledge tabs)
- [ ] CI: GitHub Actions for unit tests

**Definition of Done:** App connects to Nanoclaw API and can send/receive a basic message

---

### M1 — Chat MVP (Week 2–3)

- [ ] Chat screen with message list
- [ ] Streaming token rendering (progressive display)
- [ ] WebSocket connection management (connect/disconnect/reconnect)
- [ ] Tool activity feed (collapsible panel)
- [ ] "Agent thinking" indicator
- [ ] Message persistence (MMKV local cache)
- [ ] Push notifications: APNs setup, Nanoclaw sends on message
- [ ] Notification tap → deep link to chat

**Definition of Done:** Can have a full conversation with streaming visible; notifications work on device

---

### M2 — Task Dashboard (Week 4)

- [ ] Nanoclaw: `/api/tasks/scheduled` CRUD endpoints
- [ ] Nanoclaw: `/api/tasks/ticktick` proxy endpoints
- [ ] Task Dashboard screen: scheduled tasks list
- [ ] Human-readable cron formatting ("Daily at 9am")
- [ ] Create/pause/delete scheduled task UI
- [ ] TickTick Seb project tasks section
- [ ] Mark task complete from app

**Definition of Done:** Full task management from app, no Telegram needed for task operations

---

### M3 — Knowledge Base (Week 5)

- [ ] Nanoclaw: `/api/knowledge` file listing + content endpoints
- [ ] Knowledge Base screen: folder tree
- [ ] Markdown rendering (AttributedString or swift-markdown-ui)
- [ ] Wikilink parsing and navigation
- [ ] Search (client-side, keyword match)

**Definition of Done:** Can browse and read all Obsidian notes from the app

---

### M4 — Polish & Testing (Week 6)

- [ ] All [unit tests](./05-testing-strategy.md#unit-tests) written and passing
- [ ] All [integration tests](./05-testing-strategy.md#integration-tests) passing
- [ ] [E2E journeys](./05-testing-strategy.md#end-to-end-tests) 1–5 passing in Simulator
- [ ] Performance benchmarks met (see [success criteria](./03-success-criteria.md#performance))
- [ ] VoiceOver accessibility pass
- [ ] Dark mode review
- [ ] Physical device testing (push notifications)

---

### M5 — TestFlight (Week 7)

- [ ] App Store Connect setup
- [ ] Bundle ID, certificates, provisioning profiles
- [ ] TestFlight internal build
- [ ] 7-day dogfooding by Chris
- [ ] Bug fixes from dogfood
- [ ] v1.0 tag

---

## v1.1 Backlog (Post-MVP)

- Structured prompts (approval flows, multi-choice)
- Live Activities / Dynamic Island
- Edit Obsidian notes from app
- Multi-group inbox
- Siri Shortcuts integration
- Android (separate project if needed)

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [02 - Features](./02-features.md)
- [03 - Success Criteria](./03-success-criteria.md)
