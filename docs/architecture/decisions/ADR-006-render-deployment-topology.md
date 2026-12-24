# ADR-006: Render Always-On Deployment & WebSocket Reliability

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.2)
- **Context:** VoxCommerce requires public HTTPS webhooks, persistent inbound `wss://` WebSockets for Twilio ConversationRelay, reliable graceful shutdown during deploys, and a live hosted dashboard for hackathon judging.

## Alternatives Considered
1. **Render Free Web Service:** `$0/mo`, spins down after **15 minutes idle** (~60s wake-up) — breaks Twilio webhook timeouts and live judge demos.
2. **Serverless HTTP Functions (e.g., Vercel):** Unsuitable for persistent inbound ConversationRelay WebSocket connections.
3. **Render Static Site (Free) + Render Starter Always-On Web Service (`~$7/mo`, 512 MB RAM) + Upstash QStash *(Proposed)*:** Zero cold starts, native inbound `wss://`, no separate paid worker instance required.

## Decision
Deploy `apps/web` as a **Render Static Site** and `apps/api` as an **always-on Render Starter Web Service** with full lifecycle hardening:
- **Heartbeat & Stale Connections:** Server sends WS `ping` every `25s`; drops unresponsive sockets after `10s` (faster than Twilio's verified `45s` ping timeout) so Twilio `applicationReconnect="true"` can cleanly re-establish if the call is active.
- **Active-Call Tracking:** Track live sockets in-memory (`Map<sessionId, ActiveCallHandle>`) backed by MongoDB session state (`turnSeq`, `pendingConfirmation`, incremental `transcript_turns`).
- **Verified Render Zero-Downtime Sequence & `SIGTERM`:** Render boots the **new instance**, waits for `/ready` to pass, switches traffic, waits **60 seconds**, then sends **`SIGTERM`** to the **old instance** with a **30-second default window** (extendable to **300s**). On `SIGTERM`: flip `/ready` to `503`, stop Outbox Relay, abort pending LLM turns, flush unsaved transcript turns (`< 2s`), close sockets with code **`1012 Service Restart`** (officially triggers `applicationReconnect="true"` — *never* `1000` during deploy!), letting Twilio reconnect onto the already-healthy new instance, then exit `0`. *Limitation:* if the new instance is unhealthy during Twilio's reconnect window (3 attempts, waiting `500ms` then `1s` = `1.5s–2.5s` backoff + up to `3s` upgrade timeout/attempt → **estimated `~10.5s–11.5s` total** — *estimate only, not a guaranteed worst-case bound; exact pre-attempt-1 delay unverified*) or a call exceeds 5 total reconnects, Twilio ends the call.
- **Health Probes:** `GET /health` (event-loop liveness) vs `GET /ready` (MongoDB connected + env valid + not draining).
- **Resource Sizing & Capacity Validation:** Do **not** invent a fixed concurrent-call ceiling for 512 MB RAM. Validate capacity via a synthetic load test (mocked Gemini delay `600–1200ms` + real Atlas M0) measuring RSS/call, event-loop lag (p95 `< 50ms`), turn latency (p95 `< 2.0s`), Atlas ops/sec (vs `100 ops/s` M0 limit), and zero dropped audits at **5× expected demo burst** for 15 minutes.

## Trade-offs
- **Pros:** Low predictable cost (`~$7/mo`), zero cold starts, resilient deploy draining paired with `applicationReconnect="true"`.
- **Cons:** Single instance limits peak concurrency; deploys should still be avoided during live judging demos.

## Official Evidence
- Render WebSockets: https://render.com/docs/websocket
- Render Deploys & `SIGTERM` Graceful Shutdown (30s default / up to 300s): https://render.com/docs/deploys
- Render Free Tier 15-min spin-down: https://render.com/docs/free
- Render Background Workers & Pricing: https://render.com/docs/background-workers · https://render.com/pricing

## Risks & Uncertainties
- Exact memory overhead per active `@google/genai` stream + WS session must be measured in load test (not assumed).
- Atlas M0 `100 ops/sec` limit may constrain high bursts before Render RAM does.

## Reconsideration Conditions
- Upgrade Render instance size or split Voice WS Gateway horizontally with sticky routing / call draining if load-test metrics fail target headroom.
