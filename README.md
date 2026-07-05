# Porter Coordination Cockpit

> **👋 Picking this up? (maintained by [@sarthakgoel31](https://github.com/sarthakgoel31))**
> **Open [`START-HERE.md`](START-HERE.md) first** — it's the guided reading order (which files to
> read and in what order), current state, and what to work on next. Then [`HANDOFF.md`](HANDOFF.md)
> for the deep context. Everything runs locally in fake mode (no phone/accounts) — see
> [Run the whole thing locally](#run-the-whole-thing-locally-no-phone-no-paid-accounts) below.

Automates the **post-booking coordination** for a shop running 20–30 [Porter](https://porter.in)
deliveries/day — both sending to customers and receiving from suppliers. Booking stays manual in the
Porter app; this system handles everything painful after it.

> Built to work **without Porter's API** (which is currently unavailable) by ingesting the Porter
> app's notifications. A `PorterClient` seam lets the real API drop in later with no rewrite.

## The 5 coordination jobs
1. **Get the agent to the pickup** — WhatsApp location pin + shopfront photo + voice note (AI call backup).
2. **Track + catch route diversion/delay** — status milestones + expected-vs-actual time flag.
3. **Confirm reached** — auto-detected from Porter notifications.
4. **Confirm with the destination owner** — auto WhatsApp/AI call to the receiver.
5. **Payment coordination** — per-delivery payer tag + auto pre-notify + settlement ledger.

## Architecture
- **Backend (this repo, Plan 1 — done):** Node + TypeScript + Express + Node's built-in `node:sqlite`.
  A delivery state machine driven by captured notifications, the 5-job engine behind a `Messenger`
  interface, a dev simulator, and a REST API. Fully unit + e2e tested.
- **Messaging (Plan 3 — done):** `WhatsAppMessenger` over a `whatsapp-web.js` bot on a dedicated phone
  (driver/receiver comms; no SMS), behind a `WhatsAppClient` port (real/fake).
- **AI calls (Plan 3 — done):** provider-agnostic `TelephonyProvider` (`BolnaAdapter`) + `VoiceAgent`
  giving Hindi landmark-based directions, a `BudgetTracker` capping spend at ₹2,000/month, and a
  `CoordinationService` that warm-transfers hard/over-budget calls to the spare phone.
- **Dashboard (Plan 2):** React web app, installable as an Android APK.
- **Capture app (Plan 4):** Android notification-listener that forwards Porter notifications.

## Status
All merged and green — 123 backend + 22 web tests. Working today: notification capture → delivery
state machine → dashboard (installable PWA), the payment/settlement ledger, and the headline piece —
a **real-time conversational Hindi voice agent** (Twilio Media Streams ⇄ STT ⇄ LLM brain ⇄ TTS,
with barge-in and Google Places grounding) that has passed live driver-call audits. What sits
between this and "the shop runs it daily without us" is listed honestly in
[What's left](#whats-left) below. `HANDOFF.md` §12–13 is the single-file resume context;
`docs/DEPLOY.md` covers hosting.

## What's left

Everything below is for whoever picks this up next. The code works as a proven POC — a real driver
was guided to the shop by the AI on a live call (Prahladpur → Canara Bank → Muthoot Finance → "बस
आप अंदर आ जाइए"). It is **not yet** something the shop can run daily without us. Two honest lists:

### To be actually usable (live at the shop, no babysitting)

| # | Gap | What's needed | Status |
|---|-----|---------------|--------|
| 1 | **WhatsApp is dark** | Scan the QR on the Porter phone (`npm run wa:login`). Until then **every** WhatsApp send — location pin, shopfront photo, UPI QR, receiver confirms — is a silent no-op. | ⏳ the #1 blocker |
| 2 | **No stable host** | Runs on a dev laptop + an ephemeral `trycloudflare` tunnel; the Twilio webhook URL dies with the laptop. Needs an always-on box + a stable HTTPS URL (named tunnel or domain). `docs/DEPLOY.md`. | ⏳ |
| 3 | **Twilio is a trial** | Callers must "press any key" (trial gate) and the number is US (+1). Upgrade (~$20 PAYG) kills the gate + enables owner transfer; longer-term an Indian CPaaS number on the owner's own account for a +91 driver-facing line. | ⏳ |
| 4 | **Porter → AI call forwarding** | Point the Porter pickup contact (or call-forward the shop SIM) at the Twilio number so drivers actually reach the agent. | ⏳ |
| 5 | **Notifications are pasted by hand** | Auto-capture on the Porter phone: MacroDroid rule (`docs/MACRODROID-CAPTURE.md`, proven over LAN) or the native `android/` listener. | ⏳ |
| 6 | **Parser is half-tuned** | Real Porter samples still missing for: reached-pickup, reached-drop, delivered, fare-receipt. Tuned from live samples so far: assigned / started / searching-for-driver / cancelled. | ⏳ |
| 7 | **"Call driver" dials a dead number** | Porter masks caller IDs, and `call_log` back-fills that masked proxy into `driver_phone`. The real reachable contact is `driver_whatsapp` (captured on the keypad). Fix the backfill + dashboard to prefer it. | 🐛 known bug |
| 8 | **Voice → WhatsApp rescue not wired** | When a driver is lost or irritated, the agent should offer to send the shop photo + live pin: capture his WhatsApp number via DTMF in the media stream, then reuse the existing send pipeline. Design settled; gated on #1. | ⏳ |
| 9 | **Shopfront photo missing** | Drop `assets/shopfront.jpg`. | ⏳ 2 min |
| 10 | **Booking is still manual** | Porter has no public API (everything here works off app notifications). Real booking automation needs a Porter partner API or app automation — the one genuinely uncertain step. `docs/phase-0-porter-enterprise-outreach.md`. | ❓ hardest |
| 11 | **No paid end-to-end run yet** | One full live delivery with a real UPI collection, start to finish. The final exam. | ⏳ |
| 12 | Operator "settle" action + add-shop UI | Small dashboard gaps, deliberately deferred. | deferred |

### To be human-like on the phone

The agent already holds a real Hindi conversation (LLM brain, barge-in, real landmark knowledge).
What still separates it from a human dispatcher, in priority order:

| # | Gap | Fix (mostly designed already) |
|---|-----|-------------------------------|
| 1 | **Voice is "clear TTS", not a person** | Swap Edge → Cartesia Sonic behind the existing `TtsEngine` interface (~15-min adapter, `TTS_ENGINE=cartesia`; the $5/mo Pro plan carries a commercial license). Blocked only on a `CARTESIA_API_KEY`. |
| 2 | **Replies too long and slow** | Live-call audit: greeting 6.8 s, replies 8–12.6 s. Proven levers: Edge `rate:'+15%'` (~13% shorter) + tightening the one-sentence prompt (the model still emits compound multi-landmark sentences). |
| 3 | **Too formal** | Script humanizing — warmth, fillers ("हाँ जी", "अच्छा"), shorter casual Hindi. Prompt-only, free. |
| 4 | **Cost ceiling is an estimate, not a mechanism** | Extend the existing `BudgetTracker` gate to TTS character-spend: hard ₹2,000/mo, auto-fallback to the free Edge voice at ₹1,800, reset on the 1st. The voice degrades gracefully; the bill can never overrun. |
| 5 | **STT bills by the minute** | Swap Sarvam → Groq Whisper for STT (≈₹0.06/min) so call *duration* stays ~free; keep validating real-Hindi accuracy on live calls. |
| 6 | **Knows exactly one neighbourhood** | The curated landmark KB + a boot-time Google Places briefing cover this shop's area well. Scaling past one shop needs per-shop briefings (already `SHOP_LAT`/`SHOP_LNG` driven) and continued KB tuning from real calls. |

**One-line summary:** the brain is done — what's left is plumbing (WhatsApp login, stable host, paid
Twilio) and polish (warmer voice, shorter replies, a spend guard), plus the single real unknown:
automating the Porter booking itself.

## Run the whole thing locally (no phone, no paid accounts)

Everything runs in **dev/fake mode** (`PORTER_LIVE=0`, the default). The WhatsApp and AI-call
adapters are replaced by logging adapters that **print exactly what would be sent** to the server
console — so you can watch the full coordination flow without a phone or a Bolna account.

```bash
# terminal 1 — backend API on :3000 (dev/fake mode)
npm install
npx tsx src/index.ts

# terminal 2 — dashboard on :5173, proxies /api → :3000
cd web && npm install && npm run dev
```

Open the dashboard, tap a shop to book, then **simulate Porter notifications** to drive a delivery
through its lifecycle (the real data source — the Android app — does exactly this POST):

```bash
B=http://localhost:3000
# 1. add a customer shop
LID=$(curl -s -X POST $B/locations -H 'content-type: application/json' \
  -d '{"nickname":"Sharma Auto Parts","relationship":"customer","phone":"9810012345"}' | sed 's/[^0-9]//g')
# 2. one-tap booking (SEND, receiver pays)
curl -s -X POST $B/intent -H 'content-type: application/json' \
  -d "{\"direction\":\"SEND\",\"otherLocationId\":$LID,\"payer\":\"RECEIVER\"}"
# 3. simulate the Porter app notifications ("delivered" lands BEFORE the fare on purpose —
#    the receiver is still told the correct ₹, never ₹0)
for T in "Partner Ramesh (9876501234) assigned for order PRTR12345" \
         "Order PRTR12345 picked up" "Driver reached drop location for PRTR12345" \
         "Order PRTR12345 delivered" "PRTR12345 fare Rs 1,250"; do
  curl -s -X POST $B/capture -H 'content-type: application/json' -d "{\"text\":\"$T\"}"; echo
done
# 4. driver calls in for directions (Hindi landmark match)
curl -s -X POST $B/voice/inbound -H 'content-type: application/json' \
  -d '{"driverPhone":"9876501234","spoken":"canara bank ke paas hoon"}'; echo
# 5. inbound WhatsApp reply side (Jobs 4 & 5): receiver confirms, driver forwards a UPI id
curl -s -X POST $B/whatsapp/inbound -H 'content-type: application/json' \
  -d '{"from":"9810012345","body":"haan aa gaya"}'; echo
curl -s -X POST $B/whatsapp/inbound -H 'content-type: application/json' \
  -d '{"from":"9876501234","body":"sir ramesh@okhdfc pe bhej do"}'; echo
# 6. late/diverted alerts + payment ledger
curl -s $B/alerts; echo
curl -s $B/ledger; echo
```

Watch terminal 1: you'll see the WhatsApp pin/photo/voice-note and the AI-call script that *would*
be sent. The dashboard (terminal 2) shows the live delivery + timeline + ledger. When the Porter
phone + Bolna account are ready, set `PORTER_LIVE=1` to swap the logging adapters for the real ones.

## Live WhatsApp test (Stage 1 — free, needs the Porter phone)

Proves the real WhatsApp send against the Porter number (9599157340) without any paid accounts:

```bash
npm i whatsapp-web.js qrcode-terminal   # one-time (heavy — pulls puppeteer)
# If puppeteer's bundled Chromium fails to download, point at an installed browser:
export PUPPETEER_EXECUTABLE_PATH="/c/Program Files/Google/Chrome/Application/chrome.exe"
npm run wa:login                        # prints a QR in the terminal
#   → on the Porter phone: WhatsApp → Linked Devices → scan it
npm run wa:login -- 91XXXXXXXXXX        # log in + send a test WhatsApp to that number
```

`wa:login` saves the session under `.wwebjs_auth/` (gitignored) using the same id the server uses,
so afterwards `PORTER_LIVE=1 npx tsx src/index.ts` reuses the login with no re-scan.
`PUPPETEER_EXECUTABLE_PATH` (optional) makes both `wa:login` and the live server use a system
Chrome/Edge instead of puppeteer's download. See `HANDOFF.md` §11 for the rest of go-live
(Bolna/Exotel AI calls, assets) and the staged test ladder.

## Develop

**Backend (API engine):**
```bash
npm install
npm test               # vitest — 123 tests
npx tsx src/index.ts   # boots the API on :3000 (PORTER_LIVE=1 for real adapters)
```
Requires Node 24+ (uses the built-in `node:sqlite`).

**Dashboard (web UI) — in `web/`:**
```bash
cd web
npm install
npm test               # vitest + testing-library — 15 tests
npm run dev            # Vite dev server (proxies /api → backend :3000)
npm run build          # production build → web/dist
```
Run the backend and `web` dev server together; the dashboard talks to the API via the `/api` proxy.

## Layout
- `src/db` schema + seed · `src/deliveries` status machine + service · `src/capture` notification
  parsers + matcher · `src/tracking` diversion · `src/messenger` WhatsApp adapter · `src/telephony`
  voice/Bolna · `src/landmarks` KB + matcher · `src/budget` spend tracker · `src/coordination`
  orchestrator · `src/api` REST + voice routes · `src/dev` logging adapters (fake-mode visibility) ·
  `src/sim` dev simulator.
- `web/` React dashboard · `android/` notification-capture app (Plan 4) · `docs/` specs, plans, deploy.
- `docs/` design spec, plans, and phase docs.
