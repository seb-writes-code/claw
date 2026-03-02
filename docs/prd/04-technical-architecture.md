# Technical Architecture

## Stack Recommendation

### Client: React Native (Expo Bare Workflow)

**Why React Native over Flutter/Capacitor:**
- TypeScript — consistent with sandctl and existing codebase
- Expo ecosystem reduces DevOps overhead significantly
- Mature native module ecosystem for deep iOS integration
- Live Activities achievable via `expo-activity-kit` or custom native module
- Better long-term cross-platform story if Android is ever needed

**Why bare workflow (not managed Expo):**
- Live Activities require native Swift code
- Custom push notification handling
- WebSocket / streaming control at the native layer

**Key Libraries:**
| Library | Purpose |
|---|---|
| `expo-notifications` | Push notifications + APNs integration |
| `expo-router` | File-based navigation |
| `@tanstack/react-query` | Data fetching, caching, optimistic updates |
| `zustand` | Local UI state management |
| `react-native-markdown-display` | Render Obsidian markdown |
| `socket.io-client` / native WebSocket | Real-time streaming |
| `react-native-mmkv` | Fast local storage (message cache) |

---

## Backend: Nanoclaw API Layer

A new lightweight API server needs to be added to Nanoclaw (or alongside it) to serve the app. It does **not** replace the existing Telegram/WhatsApp flow — it runs in parallel.

### New Endpoints Required

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/messages` | GET | Paginated message history for a group |
| `/api/messages` | POST | Send a message (same as Telegram trigger) |
| `/api/messages/stream` | WebSocket | Real-time message + tool activity stream |
| `/api/tasks/scheduled` | GET | List all scheduled tasks |
| `/api/tasks/scheduled` | POST | Create scheduled task |
| `/api/tasks/scheduled/:id` | PATCH | Pause/resume/update task |
| `/api/tasks/scheduled/:id` | DELETE | Delete task |
| `/api/tasks/ticktick` | GET | Proxy to TickTick Seb project |
| `/api/tasks/ticktick` | POST | Create TickTick task |
| `/api/tasks/ticktick/:id/complete` | POST | Complete TickTick task |
| `/api/knowledge` | GET | List Obsidian vault files |
| `/api/knowledge/*` | GET | Read a specific note (rendered markdown) |

### Authentication

- JWT or API key issued to the app
- Key stored in iOS Keychain
- All API traffic over HTTPS (TLS)
- No auth token in URLs — header only

### Real-time Streaming

The core UX differentiator is streaming. Two approaches:

**Option A: WebSocket (recommended)**
- Persistent connection from app to Nanoclaw API
- Server pushes events: `message`, `tool_call`, `tool_result`, `stream_token`, `agent_done`
- Works well for both streaming tokens and tool activity feed
- Handles reconnection gracefully with exponential backoff

**Option B: Server-Sent Events (SSE)**
- Simpler — HTTP-based, no WS handshake
- One-directional (server → client only)
- Less ideal for bidirectional agent interaction

**Recommendation: WebSocket**

---

## Data Flow

```
iOS App
  │
  ├─ Send message ──────────────────► Nanoclaw API ──► Message DB ──► Agent Container
  │                                                                          │
  ├─ WebSocket stream ◄─────────────── Nanoclaw API ◄── IPC stream ◄────────┘
  │    (tokens, tool calls, results)
  │
  ├─ Task Dashboard ◄──── REST API ──► Nanoclaw Scheduler / TickTick
  │
  └─ Knowledge Base ◄──── REST API ──► Obsidian vault filesystem
```

---

## Push Notifications

- APNs (Apple Push Notification service)
- Nanoclaw sends push when agent emits a message
- Payload includes: message preview, group ID, message ID
- App handles notification tap → deep link to correct chat/thread
- Background refresh for task completion notifications

---

## iOS-Specific Integrations

### Live Activities (v1.1)
- ActivityKit framework (Swift native module via RN bridge)
- Shows agent task name + elapsed time on Dynamic Island / lock screen
- Updated via push notification (background ActivityKit update)

### Siri Shortcuts (v1.2)
- "Hey Siri, ask Seb to…" → opens app with pre-filled message

---

## Security Considerations

- API key stored in iOS Keychain (not UserDefaults)
- All traffic TLS 1.3+
- Message content never cached to iCloud backup (set `NSURLIsExcludedFromBackupKey`)
- Biometric app lock (Face ID / Touch ID) — optional user setting

---

## Open Questions

1. Does Nanoclaw's host expose a public IP, or does the app need to connect via Tailscale/VPN?
2. Should the API server be part of Nanoclaw itself, or a separate process?
3. How do we handle multiple groups in the app — tab per group or unified inbox?

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [02 - Features](./02-features.md)
- [05 - Testing Strategy](./05-testing-strategy.md)
- [07 - Risks & Assumptions](./07-risks-and-assumptions.md)
