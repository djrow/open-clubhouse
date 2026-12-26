# Scaling Roadmap & Known Load Limits

## Design Envelope

Open Clubhouse is engineered for **local clubs, pickup sports leagues, and neighborhood groups (~20–300 members, ~5–15 concurrent active users)**. Within this envelope, **Cloudflare Pages + D1 Free Tier** is viable out of the box without a VPS.

The items below track the specific architectural ceilings that will surface first if user load or room sizes grow beyond that envelope.

---

## Tracked Scaling & Load Risks

### 1. HTTP Delta-Sync Polling vs. Cloudflare Workers 100k req/day Free Limit
- **Files:** `public/js/clubhouse/panels.js` (`Store.pollDeltaSync()`), `public/js/store/sync.js`, `src/app/routes/chat/sync.js`
- **Risk:** Continuous polling every 3–5s from ~15–20 all-day open tabs (or game-day spikes) can exhaust Cloudflare Workers' 100,000 requests/day free-tier limit.
- **TODOs:**
  - [ ] Pause or heavily throttle polling when `document.hidden === true` (Page Visibility API).
  - [ ] Add exponential backoff during idle periods when no new sync events arrive.
  - [ ] Consider Durable Objects WebSockets only if targeting >30 concurrent always-on chatters.

### 2. P2P WebRTC Voice Mesh Ceiling & Missing TURN Relay
- **Files:** `public/js/rtc.js` (`RTCPeerConnection`, `getIceConfiguration`, `privacyRelayMode`), `src/app/routes/rtc.js`
- **Risk:** Full-mesh WebRTC requires `N - 1` uplinks per participant (works well for 4–8 people, degrades around 10–12, and breaks on mobile uplinks beyond ~15). Without a configured TURN server, ~10–20% of users behind strict cellular or corporate symmetric NATs cannot connect.
- **TODOs:**
  - [ ] Enforce or warn on a soft voice room cap (e.g., 8–10 active speakers).
  - [ ] Document optional TURN relay setup (e.g., Cloudflare Calls or `coturn`).
  - [ ] Keep SFU migration (LiveKit / Cloudflare Calls) as an opt-in path if rooms exceed 10 active speakers.

### 3. D1 Single-Writer Contention & 100k Writes/Day Free Cap
- **Files:** `public/js/rtc.js` (`rtcState.heartbeatTimer`), `src/app/routes/rtc.js`, `src/app/routes/events/rsvps.js`, `src/app/routes/chat/messages.js`
- **Risk:** Frequent voice/presence heartbeats writing to `CHAT_DB` can burn through D1's 100k daily writes, and simultaneous RSVP clicks on a capped event can hit SQLite write-lock contention.
- **TODOs:**
  - [ ] Keep presence/heartbeat intervals coarse (e.g., 20–30s+) or coalesce writes.
  - [ ] Verify atomic/idempotent RSVP + waitlist promotion under concurrent load.
  - [ ] Add retry-on-busy handling where needed.

### 4. E2EE Key-Recovery UX & Google Drive Storage Burst Limits
- **Files:** `public/js/crypto.js`, `public/js/store/e2ee.js`, `src/app/storage/gdrive.js`, `src/app/routes/media/gallery.js`
- **Risk:** Real users clearing browser storage, switching devices, or joining channels late can hit "unable to decrypt" friction; post-event bursts of photo/video uploads on `STORAGE_PROVIDER = "gdrive"` can hit Google Drive OAuth rate limits faster than R2.
- **TODOs:**
  - [ ] Add clear recovery/re-key prompts and E2EE onboarding copy.
  - [ ] Add client-side upload throttling/retry and recommend R2 for media-heavy clubs.

---

## Pre-Launch Load Verification Checklist
- [ ] Simulate 25 concurrent polling tabs over 10 minutes and measure req/min + D1 read/write counts.
- [ ] Simulate a 40-user simultaneous RSVP stampede against a capped event with waitlist promotion.
- [ ] Test voice room join/leave across mobile cellular NAT + desktop Wi-Fi (with and without TURN).
