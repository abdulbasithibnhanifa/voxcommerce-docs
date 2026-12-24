# VoxCommerce — Foundational System Architecture (Revision 1.1)

> **Document Status:** Proposed — Revised After Architecture Review (Awaiting Human Approval)  
> **Version:** 1.1.0  
> **Date:** 2026-12-24 (IST)  
> **Target Event:** Twilio Voice AI Hackathon — Track 1: *The Voice AI Agent* (Deadline: January 25, 2027, 5:00 PM PT / January 26, 2027, 6:30 AM IST)  
> **Product Direction:** Option C — Independent, Multi-Tenant B2B SaaS AI Voice Commerce Verification & Action Engine  
> **Workflow Gate:** **Architecture** → Development Plan → Implementation Plan → Implementation → Review

> [!IMPORTANT]
> **Independence Notice:** VoxCommerce is a completely independent product, codebase, architecture, and business system. It has no runtime dependency, shared codebase, shared infrastructure, or integration requirement with any other project or repository. External integrations (e-commerce, WhatsApp, fulfillment webhooks) are optional, independently configurable adapter boundaries.

> [!NOTE]
> **Key Changes in v1.1 (Architecture Review Corrections):**
> 1. Added explicit **India & International calling constraints** (international non-Indian caller ID rule, carrier short-call blocks, Voice OTP ban, TRAI consent, Geo Permissions, trial limitations, demo fallback).
> 2. Upgraded action/audit consistency to **MongoDB multi-document ACID transactions + Transactional Outbox** (`outbox_events`), and replaced imprecise "immutable" claims with a 4-tier audit terminology model.
> 3. Hardened **ConversationRelay WebSocket security** (`X-Twilio-Signature` URL-matching caveat, short-lived audience-bound `sessionToken`, replay prevention, `applicationReconnect="true"` semantics, termination invalidation).
> 4. Added full **Gemini generation concurrency & cancellation protocol** (`generationId`, `turnSeq`, `abortSignal`, stale-result rejection, tool cancellation, confirmation invalidation, duplicate proposal dedupe, verified late-2026 Flash model candidates).
> 5. Strengthened **multi-tenant isolation** with explicit identity model recommendation (**Option A: Global Users + `tenant_memberships`**), per-collection ownership rules, and a 9-resource cross-tenant test matrix.
> 6. Revalidated **Upstash QStash** exact limits (10-min publish dedupe ≠ execution idempotency, DB-backed `job_executions`, retry billing, 7-day Free delay, 1 MB Free size, 3-day DLQ, quota math).
> 7. Added **Privacy & AI Data Handling** (Gemini Free vs Paid tier data usage, consent/disclosure, erasure vs audit, no unproven legal compliance claims).
> 8. Hardened **Render WebSocket deployment reliability** (`SIGTERM` 30s/300s drain, ping/pong heartbeat, active-call tracking, session recovery, load-test-based capacity target instead of invented numbers).

---

## Table of Contents

