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

**Risk:** Live Activities require native Swift code and a custom React Native bridge. This is significantly more complex than standard RN development and may delay v1.1.

**Likelihood:** High (confirmed by RN community experience)

**Mitigation:**
- Treat Live Activities as strictly v1.1, not MVP
- Evaluate `expo-activity-kit` when it matures
- Worst case: implement as a native Swift module with thin RN bridge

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

### React Native Performance

**Risk:** Streaming token rendering and real-time tool activity feed may cause performance issues in React Native (JS bridge overhead).

**Likelihood:** Low-Medium

**Mitigation:**
- Use `react-native-reanimated` for smooth animations
- Virtualize message list (FlashList instead of FlatList)
- Batch WebSocket updates (don't re-render on every token — debounce at 50ms)

---

## Assumptions

| # | Assumption | If Wrong... |
|---|---|---|
| A1 | Nanoclaw host is accessible from iPhone (via local network or Tailscale) | Need cloud relay infrastructure |
| A2 | React Native can support all required deep iOS integrations | May need to move some features to v1.1 or go fully native |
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
| Expo bare workflow | Seb | Standard setup |
| APNs certificate | Chris (via Xcode) | Required for push notifications |

---

## Related

- [00 - Executive Summary](./00-executive-summary.md)
- [04 - Technical Architecture](./04-technical-architecture.md)
- [06 - Timeline & Milestones](./06-timeline-and-milestones.md)
