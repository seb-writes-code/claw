# Testing Strategy

## Philosophy

Test at the right level. Don't unit test everything — focus unit tests on logic, integration tests on contracts, and E2E tests on user journeys. Automate what's stable, use manual testing for exploratory and UX work.

---

## Unit Tests

**Tool:** Jest + React Native Testing Library

**Scope:** Pure logic, components in isolation, utility functions

### Test Cases

| Area | Test | Expected |
|---|---|---|
| Message rendering | Renders markdown correctly | Headers, bold, code blocks display |
| Message rendering | Renders `<internal>` tags hidden by default | Hidden when toggle off |
| Message rendering | Shows tool call activity collapsed | Expandable on tap |
| Stream parser | Parses streamed tokens into message | Assembles tokens in order |
| Stream parser | Handles out-of-order packets | Correct final output |
| Task dashboard | Formats cron expression as human-readable | `0 17 * * *` → "Daily at 9am PT" |
| Task dashboard | Sorts tasks by next run time | Soonest first |
| Knowledge base | Parses wikilinks from markdown | `note` → tappable link |
| Auth | API key stored in Keychain, not UserDefaults | Keychain read/write works |
| Notifications | Notification tap routes to correct screen | Deep link resolves |

**Coverage target:** > 80% on business logic; not enforced on UI components

---

## Integration Tests

**Tool:** Jest + MSW (Mock Service Worker) for API mocking

**Scope:** API client layer, WebSocket handler, data fetching hooks

### Test Cases

| Area | Test | Expected |
|---|---|---|
| API client | GET /api/messages returns paginated history | Messages render in chat |
| API client | POST /api/messages sends correctly | Message appears in chat |
| API client | 401 response shows re-auth prompt | Auth error state shown |
| API client | Network timeout shows error + retry | Retry button appears |
| WebSocket | Connects on app foreground | Connected state within 2s |
| WebSocket | Reconnects after disconnect | Auto-reconnect with backoff |
| WebSocket | Receives stream tokens in order | Chat updates progressively |
| WebSocket | Receives tool_call events | Activity feed updates |
| Task API | List scheduled tasks | Dashboard populates |
| Task API | Create task returns 201 | New task appears in list |
| Task API | Delete task removes from list | Optimistic update + confirm |
| TickTick proxy | Lists Seb project tasks | Tasks render in dashboard |
| Knowledge API | Lists vault files | Folder structure renders |
| Knowledge API | Returns note content | Markdown renders correctly |

---

## End-to-End Tests

**Tool:** Detox (React Native E2E testing on iOS Simulator)

**Scope:** Full user journeys from app launch to completion

### Test Plan

#### Journey 1: Send a message and receive a response
1. Launch app, navigate to Chat
2. Type "What time is it?" and send
3. Assert: agent thinking indicator appears
4. Assert: streamed response appears within 10 seconds
5. Assert: response contains time information

#### Journey 2: Delegate a task via Task Dashboard
1. Navigate to Task Dashboard
2. Tap "New Task" → fill in title "Check the weather"
3. Set schedule: once, 2 minutes from now
4. Save task
5. Assert: task appears in dashboard with correct next run time
6. Wait for task to fire
7. Assert: push notification received
8. Assert: result message appears in Chat

#### Journey 3: Browse Knowledge Base
1. Navigate to Knowledge Base
2. Assert: `seb/` folder visible
3. Tap a note (e.g., "Node.js Task Scheduling - State of the Art")
4. Assert: note content renders with markdown
5. Tap a wikilink
6. Assert: navigates to linked note

#### Journey 4: Notification tap deep link
1. Background the app
2. Agent sends a message (triggered manually)
3. Assert: push notification received within 5 seconds
4. Tap notification
5. Assert: app opens to correct chat thread
6. Assert: new message visible

#### Journey 5: Offline handling
1. Disable network
2. Open app
3. Assert: offline banner shown
4. Assert: cached messages still visible
5. Re-enable network
6. Assert: reconnects and loads new messages

---

## Manual / Exploratory Testing

Run before each release:

- [ ] Test on physical iPhone (not just simulator) — especially push notifications and Live Activities
- [ ] Test on latest iOS version and one version back
- [ ] Test with poor network (use Network Link Conditioner)
- [ ] VoiceOver accessibility walkthrough of all core screens
- [ ] Dark mode visual review
- [ ] Dynamic Type (large text) review
- [ ] Test notification delivery while app is: foreground, background, terminated

---

## Performance Testing

| Test | Tool | Pass Criteria |
|---|---|---|
| App cold launch | Xcode Instruments | < 2 seconds to interactive |
| First message stream token | Custom timing log | < 1 second |
| Chat scroll (1000 messages) | Instruments / FPS monitor | Consistent 60fps |
| Knowledge base search | Custom timing | < 500ms for 100 notes |
| Memory usage (1hr session) | Instruments | < 150MB |

---

## CI/CD

- Unit + integration tests run on every PR via GitHub Actions
- E2E tests run on merge to `main` (Simulator, not device)
- TestFlight build deployed on merge to `main`
- Device E2E tests run weekly (too slow for every PR)

---

## Related

- [02 - Features](./02-features.md)
- [03 - Success Criteria](./03-success-criteria.md)
- [06 - Timeline & Milestones](./06-timeline-and-milestones.md)
