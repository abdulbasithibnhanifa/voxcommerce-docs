# ADR-001: Twilio ConversationRelay as Primary Voice Layer

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.2)
- **Context:** VoxCommerce targets **Track 1: The Voice AI Agent** in the Twilio Voice AI Hackathon (deadline Jan 25, 2027, 5:00 PM PT / Jan 26, 2027, 6:30 AM IST). The system requires natural real-time voice conversations, native interruption handling, resilient reconnection, and strict caller-ID/security controls.

## Alternatives Considered

| Criterion | ConversationRelay (`<ConversationRelay>`) | Media Streams (`<Stream>`) | Twilio Agent Connect (TAC) |
| :--- | :--- | :--- | :--- |
| **Hackathon Eligibility** | Explicitly supported | Explicitly supported | Explicitly supported |
| **Wire Format** | Structured JSON (`setup`, `prompt`, `interrupt`, `dtmf`, `text` tokens w/ `last`) | Raw Base64 8kHz μ-law audio | Multi-channel SDK/framework |
| **STT / TTS Ownership** | Managed natively by Twilio | Self-built/integrated STT, TTS & transcoding | Delegated via SDK |
| **Interruption / Reconnect** | Native `interrupt` (`utteranceUntilInterrupt`, `durationUntilInterruptMs`) + `applicationReconnect="true"` (close codes `1001/1006/1011/1012/1013` or 45s ping timeout; 3 attempts waiting `500ms` then `1s` = `1.5s–2.5s` backoff + up to `3s` upgrade timeout/attempt = estimated `~10.5s–11.5s`, not a guaranteed worst-case bound; max 5 reconnects/call, 500 events / 10s buffer; `1000` ends call) | Manual VAD, buffer clear & reconnect logic | Framework-managed |
| **Pricing** | `~$0.07/min` CR + Voice mins + LLM tokens | Voice mins + separate STT + TTS + LLM | Voice mins + provider/LLM |
| **Complexity** | **Low–Medium** (best fit for timeline) | High | Medium |

## Decision
Use **Twilio Programmable Voice + ConversationRelay (`<Connect><ConversationRelay applicationReconnect="true">`)** over `wss://`, with:
1. Fail-closed `X-Twilio-Signature` validation on the initial WS upgrade handshake (exact canonical URL verified by integration test for `wss://` vs `https://` helper-library nuances).
2. Short-lived HS256 `sessionToken` (`iss`, `aud`, `jti`, `callSid`, `tenantId`, `orderId`, `sessionId`, `exp`) passed via `<Parameter>`.
3. Distinct `initial` vs `reconnect` authentication handling (replays rejected; terminated sessions rejected; `reconnect` requires matching `callSid`/`sessionId` and `terminatedAt == null`).
4. Explicit Geo Permissions + per-merchant `allowedCountries[]` and non-Indian international caller ID when dialing `+91` destinations.

## Trade-offs
- **Pros:** Eliminates raw audio-pipeline risk, provides native barge-in and reconnection buffering, exposes full backend control over Gemini and policy authorization.
- **Cons:** Adds `~$0.07/min` ConversationRelay fee on top of Voice minutes (`~$0.013–$0.014/min` US outbound vs `~$0.0496/min` India mobile / `~$0.0699/min` landline); less low-level control than raw audio streams.

## Official Evidence
- ConversationRelay docs (`setup`, `prompt`, `interrupt`, `utteranceUntilInterrupt`, `applicationReconnect`, `X-Twilio-Signature`, `last`): https://www.twilio.com/docs/voice/conversationrelay
- India Voice Guidelines (international non-Indian caller ID required, Voice OTP ban, short-duration call blocks, TRAI UCC): https://www.twilio.com/en-us/guidelines/in/voice
- Voice Pricing: https://www.twilio.com/en-us/voice/pricing
- Twilio Voice API (`POST /Calls` lacks `Idempotency-Key`; `GET /Calls.json` has no custom correlation filter — only subresources `/Payments.json` and `/UserDefinedMessages` accept `idempotencyKey`): https://www.twilio.com/docs/voice/api · https://www.twilio.com/docs/voice/api/call-resource

## Risks & Uncertainties
- Trial account restrictions (verified IDs only, trial disclaimer) and unconfirmed promotional credit.
- Outbound call idempotency gap: `POST /Calls` lacks `Idempotency-Key` and `calls.list()` cannot prove unique attribution — use signed `statusCallback` correlation + `UNCERTAIN_DIAL` / `NEEDS_REVIEW` escalation (`ADR-005`).
- India carrier blocking on high-volume short calls & TRAI commercial consent rules.
- Exact `X-Twilio-Signature` URL scheme expectation (`wss://` vs `https://`) must be integration-tested with the pinned `twilio` SDK version.

## Reconsideration Conditions
- Revisit **Media Streams** if a speech-to-speech model or proprietary STT/TTS engine becomes required.
- Revisit **TAC** if VoxCommerce later unifies Voice, SMS, and chat behind Twilio Conversation Memory.
