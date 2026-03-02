# Success Criteria

## North Star

> Chris can delegate a task to Seb, watch it being worked on in real-time, and receive the result — all without opening Telegram.

---

## MVP Launch Criteria

The MVP is **done** when all of the following are true:

### Functional
- [ ] **F1** — Can send a message to the agent and receive a streaming response in the app
- [ ] **F2** — Tool activity feed shows in real-time while agent is processing (at least bash, file read/write, web search)
- [ ] **F3** — Full message history loads on app open, scrollable
- [ ] **F4** — All active scheduled tasks are visible in the Task Dashboard
- [ ] **F5** — Can create, pause, and delete a scheduled task from the app
- [ ] **F6** — TickTick "Seb" project tasks are visible and actionable
- [ ] **F7** — Can browse and read notes from the `seb/` Obsidian folder, with wikilinks working
- [ ] **F8** — Push notification delivered within 5 seconds of agent sending a message

### Performance
- [ ] **P1** — App cold launch to chat screen in < 2 seconds
- [ ] **P2** — First streamed token appears within 1 second of message send
- [ ] **P3** — Task dashboard loads in < 1 second
- [ ] **P4** — Knowledge base folder browse loads in < 500ms

### Reliability
- [ ] **R1** — App handles agent offline gracefully (clear error state, retry)
- [ ] **R2** — No data loss if app is backgrounded mid-stream
- [ ] **R3** — Push notifications delivered with > 99% reliability in testing

### Quality
- [ ] **Q1** — Zero P0 crashes in 7-day dogfooding period
- [ ] **Q2** — All [unit tests](./05-testing-strategy.md#unit-tests) passing
- [ ] **Q3** — All [integration tests](./05-testing-strategy.md#integration-tests) passing
- [ ] **Q4** — Accessibility: VoiceOver works on all core screens

---

## Key Metrics (Post-Launch)

| Metric | Target | Measurement |
|---|---|---|
| Daily active use | Chris uses Claw instead of Telegram | Subjective — did Telegram usage drop? |
| Task delegation via app | > 50% of TickTick tasks created in Claw | TickTick task source tag |
| Notification open rate | > 70% | APNs delivery + open tracking |
| Stream latency (p95) | < 2s to first token | Client-side timing log |
| Crash-free sessions | > 99% | Crashlytics |

---

## Out of Scope for MVP

These are explicitly **not** success criteria for v1.0:
- Multi-agent / team support
- Editing Obsidian notes from the app
- Structured prompt components (approvals, multi-choice)
- Live Activities / Dynamic Island
- Android support
- Any monetization

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [02 - Features](./02-features.md)
- [05 - Testing Strategy](./05-testing-strategy.md)
