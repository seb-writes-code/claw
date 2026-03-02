# Risks & Assumptions

## Risks

### Real-time Sync

**Risk:** WebSocket connection from app to Nanoclaw host requires the host to be publicly reachable (or accessible via VPN/Tailscale). If the host is behind NAT without port forwarding, real-time streaming won't work.

**Likelihood:** Medium (depends on network setup)

**Mitigation:**
- Use Tailscale to expose the Nanoclaw API privately to the iPhone
- Or: add a lightweight cloud relay (Cloudflare Tunnel, ngrok, or a small VPS) to proxy connections
- Fallback: polling instead of WebSocket (worse UX but functional)

---

### Live Activities Complexity

**Risk:** ActivityKit integration requires careful handling of push-to-start notifications and background update budgets.

**Likelihood:** Medium

**Mitigation:**
- Treat Live Activities as strictly v1.1, not MVP
- ActivityKit is fully native — no bridging overhead
- Follow Apple's background activity guidelines to avoid budget exhaustion

---

### App Store Review

**Risk:** Apple may flag the app for AI content policies, particularly around agent autonomy and automated actions.

**Likelihood:** Low (private/personal app distributed via TestFlight indefinitely)

**Mitigation:**
- Distribute via TestFlight only for personal use — no App Store submission required for MVP
- If public distribution is desired, frame as a "personal assistant interface" tool

---

### Nanoclaw API Stability

**Risk:** Adding an API server to Nanoclaw introduces surface area for bugs that could affect the existing Telegram/WhatsApp functionality.

**Likelihood:** Medium

**Mitigation:**
- API server runs as a separate process or on a separate port
- Feature-flagged off by default
- Comprehensive integration tests before enabling

---

### SwiftUI Streaming Performance

**Risk:** Frequent state updates during token streaming may cause SwiftUI to re-render too aggressively.

**Likelihood:** Low

**Mitigation:**
- Use `@Observable` / fine-grained observation to limit re-renders
- Batch WebSocket token updates (debounce at 50ms before publishing to view)
- Profile with Xcode Instruments before optimising prematurely

---

## Assumptions

| # | Assumption | If Wrong... |
|---|---|---|
| A1 | Nanoclaw host is accessible from iPhone (via local network or Tailscale) | Need cloud relay infrastructure |
| A2 | SwiftUI supports all required UI patterns for the app | May need UIKit fallbacks for edge cases |
| A3 | Chris will handle Xcode/certificate setup | Timeline extends if this is unfamiliar |
| A4 | Obsidian vault is already accessible to Nanoclaw container | Already confirmed |
| A5 | TickTick API is stable and sufficient | May need to proxy differently |
| A6 | Telegram will remain as fallback during development | Parallel operation required |

---

## Dependencies

| Dependency | Owner | Status |
|---|---|---|
| Nanoclaw API server | Seb | To be built |
| Apple Developer account | Chris | Required for TestFlight |
| Tailscale (or equivalent) | Chris | Required for remote access |
| Xcode project setup | Chris | Standard setup |
| APNs certificate | Chris (via Xcode) | Required for push notifications |

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [04 - Technical Architecture](./04-technical-architecture.md)
- [06 - Timeline & Milestones](./06-timeline-and-milestones.md)