1. [Product Vision, Scope & Independence](#1-product-vision-scope--independence)
2. [Hackathon Alignment (Track 1: The Voice AI Agent)](#2-hackathon-alignment-track-1-the-voice-ai-agent)
3. [System Architecture Overview](#3-system-architecture-overview)
4. [Telephony Geography, India Calling Feasibility & Demo Strategy](#4-telephony-geography-india-calling-feasibility--demo-strategy)
5. [The 16 Required Architecture Capabilities](#5-the-16-required-architecture-capabilities)
6. [Voice Security, Reconnection & Gemini Concurrency Lifecycles](#6-voice-security-reconnection--gemini-concurrency-lifecycles)
7. [Atomic Business Actions, Audit Consistency & Outbox Pattern](#7-atomic-business-actions-audit-consistency--outbox-pattern)
8. [Data Architecture & Multi-Tenant Isolation](#8-data-architecture--multi-tenant-isolation)
9. [Background Processing, QStash Reliability & Idempotency](#9-background-processing-qstash-reliability--idempotency)
10. [Privacy, AI Data Handling & Security Controls](#10-privacy-ai-data-handling--security-controls)
11. [Deployment Reliability & Capacity Validation](#11-deployment-reliability--capacity-validation)
12. [Integration Boundaries](#12-integration-boundaries)
13. [MVP Scope & Action Allowlist](#13-mvp-scope--action-allowlist)
14. [Risks, Constraints & Open Product Decisions](#14-risks-constraints--open-product-decisions)
15. [Supporting ADRs & Official Documentation Sources](#15-supporting-adrs--official-documentation-sources)

---

## 1. Product Vision, Scope & Independence

### 1.1 Vision
> *Enable online merchants to verify, clarify, and manage Cash-on-Delivery (COD) orders through natural, real-time, auditable AI phone conversations — where every business mutation is deterministically authorized and atomically audited by the backend.*

### 1.2 Core Trust Principle
```text
Customer Speech & Order Strings (UNTRUSTED)
        │
        ▼
Gemini Conversational Layer (UNDERSTANDS & PROPOSES ONLY — ZERO DB ACCESS)
        │  structured proposal (no tenantId / orderId / price / qty args)
        ▼
Deterministic Policy & Action Executor (EPOCH CHECK + SCHEMA + POLICY + STATE + CONFIRMATION)
        │  MongoDB ACID Transaction (Order Update + ActionAudit + OutboxEvent)
        ▼
MongoDB Atlas (3-Node Replica Set) ──▶ Recoverable Outbox Relay ──▶ Downstream Jobs / Alerts
```

### 1.3 Product Ownership
VoxCommerce **independently owns**: merchant onboarding & tenant memberships, auth, order ingestion (Demo Simulator + optional Shopify adapter), COD eligibility, outbound scheduling & retry/callback management, Twilio Voice/ConversationRelay integration, Gemini orchestration, structured action proposals, deterministic policy authorization, atomic audit & outbox persistence, transcripts & summaries, notifications, dashboard analytics, and observability.

VoxCommerce **does not own**: courier rate shopping, carrier booking, AWB generation, or physical shipping-label printing (exposed only as optional signed outbound webhook events).

---

## 2. Hackathon Alignment (Track 1: The Voice AI Agent)

Verified via official references ([twilio.devpost.com](https://twilio.devpost.com/) · [twilio.devpost.com/rules](https://twilio.devpost.com/rules) — *final rule text should be visually re-checked before submission*):

| Criterion / Requirement | Architectural Satisfaction |
| :--- | :--- |
| **Track 1: Voice AI Agent** | Real-time interactive outbound phone agent executing real order-verification workflows. |
| **Required Twilio Tech** | Twilio Programmable Voice + **ConversationRelay** (`<Connect><ConversationRelay>`) over `wss://`. |
| **1. Technological Implementation** | ConversationRelay streaming (`last: true`), `applicationReconnect="true"`, generation-epoch cancellation, ACID action+audit transactions, signed QStash jobs. |
| **2. Conversation Design** | Natural multi-turn Q&A, concise replies, explicit AI disclosure, barge-in handling (`utteranceUntilInterrupt`), confirmation read-back, graceful timeout fallbacks. |
| **3. Potential Impact** | Recovers revenue on COD orders via Q&A and safe updates instead of binary cancel-on-confusion, while preventing RTO losses. |
| **4. Innovation** | Deterministic server-side **Policy & Action Executor** with visible `BLOCKED_BY_POLICY` audit evidence against live prompt-injection attempts. |
| **5. Presentation** | Demo showcases a live call early (`< 15s`), a natural confirmation/modification, a blocked unauthorized request, and live dashboard updates. |
| **Submission Artifacts** | Public GitHub repo with MIT license, hosted demo URL, `< 3-minute` public video, judge test credentials & demo calling instructions. |
| **Deadline** | **January 25, 2027, 5:00 PM PT** (**January 26, 2027, 6:30 AM IST**). |

---

## 3. System Architecture Overview

```mermaid
flowchart TB
    subgraph External["External Services & Actors"]
        Store["Online Store (Demo Simulator / Optional Shopify Webhook)"]
        Customer["Customer Phone (PSTN)"]
        Merchant["Merchant User (Browser)"]
        Twilio["Twilio Voice + ConversationRelay + Sandbox Messaging"]
        Gemini["Google Gemini API (@google/genai)"]
        QStash["Upstash QStash (HTTP Scheduler & Retries)"]
        Downstream["Optional Fulfillment Webhook Consumer"]
    end

    subgraph VoxCommerce["VoxCommerce (TypeScript Modular Monolith)"]
        Web["React + Vite + Tailwind (Render Static Site)"]
        API["Express REST API + Signed Webhooks (Render Starter)"]
        WS["Voice Session Gateway (wss:// ConversationRelay)"]
        JobEP["Signed Job Endpoints (/internal/jobs/*)"]
        OutboxRelay["Outbox Relay Worker (In-Process Interval + QStash Kick)"]

        subgraph Core["Core Domain Modules"]
            Auth["Auth & Tenant Memberships (Option A)"]
            OrderSvc["Order & State Machine Service"]
            CallSvc["Call Lifecycle, Geo & Retry Service"]
            AIOrch["Gemini Orchestrator (Epoch & Abort Guard)"]
            Policy["Policy & Action Executor (ACID Tx)"]
            Summary["Post-Call Summary Service"]
            Notify["Notification Service & Adapters"]
            Audit["Append-Only Action Audit Service"]
        end

        DB[("MongoDB Atlas (3-Node Replica Set)")]
    end

    Store -->|"HMAC Webhook / Simulator"| API
    Merchant <-->|"HTTPS + HTTP-only Cookie / JWT"| Web
    Web <-->|"REST API"| API

    API --> Auth --> OrderSvc --> DB
    OrderSvc -->|"Transact: Order + OutboxEvent"| OutboxRelay
    OutboxRelay -->|"Publish w/ Dedupe ID"| QStash
    QStash -->|"Upstash-Signature (Raw Body)"| JobEP
    JobEP -->|"job_executions idempotency"| CallSvc -->|"calls.create()"| Twilio

    Twilio <-->|"PSTN Voice"| Customer
    Twilio <-->|"WSS JSON (setup, prompt, interrupt, dtmf)"| WS
    WS --> AIOrch <-->|"generateContentStream + abortSignal"| Gemini
    AIOrch -->|"Proposal + generationId + turnSeq"| Policy
    Policy -->|"ACID Tx: Order + Proposal + Audit + Outbox"| DB
    Policy --> Audit

    WS -->|"Call End -> Outbox / QStash"| QStash
    JobEP --> Summary --> Gemini
    Summary --> DB
    JobEP --> Notify --> Twilio
    OutboxRelay -.->|"Signed Webhook (ORDER_READY)"| Downstream
```

---

## 4. Telephony Geography, India Calling Feasibility & Demo Strategy

*Verified fact vs design choice:* All rules below reflect official Twilio documentation ([India Voice Guidelines](https://www.twilio.com/en-us/guidelines/in/voice) · [Twilio Voice Pricing](https://www.twilio.com/en-us/voice/pricing)).

### 4.1 Verified Regulatory & Carrier Constraints (India `+91` & International)
1. **Caller ID Rule for India (`VERIFIED`):** Outbound calls to India **can only be made from international (non-Indian) caller IDs**. Outbound calls originating from Indian (`+91`) caller IDs are blocked.
2. **Voice OTP / 2FA Prohibition (`VERIFIED`):** Voice OTP/2FA traffic to India is not permitted and is subject to blocking. *(Order-verification conversations are distinct from OTP, but short repetitive calls risk appearing similar.)*
3. **Short-Duration Call Blocking (`VERIFIED`):** High volumes of short-duration calls to India may trigger automated carrier blocks.
4. **Commercial Communication Consent (`VERIFIED`):** Unsolicited commercial communications (UCC) without recipient consent are regulated by **TRAI** and can cause carrier blocks or account termination.
5. **Geo Permissions (`VERIFIED`):** Destination countries must be explicitly enabled in Twilio Voice Geo Permissions (`Console → Voice → Settings → Geo Permissions`). VoxCommerce enforces an application-level `allowedCountries[]` allowlist per merchant as well.
6. **Trial Account & Promotional Credit Limits (`VERIFIED` / `UNVERIFIED`):**
   - Promotional credit approval is **not guaranteed** (`UNVERIFIED` for this account). **Credit does not override regulatory, Geo Permission, or trial restrictions.**
   - On Twilio **trial accounts**, outbound calls can only be placed to **Verified Caller IDs**, play a trial disclaimer message before connecting, and remain subject to destination Geo Permissions.
7. **Indicative Cost Comparison (`VERIFIED` ranges — verify exact account rates via Twilio Pricing API):**
   - Twilio ConversationRelay fee: **`~$0.07/min`** (billed separately from Voice minutes and LLM tokens).
   - Outbound Voice leg (US local): **`~$0.013–$0.014/min`**.
   - Outbound Voice leg (International → India mobile / landline): **`~$0.0496/min` (mobile)** / **`~$0.0699/min` (landline)**.
   - Partial minutes typically round up to the next full minute per leg.

### 4.2 Demo Configuration Options (Owner Decision Required — No Country Silently Selected)

| Option | Configuration | Pros | Cons / Risks |
| :--- | :--- | :--- | :--- |
| **Option 1: US/International Twilio Number → India `+91` Verified Demo Phone(s)** | International `from` number calling `+91` mobile(s) enabled in Geo Permissions | Real test on owner's Indian mobile; proves international calling works | Higher Voice cost (`~$0.05/min` + `$0.07/min` CR); trial disclaimer if on trial; carrier spam/short-call filtering risk |
| **Option 2: US Twilio Number → US `+1` Test Number** | US `from` → US `to` (e.g., judge/team US number) | Lowest cost (`~$0.014/min` + CR); avoids India carrier/TRAI quirks during judging | Harder if team only holds `+91` personal phones |
| **Option 3: Hybrid (Recommended for Hackathon Demo)** | **International Twilio `from` number** configured via `TWILIO_FROM_NUMBER` + merchant `allowedCountries[]`; **primary live video demo** calls owner's verified phone (whichever country owner confirms), **plus judge self-test option** (inbound hotline OR allowlisted outbound trigger) | Works reliably for both video demo and global judges; respects trial/budget limits | Slightly more config clarity needed in README/judge instructions |

### 4.3 Fallback Demo Strategy (If Outbound Calling to Target Country Is Blocked)
1. **Inbound Judge Hotline Mode:** Provide the same VoxCommerce Twilio number for inbound calls — dialing in looks up the judge's latest seeded demo order and runs the **exact same ConversationRelay + Gemini + Policy & Action Executor pipeline**.
2. **Pre-Recorded `< 3-min` End-to-End Video:** Mandatory Devpost artifact demonstrating a verified live PSTN call end-to-end.
3. **Interactive Transcript / Policy Replay in Dashboard (Read-Only Demo View):** Clearly labeled as *simulated/replayed* (never misrepresented as a live PSTN call!) so judges can inspect blocked prompt-injection audit records even without dialing.

### 4.4 Hackathon Demo vs Long-Term Regional SaaS Requirements
| Concern | Hackathon MVP | Long-Term Regional SaaS (India / Global) |
| :--- | :--- | :--- |
| Caller ID | International Twilio number (non-`+91` for India destinations) | Region-compliant local/registered telephony partners & approved sender IDs |
| Consent | Explicit demo opt-in checkbox on Demo Simulator + AI disclosure greeting | Auditable timestamped consent ledger, DND/opt-out registry scrubbing, regional TRAI/TCPA/GDPR compliance workflows |
| Short-call bursts | Single/low-volume demo calls + per-tenant daily cap | Paced dialing queues, retry spacing, carrier reputation monitoring, local fallback channels |

---

## 5. The 16 Required Architecture Capabilities

| # | Capability | Responsibility | Inputs → Outputs | Dependencies | Security Requirements | Interactions |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Merchant Onboarding & Tenant Isolation** | Provision merchant workspace, global user + `tenant_memberships`, policy config; derive `tenantId` server-side. | Signup/login/settings → `Merchant`, `User`, `TenantMembership`, session | MongoDB Atlas, Auth | Argon2/bcrypt, HTTP-only signed JWT/cookie, explicit membership check on every request | Gatekeeper for all API/WS/job flows |
| 2 | **Order Ingestion** | Accept orders via normalized adapter (Demo Simulator + optional Shopify webhook). | Webhook/simulator DTO → `Order`, `Customer` | Order Service, Adapters | Raw-body HMAC-SHA256 (Shopify, fail-closed), Zod, composite unique dedupe | Writes DB; triggers COD check |
| 3 | **COD Order Identification** | Classify `COD` vs `PREPAID` and verify eligibility against merchant policy & geo allowlist. | Normalized `Order` → `eligibleForCall` + `codAmount` | Order Service, MerchantPolicy | Explicit payment enum & `allowedCountries[]` check | Routes eligible COD orders to Scheduler via Outbox |
| 4 | **Outbound Call Scheduling** | Compute calling window & initial delay; persist `outbox_events` row atomically with `Order`. | Eligible `Order` + policy → `CALL_SCHEDULED` + `OutboxEvent` → QStash | Outbox Relay, QStash | Dedupe ID (`call:{orderId}:attempt:{n}`), hard daily call cap per tenant | Hands off to Twilio Call Lifecycle |
| 5 | **Twilio Call Lifecycle** | Initiate outbound call, enforce geo/opt-out guard, serve ConversationRelay TwiML, process `statusCallback`. | Job / callback → `Call` status updates | Twilio REST API, MongoDB | `X-Twilio-Signature` (fail-closed), E.164 check, max duration cap | Connects answered calls to WS Gateway; failures to Retry |
| 6 | **Real-Time Speech Interaction** | Handle ConversationRelay `wss://` (`setup`, `prompt`, `interrupt`, `dtmf`, `error`, `applicationReconnect`). | WS events ↔ `{ type: "text", token, last }` | Twilio CR, `ws`, CallSession | `X-Twilio-Signature` on WS handshake + short-lived signed `sessionToken` | Bridges Twilio STT/TTS ↔ Gemini Orchestrator |
| 7 | **Gemini Conversation Orchestration** | Maintain bounded turn context, run `generateContentStream` with `abortSignal`, enforce `generationId` / `turnSeq`. | Prompt + grounded snapshot → streamed reply / tool proposal | `@google/genai`, `GEMINI_MODEL` | Untrusted-data prompt separation, zero secrets, cooperative cancel + epoch gate | Emits proposals to Policy Executor; logs turns |
| 8 | **Structured AI Action Proposals** | Capture typed `functionCall` proposals with `generationId`, `turnSeq` & `proposalKey` (never executed directly). | Gemini `functionCall` → `action_proposals` doc (`PROPOSED`) | Gemini Tool Schemas, Zod | Excludes `tenantId`, `orderId`, `price`, `discount`, `quantity` from tool schema | Feeds Policy & Action Executor |
| 9 | **Deterministic Policy Validation** | Verify epoch freshness, schema, trusted session binding, allowlist, merchant policy, state, version & read-back confirmation. | `ActionProposal` + `SessionContext` → `ALLOW` / `DENY` / `REQUIRES_CONFIRMATION` / `REQUIRES_HUMAN` / `STALE_ABORTED` | Order State Machine, MerchantPolicy | Pure deterministic code (no LLM in approval loop!) | Routes approved actions to atomic tx; denials to Audit |
| 10 | **Authorized Business Action Execution** | Run **MongoDB ACID transaction** updating `Order` + `action_proposals` + `action_audit` + `outbox_events`. | Approved proposal → atomic commit | MongoDB Atlas (replica set) | Optimistic `order.version` check, `proposalKey` unique index | Outbox relays post-commit alerts/webhooks |
| 11 | **Transcript & Summary Persistence** | Persist `transcript_turns` incrementally; generate post-call summary & sentiment asynchronously via QStash job. | Turns → `conversations`, `transcript_turns`, summary | MongoDB, QStash, Gemini | Text-only MVP, `expiresAt` TTL, PII masking in logs | Powers Merchant Dashboard drawer |
| 12 | **Call Retry & Callback Management** | Classify `TRANSIENT` vs `PERMANENT` failures; schedule retries/callbacks within calling windows or escalate to `NEEDS_REVIEW`. | Call outcome / `REQUEST_CALLBACK` → `OutboxEvent` / `NEEDS_REVIEW` | Outbox, QStash, MerchantPolicy | Hard `maxAttempts` cap; immediate stop on opt-out/invalid/blocked number | Prevents runaway loops & wasted credits |
| 13 | **Merchant Notifications** | Alert merchants on outcomes, escalations & policy-blocked attempts; optional customer missed-call fallback. | Outbox events → `notifications` + optional Twilio Sandbox WA | Notification Adapters | Per-tenant config, masked recipient logs, retry cap | Visible in Dashboard inbox |
| 14 | **Dashboard & Analytics** | React SPA: KPIs, live order queue, transcript/summary/audit drawer, Exceptions queue, policy settings, Demo Simulator. | Tenant-scoped REST → UI | `apps/web`, REST API | Authenticated membership checks, XSS-safe text rendering | Primary demo stage & ops console |
| 15 | **Audit History** | Append-only record of **every** proposal outcome (`EXECUTED`, `BLOCKED_BY_POLICY`, `STALE_ABORTED`, `ESCALATED`, `FAILED`). | Atomic tx writes → `action_audit` | MongoDB (insert-only repo) | No update/delete API; see Section 7.3 for 4-tier claim precision | Proves governance & safety |
| 16 | **Observability & Monitoring** | `pino` JSON logs, correlation IDs, latency metrics, `/health` & `/ready`, outbox lag & DLQ visibility. | Requests, WS, jobs, tx errors → logs/metrics | `pino`, Render logs | Redacts phone numbers, tokens, auth headers & full request bodies | Supports debugging & load testing |

---

## 6. Voice Security, Reconnection & Gemini Concurrency Lifecycles

### 6.1 ConversationRelay WebSocket Security Protocol

1. **Exact `X-Twilio-Signature` Handshake Validation (`VERIFIED` requirement):**
   - Twilio sends `X-Twilio-Signature` on the initial HTTP upgrade request ([ConversationRelay Security](https://www.twilio.com/docs/voice/conversationrelay)).
   - Validate using `twilio.validateRequest(TWILIO_AUTH_TOKEN, signature, validationUrl, {})` before completing upgrade (`verifyClient` / upgrade handler).
   - **URL-Matching Nuance (MUST verify via live integration test):** Construct `validationUrl` from the exact canonical `<ConversationRelay url="...">` string (preserving host, path, trailing slash, and any query string). Test whether Twilio's signature validates against `wss://` or `https://` in the pinned `twilio` Node SDK version — **never silently disable validation if mismatched**; fail closed with HTTP `403`.
2. **Short-Lived Custom `sessionToken` (Passed via TwiML `<Parameter>`):**
   - Issued immediately when TwiML is generated for an authenticated Twilio `/webhooks/twilio/voice` call.
   - HS256-signed JWT (distinct `WS_SESSION_TOKEN_SECRET` from user auth secret!) containing:
     `iss: "voxcommerce-api"`, `aud: "voxcommerce-voice-ws"`, `sub: sessionId`, `jti: uniqueTokenId`, `callSid`, `tenantId`, `orderId`, `connectionScope: "conversationrelay"`, `exp: now + 15m` (bounded to max call duration + reconnect grace).
   - **Trusted Context Rule:** The WS server derives `tenantId`, `orderId`, `callId`, and `sessionId` **exclusively** from the verified `sessionToken` + MongoDB `calls` lookup — **never** from Gemini arguments, customer speech, or untrusted fields.
3. **Replay Prevention & Lifecycle Binding:**
   - Persist `wsSession` record on `calls`: `{ sessionId, tokenJti, initialConnectedAt, activeConnectionId, terminatedAt, reconnectCount }`.
   - **Initial connect (`connectionType: "initial"` or omitted):** Atomically reject if `terminatedAt != null` or `initialConnectedAt != null` (prevents replaying a captured initial setup frame!).
   - **Reconnect (`connectionType: "reconnect"`):** Permitted **only** when `applicationReconnect="true"` is enabled, `terminatedAt == null`, `setup.callSid === token.callSid`, `setup.sessionId === persistedSessionId`, and `reconnectAttempts <= MAX_RECONNECT_ATTEMPTS` (e.g., 5). Updates `activeConnectionId` atomically and closes any zombie previous socket.
   - **Termination & Invalidation:** When the call completes (`statusCallback` terminal state, explicit `{ type: "end" }`, max duration timeout, or unrecoverable close), set `terminatedAt = now` immediately — **any subsequent use of `sessionToken` is rejected**.
   - **Disconnect Cleanup:** Clear heartbeat timers, abort active `AbortController`, release in-memory `activeCalls` entry, flush final `transcript_turns` with idempotent sequence keys, and enqueue post-call summary via Outbox only if not already enqueued (`status` atomic guard).

### 6.2 Official ConversationRelay `reconnect` & `interrupt` Handling (`VERIFIED`)
- Enable **`applicationReconnect="true"`** on `<ConversationRelay>`. On transient WS drops (close codes `1001`, `1006`, `1011`, `1012`, `1013`, ping timeout), Twilio keeps the call live, buffers up to **500 inbound events / 10 seconds**, opens a fresh WS, sends `setup` with `connectionType: "reconnect"` + `reconnectAttempts`, and replays buffered events in order ([ConversationRelay Docs](https://www.twilio.com/docs/voice/conversationrelay)).
- **Session Recovery:** Active conversation state (`turnSeq`, `activeGenerationId`, `pendingConfirmation`, bounded recent transcript) is persisted to MongoDB on every turn commit so a reconnected socket (even on a replacement Render instance!) resumes cleanly without amnesia.
- **Interrupt Payload:** Twilio emits `{ type: "interrupt", utteranceUntilInterrupt, durationUntilInterruptMs }`. Record `wasInterrupted: true` on the interrupted agent turn and immediately advance the generation epoch.

### 6.3 Gemini Generation Concurrency, Cancellation & Safe Tool Execution

**Core Invariant:** *An interrupted, timed-out, or post-disconnect AI generation MUST NEVER execute a business action.*

| Mechanism | Design & Enforcement |
| :--- | :--- |
| **`turnSeq` (Monotonic per Call)** | Incremented on every accepted caller `prompt` or `interrupt`. Stored on `CallSession` in DB & memory. |
| **`generationId` (UUID per LLM Call)** | Bound to every Gemini stream call and every emitted `ActionProposal`. Only `activeGenerationId` is valid. |
| **`AbortController` (`abortSignal`)** | Passed into `@google/genai` `ai.models.generateContentStream({ model, contents, config: { abortSignal, tools } })`. Immediately aborted on `interrupt`, newer `prompt`, WS close, or turn timeout (`e.g., 4s` first-token / `10s` total). |
| **Stale Generation Rejection** | Before **sending any token** to Twilio **AND** before **executing any tool call**, verify: `(wsOpen && !terminated && gen.generationId === session.activeGenerationId && gen.turnSeq === session.turnSeq)`. Otherwise discard token and log tool proposal as `STALE_ABORTED` in `action_audit` (no mutation!). |
| **Tool-Call Cancellation** | If Gemini emits a `functionCall` chunk concurrently with or just after `interrupt` arrives, the epoch check inside the Policy & Action Executor deterministically rejects execution even if the HTTP stream could not be severed mid-flight. |
| **Delayed Tool Call After Disconnect** | Re-check `call.terminatedAt == null` inside the **MongoDB ACID transaction** right before mutating `Order` (with a small explicit grace rule *only* if executing a server-confirmed terminal action initiated before hangup — default: **deny**). |
| **Interruption During Confirmation** | Pending high-impact confirmation state (`pendingActionConfirmation: { actionType, payloadHash, promptTurnSeq }`) is **cleared immediately** if the caller interrupts or asks an unrelated question before affirming. Requires a fresh unambiguous confirmation turn. |
| **Duplicate Tool Proposals** | Compute deterministic `proposalKey = sha256(callId + ":" + turnSeq + ":" + actionType + ":" + canonicalPayload)`. Unique index on `action_proposals.proposalKey` prevents executing the same tool proposal twice. |
| **Timeouts, `429` & Fallback** | On Gemini timeout/`429`/`5xx`: abort stream, retry **at most once** if within latency budget (`< 1.5s`), otherwise speak canned polite fallback (*"Sorry, I'm having trouble confirming that right now. I'll have our team follow up shortly."*), transition order → `NEEDS_REVIEW`, and end cleanly. |

### 6.4 Verified Gemini SDK & Model Strategy (`VERIFIED` Dec 2026)
- **SDK:** Official unified TypeScript SDK **`@google/genai`** (`generateContentStream`, `config.tools.functionDeclarations`, `config.abortSignal`).
- **Model Selection:** Configure via required Zod-validated env var **`GEMINI_MODEL`** (never hardcoded!).
  - *Official docs status (Dec 2026):* `gemini-2.0-flash` shut down mid-2026; `gemini-2.5-flash-lite` is deprecated/sunsetting. Current documented stable Flash candidates include **`gemini-3.8-flash`**, **`gemini-3.6-flash`**, and lightweight **`gemini-3.1-flash-lite` / `gemini-3.5-flash-lite`**. Verify exact active model ID, latency, and quota inside your Google AI Studio project before locking `.env`.

```mermaid
sequenceDiagram
    participant C as Customer / Twilio CR
    participant WS as Voice WS Gateway
    participant AI as Gemini Stream (genId=G1, turn=3)
    participant PE as Policy & Action Executor (ACID Tx)

    C->>WS: prompt ("Cancel my order")
    WS->>WS: turnSeq=3, activeGenerationId=G1
    WS->>AI: generateContentStream(config.abortSignal)
    Note over C,WS: Caller interrupts mid-response!
    C->>WS: interrupt ("Wait no, keep it!")
    WS->>WS: abort(G1), turnSeq=4, clear pendingConfirmation
    AI-->>WS: Delayed functionCall(CANCEL_ORDER, genId=G1)
    WS->>PE: Evaluate proposal (genId=G1, turnSeq=3)
    PE->>PE: Epoch check FAILED (G1 != active, 3 != 4)
    PE-->>WS: STALE_ABORTED (logged to action_audit, Order untouched!)
```

---

## 7. Atomic Business Actions, Audit Consistency & Outbox Pattern

### 7.1 Guaranteed Consistency via MongoDB ACID Transactions + Transactional Outbox
- **Verified Atlas Support:** MongoDB Atlas Free (**M0**) clusters run as a **3-node replica set** and **fully support multi-document ACID transactions** ([Atlas Free/Shared Docs](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/)), subject to `100 ops/sec` throttling, `512 MB` storage, and a non-overridable **`60s` `transactionLifetimeLimitSeconds`**.
- Keep every transaction **short (`< 200ms`, 3–4 document writes max)** so it never hits the 60s timeout or starves M0 throughput.
- External network calls (QStash publish, Twilio API, outbound webhook) **NEVER run inside a MongoDB transaction**. They are written atomically to **`outbox_events`** inside the transaction and delivered afterward by the recoverable **Outbox Relay**.

### 7.2 9-Step Reliable Execution Lifecycle & Failure Handling

| Step | Action | On Failure |
| :-: | :--- | :--- |
| 1 | Receive AI `functionCall` proposal + `generationId` + `turnSeq`. | Reject malformed frame; log warning; no DB change. |
| 2 | Validate proposal payload with strict **Zod schema** (allowlisted tool names & fields only). | Persist `action_proposals` (`DENY`, `SCHEMA_INVALID`) + `action_audit` (`BLOCKED`); return safe refusal. |
| 3 | Bind trusted `tenantId`, `orderId`, `callId`, `sessionId` **server-side** (never from AI args). | Fail closed if session missing/terminated (`STALE_ABORTED`). |
| 4 | Evaluate **epoch freshness** (`generationId`/`turnSeq` active & call not terminated) + **merchant policy** (`allowedActions`, `modifiableFields`). | Record `STALE_ABORTED` or `BLOCKED_BY_POLICY` in `action_audit`; Order untouched. |
| 5 | **Start MongoDB ACID Tx:** Read live `Order` scoped by `{ _id: orderId, tenantId }`; verify allowed source `status` & `version`. | Conflict/invalid state → abort tx; record `INVALID_STATE` or retry once on transient `WriteConflict`. |
| 6 | Check **customer confirmation requirement** (e.g., `CANCEL_ORDER` requires `pendingActionConfirmation` match from prior turn). | Abort mutation; record `REQUIRES_CONFIRMATION`; instruct Gemini to read back & ask customer clearly. |
| 7 | Execute permitted **Order mutation** (`$inc: { version: 1 }`) inside same tx. | Any DB error aborts entire tx — **zero partial state**. |
| 8 | Insert **`action_proposals`** outcome + **`action_audit`** record (`EXECUTED`) inside same tx. | If audit write fails, **entire tx aborts** — impossible for Order mutation to commit without Audit! |
| 9 | Insert **`outbox_events`** record (`status: PENDING`) inside same tx → Commit → Outbox Relay publishes to QStash/webhook & marks `PUBLISHED`. | If process crashes after commit before QStash publish, Outbox Relay picks up `PENDING` rows on restart; if QStash delivers twice, `job_executions` deduplicates! |

### 7.3 Audit Terminology Precision (Do NOT Overclaim "Immutability")

| Tier | Control Level | VoxCommerce Status |
| :--- | :--- | :--- |
| **1. Append-only application behavior** | Repository exposes `insert` & `find` only; no update/delete routes or methods exist in app code. | **MVP (Must Have)** |
| **2. Database-enforced restrictions** | Dedicated DB user role granted only `insert` + `find` on `action_audit` (no `update`/`remove` privilege). | **Should Have / Production** |
| **3. Tamper-evident audit history** | SHA-256 hash chain (`prevRecordHash` → `recordHash`) per tenant enabling offline integrity verification. | **Future** |
| **4. Truly immutable storage** | External WORM storage (e.g., S3 Object Lock Compliance Mode / Legal Hold). | **Future (Enterprise Compliance)** |

> *Architecture Note:* `action_audit` in the MVP is accurately described as **append-only at the application layer** (and upgraded to DB-enforced insert-only privileges before production SaaS launch), **not** "truly immutable storage."

---

## 8. Data Architecture & Multi-Tenant Isolation

### 8.1 User Identity Model Evaluation (Recommended: **Option A**)

| Criterion | Option A: Global Users + `tenant_memberships` *(Recommended)* | Option B: Tenant-Scoped User Accounts |
| :--- | :--- | :--- |
| Multi-store owners / agencies | Single login switches cleanly between merchant workspaces | Requires duplicate accounts & emails per store |
| Uniqueness | `users.email` globally unique; `(userId, tenantId)` unique on `tenant_memberships` | `(tenantId, email)` unique; login form must ask for `tenantSlug` |
| Implementation effort | Minimal (+1 tiny collection) | Slightly simpler auth, clunkier UX |
| Role management | Per-tenant roles (`OWNER`/`OPERATOR`) live cleanly on membership | Tied to user row |

**Recommendation:** **Option A** — `users` (globally unique `email`) + `tenant_memberships` (`userId`, `tenantId`, `role`, `status`). Login returns active tenant (or tenant picker if `> 1` membership); every request verifies active membership and sets immutable `req.tenantContext = { tenantId, userId, role }`.

### 8.2 Tenant-Owned Collections, Derivation, Scoping & Unique Constraints

| Collection | How `tenantId` Is Derived | Scoping Rule (Reads & Writes) | Key Unique / Compound Indexes |
| :--- | :--- | :--- | :--- |
| `merchants` | Created at onboarding (`_id`) | Only queried by `req.tenantContext.tenantId` | `{ slug: 1 }` unique |
| `users` | Global identity (NOT tenant-scoped) | Profile reads by `userId`; merchant lists join via `tenant_memberships` | `{ email: 1 }` unique |
| `tenant_memberships` | Server-verified invite / signup | Always filter `{ userId, status: 'ACTIVE' }` or `{ tenantId }` | `{ userId: 1, tenantId: 1 }` unique |
| `api_keys` | Authenticated merchant admin | Lookup by SHA-256 `keyHash` → derives `tenantId` for API ingestion | `{ keyHash: 1 }` unique; `{ tenantId: 1, isActive: 1 }` |
| `customers` | From authenticated order source / `tenantContext` | Mandatory `{ tenantId }` on every query | `{ tenantId: 1, phoneE164: 1 }` unique |
| `orders` | From `api_keys`, Shopify shop mapping, or `tenantContext` | Mandatory `{ tenantId }`; cross-tenant returns `404` | `{ tenantId: 1, source: 1, externalOrderId: 1 }` unique; `{ tenantId: 1, status: 1, createdAt: -1 }` |
| `calls` | From parent `order.tenantId` / job lookup | Mandatory `{ tenantId }`; `twilioCallSid` unique globally for Twilio callback routing → loads `tenantId` from DB | `{ twilioCallSid: 1 }` unique sparse; `{ tenantId: 1, orderId: 1, attemptNumber: 1 }` unique |
| `conversations` | From verified `sessionToken` / `call.tenantId` | Mandatory `{ tenantId }` | `{ callId: 1 }` unique; `{ tenantId: 1, createdAt: -1 }`; TTL `expiresAt` |
| `transcript_turns` | From verified `sessionToken` / `call.tenantId` | Mandatory `{ tenantId }` | `{ conversationId: 1, sequence: 1 }` unique; TTL `expiresAt` |
| `action_proposals` | From trusted server WS session | Mandatory `{ tenantId }` | `{ proposalKey: 1 }` unique; `{ tenantId: 1, orderId: 1, createdAt: -1 }` |
| `action_audit` | From trusted server executor / `tenantContext` | Append-only insert + `{ tenantId }` read | `{ tenantId: 1, orderId: 1, createdAt: -1 }`; `{ tenantId: 1, result: 1, createdAt: -1 }` |
| `notifications` | From `outbox_events.tenantId` | Mandatory `{ tenantId }` | `{ tenantId: 1, status: 1, createdAt: -1 }` |
| `outbox_events` | Written inside domain ACID tx | Relay claims atomically (`status: PENDING` → `PUBLISHING`) | `{ status: 1, nextAttemptAt: 1 }`; `{ eventKey: 1 }` unique |
| `job_executions` | From verified QStash payload + DB entity lookup | Unique execution lock per `idempotencyKey` | `{ idempotencyKey: 1 }` unique; TTL `expiresAt` |

### 8.3 Context Propagation in Async Jobs & Webhooks
- **Background jobs (QStash):** Payload carries `{ tenantId, entityId, jobType, idempotencyKey }`. Handler **always verifies** that the loaded DB record's `tenantId === payload.tenantId` (never blindly trusting job payload alone!).
- **Shopify webhooks:** Derive `tenantId` from verified `X-Shopify-Shop-Domain` mapped to a single active `merchants.shopifyDomain` record (fail closed if unmapped).
- **Twilio webhooks & WS:** Derive `tenantId` from DB `calls` record matched by `CallSid` (HTTP) and cross-checked against signed `sessionToken` (WS).

### 8.4 Required Cross-Tenant Security Test Matrix
Before release/judging, automated integration tests must verify Tenant A **receives `404`/`403` and zero leaked rows** when attempting to read/mutate Tenant B's:
1. `orders` (list, detail, status filter, simulator)
2. `customers` (same `phoneE164` exists independently in Tenant A & B without collision)
3. `calls` (detail, trigger retry, Twilio callback mismatch)
4. `conversations` (list, summary fetch)
5. `transcript_turns` (detail fetch, deletion)
6. `action_proposals` (list, detail, cross-tenant `proposalKey` isolation)
7. `action_audit` (list, filter by `orderId`)
8. `api_keys` (Tenant A key cannot ingest into Tenant B; revoked key fails `401`)
9. `background jobs` (forged mismatched `{ tenantId, orderId }` in job handler fails closed & alerts)

---

## 9. Background Processing, QStash Reliability & Idempotency

*Verified against official Upstash QStash documentation ([upstash.com/docs/qstash](https://upstash.com/docs/qstash)).*

### 9.1 Verified QStash Platform Limits & Behavior
| Property | Verified Behavior / Limit | Architectural Consequence |
| :--- | :--- | :--- |
| **Delivery Guarantee** | **At-least-once delivery** — duplicates are possible. | Handlers MUST be execution-idempotent via DB. |
| **Retries & Backoff** | Automatic retries on non-`2xx` / timeout using **exponential backoff** (customizable); max retries vary by tier. | Permanent business errors return **`200 OK`** (after recording failure) to stop futile retries! |
| **Publish Deduplication** | `Upstash-Deduplication-Id` suppresses duplicate publishes within a **10-minute window** (`HTTP 202`). | **Publish dedupe ≠ execution idempotency!** Never rely on QStash alone to prevent duplicate calls/updates after 10 min. |
| **Dead-Letter Queue (DLQ)** | Exhausted retries move to DLQ (retained **3 days on Free tier**; manual retry/delete via Console or API). | Pair with `outbox_events` & stale-job sweep so DLQ drops never leave orders stuck silently. |
| **Message Size Limit** | **`1 MB` on Free tier** (returns `HTTP 412` if exceeded). | Pass only lightweight IDs (`tenantId`, `orderId`, `callId`, `idempotencyKey`) — never full transcripts! |
| **Max Delay Window** | Up to **7 days on Free tier** (up to **1 year** on Pay-As-You-Go). | Enforce max callback horizon `≤ 7 days` on Free tier (default 72h covers COD verification). |
| **Quota & Retry Billing** | Free tier: **`1,000 messages/day`** (soft limit; sustained overage → `429`). **Every delivery attempt (including retries) counts as 1 billed message.** | Hackathon math: 100 demo orders × ~4 jobs (`place-call`, `summary`, `notify`, `webhook`) × ~1.25 avg attempts = **~500 msgs/day** — safely within Free tier! |
| **Signature Verification** | `Upstash-Signature` JWT verified via `@upstash/qstash` `Receiver` against **raw request body string** with `QSTASH_CURRENT_SIGNING_KEY` & `QSTASH_NEXT_SIGNING_KEY`. | Mount `express.raw()` / capture `req.rawBody` on `/internal/jobs/*`; fail closed if invalid. |

### 9.2 Database-Backed Execution Idempotency (`job_executions`)
Every `/internal/jobs/*` handler runs:
1. Verify `Upstash-Signature` against `req.rawBody` (`401` if invalid).
2. Insert `{ idempotencyKey, tenantId, jobType, status: 'PROCESSING', lockedAt }` into **`job_executions`** (unique index on `idempotencyKey`).
3. If duplicate-key error (`11000`): inspect existing row — if `COMPLETED`, return `200 OK` immediately (no re-execution!); if `PROCESSING` and not stale, return `200 OK` (or `409` if retry needed).
4. Execute business logic (with entity ownership check `entity.tenantId === payload.tenantId` + atomic state transition).
5. Mark `job_executions.status = 'COMPLETED'`; return `200 OK`.

> **Adapter Preserved:** All scheduling calls go through `JobSchedulerAdapter` (`schedule`, `cancel`), allowing seamless swap to BullMQ + dedicated Redis if future SaaS volume exceeds QStash cost efficiency.

---

## 10. Privacy, AI Data Handling & Security Controls

> **Compliance Disclaimer:** The controls below are engineering privacy safeguards for the MVP. They **do not** constitute legal certification or formal compliance with TRAI, DPDP, TCPA, GDPR, or SOC 2.

| Area | MVP Control | Future Compliance Work |
| :--- | :--- | :--- |
| **AI Disclosure** | Mandatory opening greeting clearly identifies the caller as an automated AI assistant calling on behalf of `{businessName}` regarding order `{externalOrderId}`. | Regional regulatory phrasing packs & multi-language disclosures. |
| **Commercial Call Consent** | Demo Simulator requires explicit opt-in flag; customer `optedOut: true` blocks all outbound calls immediately. | Full consent-ledger audit, DND registry API integration, regional quiet-hours laws. |
| **Text-Only Transcripts vs Audio** | **Text transcripts only** for MVP (`record: false` on Twilio); zero call audio recording or audio storage. | Optional consent-gated audio recording with encrypted object storage. |
| **Retention & TTL** | Default **30-day TTL** (`expiresAt`) on `conversations` & `transcript_turns`; configurable per merchant (`7–90 days`). | Tiered archival policies & legal-hold overrides. |
| **Customer Data Deletion** | Merchant endpoint `DELETE /customers/:id/privacy-erase` scrubs PII (`name`, `phoneE164`, `address`, `transcript_turns`) and sets `erased: true`, leaving only non-PII operational totals/anonymized audit references. | Automated DSAR export/erasure workflow & downstream webhook propagation. |
| **PII Log Redaction** | `pino` redaction censors `authorization`, `cookie`, `phone`, `address`, `sessionToken`, `apiKey`, and raw webhook bodies. | Automated CI log-leak linting & SIEM integration. |
| **Gemini API Data Handling (`VERIFIED`)** | **Free tier** prompts may be reviewed/used by Google to improve products ([Gemini API Pricing/Terms](https://ai.google.dev/gemini-api/docs)). **MVP uses synthetic/demo order data only** — **do NOT send real customer PII** on a Free-tier Gemini key! | Link **paid billing tier (Tier 1+)** where prompt data is not used to train Google models, plus review Google Cloud/Vertex DPA if enterprise required. |
| **Merchant Access Control** | Transcripts & audit history accessible strictly to authenticated members of owning `tenantId` (`OWNER`/`OPERATOR`). | Fine-grained RBAC, SSO/MFA, audit-view logging. |

---

## 11. Deployment Reliability & Capacity Validation

*Verified against official Render docs ([WebSockets](https://render.com/docs/websocket) · [Free Tier](https://render.com/docs/free) · [Graceful Shutdown](https://render.com/docs/deploys)).*

### 11.1 Topology
- **`apps/web`:** Render Static Site (Free HTTPS CDN).
- **`apps/api`:** Render Web Service (**Starter, always-on `~$7/mo`**, 512 MB RAM, `< 1` CPU) serving REST API, Twilio ConversationRelay `wss://`, QStash `/internal/jobs/*`, and lightweight in-process Outbox Relay interval. *(No embedded ngrok/tunnel code in prod!)*
- **MongoDB Atlas (`Cluster0`):** TLS persistent storage + ACID transactions.
- **Upstash QStash:** HTTP scheduling, delays, retries & DLQ (no extra paid Render worker needed for MVP).

### 11.2 WebSocket Resilience, Heartbeat & Graceful Shutdown
- **Ping/Pong Heartbeat:** Server sends WS `ping` every `25s`; terminates connection if no `pong` received within `10s`, letting `applicationReconnect="true"` cleanly re-establish if the call is still active.
- **`SIGTERM` Handling (Render Verified):** Render sends **`SIGTERM`** with a **30-second default shutdown window** (extendable up to **300 seconds** in service settings). On `SIGTERM`:
  1. Mark `/ready` → `503` (stop accepting new traffic / jobs).
  2. Reject new initial WS connections with `1012 Service Restart`.
  3. Stop Outbox Relay timer cleanly.
  4. Persist active call states (`turnSeq`, `pendingConfirmation`, pending `transcript_turns`) to MongoDB and close sockets with code `1012` — triggering Twilio `applicationReconnect="true"` to move the live call onto the replacement instance!
  5. Exit `0` cleanly once active flushes finish (well inside the 30s default / configured grace window).
- **Health vs Readiness:**
  - `GET /health` (liveness): returns `200` if Node event loop is responsive.
  - `GET /ready` (readiness): returns `200` only when MongoDB is connected, required env vars validated, and not shutting down (`draining === false`).
- **Memory & CPU Hygiene:** Never hold full transcript archives in memory; stream Gemini tokens directly; bound per-call context window (`e.g., last 16 turns`); enforce HTTP request & WS frame size caps (`64 KB` max WS inbound JSON).

### 11.3 Capacity Validation (No Invented Concurrency Number)
**Do not assume a fixed concurrent-call ceiling for a 512 MB Starter instance.** Instead, establish actual capacity via a pre-demo load test measuring:
- **Test tool:** Synthetic WS client replaying realistic ConversationRelay `setup`/`prompt`/`interrupt` turns (mocked Gemini delay `600–1200ms` + real MongoDB Atlas M0).
- **Measurements required:** RSS memory per active WS session, event-loop lag (p95/p99), Atlas ops/sec headroom (vs **100 ops/sec M0 limit**!), end-to-end turn latency (target: **p95 `< 2.0s`** time-to-first-token back to Twilio), error rate (`0%` dropped audit writes).
- **Acceptance target (MVP):** Pass sustained simulated burst of **5× expected live demo concurrency** for 15 minutes with `< 70%` RAM, p95 event-loop lag `< 50ms`, and zero orphaned/unaudited mutations — upgrade Render instance or Atlas tier if measurements fall short.

---

## 12. Integration Boundaries

All external providers sit behind clean TypeScript adapter interfaces in `apps/api/src/adapters/`:
- `OrderIngestionAdapter`: Built-in Demo Store Simulator (Must Have) · Optional Shopify raw-body HMAC webhook (Should Have).
- `VoiceProviderAdapter`: Twilio Programmable Voice + ConversationRelay.
- `ConversationModelAdapter`: Google Gemini (`@google/genai`, configurable `GEMINI_MODEL`).
- `JobSchedulerAdapter`: Upstash QStash (replaceable with BullMQ/Redis without domain edits).
- `NotificationAdapter`: In-app notification feed + optional Twilio WhatsApp Sandbox.
- `FulfillmentEventAdapter`: Optional signed outbound webhook (`ORDER_CONFIRMED` / `READY_FOR_FULFILLMENT`).

---

## 13. MVP Scope & Action Allowlist

**Prioritized Core Flow:**  
`Order created → Eligibility checked → Call scheduled → Twilio call initiated → Customer speaks → Gemini understands → Action proposed → Backend validates → Authorized update executes → Audit persists → Merchant sees outcome.`

### Must Have
- Global users + `tenant_memberships` auth + `tenantId` scoping across all repositories.
- Built-in **Demo Store Simulator** (with explicit demo consent checkbox & COD/prepaid toggle).
- Order state machine, COD eligibility, geo allowlist & QStash scheduler (via Outbox + `job_executions`).
- **Twilio ConversationRelay (`wss://`)** with `X-Twilio-Signature`, `sessionToken`, replay checks, heartbeat, `applicationReconnect="true"`, `SIGTERM` drain.
- **Gemini Flash (`@google/genai`, `GEMINI_MODEL` env)** streaming turns, `generationId`/`turnSeq`/`abortSignal` cancellation, grounded order/FAQ Q&A.
- **Deterministic Policy & Action Executor** using **MongoDB ACID transaction** (`Order` + `action_proposals` + `action_audit` + `outbox_events`), confirmation read-back, visibly blocking unauthorized/injected requests.
- Text-only transcripts (`TTL 30d`), async post-call summary & sentiment, retry/callback/escalation to `NEEDS_REVIEW`.
- **React + Tailwind Merchant Dashboard:** KPIs, live order queue, transcript/summary/audit drawer, Exceptions tab, policy settings, Demo Simulator.
- Automated tests (cross-tenant matrix, atomic tx rollback, epoch/interruption cancellation, webhook signatures, idempotency), Render deploy, `< 3-min` video, judge instructions.

### Should Have (Only After Core Flow Works End-to-End)
- Optional Shopify dev store raw-body HMAC webhook adapter.
- Twilio WhatsApp Sandbox missed-call fallback (`YES`/`NO` closing loop).
- Inbound Judge Hotline mode (calls latest seeded demo order if outbound blocked).
- DB-enforced insert-only MongoDB role for `action_audit`.
- Signed outbound fulfillment webhook test inspector in dashboard.

### Future (Post-Hackathon SaaS)
- Public Shopify App Store OAuth, billing & multi-store sync.
- Multi-language auto-detection, regional compliant telephony partners, full TRAI/TCPA/DPDP/GDPR consent-ledger workflows.
- Hash-chained tamper-evident audit / WORM archival storage.
- Dedicated horizontally scaled WS gateway, Redis/BullMQ high-throughput option, paid Gemini DPA / Vertex AI.

### Initial Action Allowlist
| Action | Allowed Params (NO `tenantId`/`orderId`/`price`/`qty`) | Policy Level | Guards |
| :--- | :--- | :--- | :--- |
| `CONFIRM_ORDER` | `{ customerQuote }` | Auto-permitted | `CALL_IN_PROGRESS` + active epoch + atomic tx |
| `CANCEL_ORDER` | `{ reasonCategory, customerQuote }` | Auto-permitted **after read-back** | Server `pendingActionConfirmation` match required |
| `REQUEST_CALLBACK` | `{ requestedTimeIso, reason }` | Auto-permitted | Within calling window & `≤ 7d` QStash Free delay |
| `ADD_DELIVERY_NOTE` | `{ note (≤160 chars) }` | Auto-permitted | Sanitized text; no price/item change |
| `UPDATE_LANDMARK` | `{ landmark (≤160 chars) }` | **Merchant-configurable** | Disabled unless enabled in `MerchantPolicy` |
| `UPDATE_DELIVERY_ADDRESS` | `{ line1?, city?, postalCode? }` | **Human approval required** | Creates `MODIFICATION_REQUESTED` → `NEEDS_REVIEW` |
| `ESCALATE_TO_HUMAN` | `{ reason, urgency }` | Auto-permitted | Transitions → `NEEDS_REVIEW` + merchant alert |
| *Price / Discount / Qty / Payment* | *(Absent from schema)* | **HARD DENY** | Logged as `BLOCKED_BY_POLICY` in `action_audit` |

---

## 14. Risks, Constraints & Open Product Decisions

### Open Product-Owner Decisions (Required Before Development Roadmap)
1. **Calling Country & Caller ID Strategy (Section 4.2):** Option 1 (intl → `+91`), Option 2 (US → US), or Option 3 (Hybrid + inbound hotline fallback)?
2. **Twilio Account Tier & Promo Credit Status:** Confirmed paid/credit-approved, or trial (verified IDs + disclaimer)?
3. **Demo Language & Vertical Persona:** English-only MVP + which D2C vertical for seeded Demo Store FAQ/orders?
4. **Gemini Billing Tier & Verified `GEMINI_MODEL`:** Free tier (synthetic demo data ONLY) vs paid Tier 1+, and confirm active model ID available in AI Studio.
5. **QStash Confirmation (`ADR-005`):** Approve Upstash QStash (Free 1,000 msgs/day, 7-day delay) vs Upstash Redis Fixed plan + BullMQ?
6. **Action Whitelist & Calling Defaults:** Approve Section 13 allowlist, calling hours, retry cap (default 2–3), and instant-call demo toggle.
7. **Privacy Defaults:** Confirm text-only transcripts, 30-day default TTL, and opening AI disclosure wording.
8. **Shopify Scope:** Confirm Demo Simulator as Must Have and Shopify webhook as Should Have.
9. **Render Paid Starter (`~$7/mo`):** Confirm budget for always-on Starter instance during testing & judging week.

---

## 15. Supporting ADRs & Official Documentation Sources

### ADRs (All Status: `Proposed`)
- [ADR-001: Twilio ConversationRelay as Primary Voice Layer](docs/architecture/decisions/ADR-001-twilio-conversationrelay.md)
- [ADR-002: Gemini Orchestration, Concurrency Cancellation & Action Boundary](docs/architecture/decisions/ADR-002-gemini-orchestration-and-action-boundary.md)
- [ADR-003: TypeScript Modular Monolith Backend Architecture](docs/architecture/decisions/ADR-003-backend-and-modular-monolith.md)
- [ADR-004: MongoDB Atlas Multi-Tenant Data Model, Transactions & Audit](docs/architecture/decisions/ADR-004-mongodb-atlas-tenant-scoped-data-model.md)
- [ADR-005: Background Processing — Upstash QStash vs BullMQ on Redis](docs/architecture/decisions/ADR-005-background-processing-qstash-vs-bullmq.md)
- [ADR-006: Render Always-On Deployment & WebSocket Reliability](docs/architecture/decisions/ADR-006-render-deployment-topology.md)

### Official Sources Verified
- Twilio ConversationRelay: https://www.twilio.com/docs/voice/conversationrelay
- Twilio India Voice Guidelines: https://www.twilio.com/en-us/guidelines/in/voice
- Twilio Voice Pricing: https://www.twilio.com/en-us/voice/pricing
- Twilio Hackathon Overview & Rules: https://twilio.devpost.com/ · https://twilio.devpost.com/rules
- Google Gemini API (`@google/genai`, models, streaming, billing/data terms): https://ai.google.dev/gemini-api/docs
- MongoDB Atlas (M0 replica set, ACID transactions & limits): https://www.mongodb.com/docs/atlas/
- Upstash QStash (retries, 10-min dedupe, DLQ, 1 MB, 7-day delay, quotas, signature verification): https://upstash.com/docs/qstash
- Render WebSockets & Graceful Shutdown (`SIGTERM`): https://render.com/docs/websocket · https://render.com/docs/deploys · https://render.com/docs/free
