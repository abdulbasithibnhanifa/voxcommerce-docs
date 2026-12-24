# ADR-003: TypeScript Modular Monolith Backend Architecture

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.1)
- **Context:** VoxCommerce must reach a reliable, secure, tested, hosted MVP within ~32 days while preserving clean module boundaries that can evolve into a multi-tenant B2B SaaS.

## Alternatives Considered
1. **Microservices:** Excessive networking, tracing, deployment, and latency overhead for a hackathon MVP.
2. **Untyped JS Express Server:** Faster initial typing, high risk of silent schema drift across AI/webhook/DB/UI boundaries.
3. **TypeScript Modular Monolith (`apps/api` + `apps/web` + `packages/contracts`) *(Proposed)*:** Single backend deployable with strict domain boundaries (`auth`, `merchants`, `orders`, `calls`, `voice`, `ai`, `policy`, `notifications`, `audit`, `analytics`), adapter interfaces, and shared Zod contracts.

## Decision
Build `apps/api` (Node.js + TypeScript + Express + `ws`), `apps/web` (React + Vite + TypeScript + Tailwind CSS), and `packages/contracts` (shared Zod DTOs/enums). Adopt **Global Users + `tenant_memberships` (Option A)** so multi-store operators share one login identity cleanly. Keep all external services behind small adapter interfaces (`OrderIngestionAdapter`, `VoiceProviderAdapter`, `ConversationModelAdapter`, `JobSchedulerAdapter`, `NotificationAdapter`, `FulfillmentEventAdapter`).

## Trade-offs
- **Pros:** Strong compile-time + runtime boundary safety; lowest operational complexity; simple local dev & testing; clean extraction path for `voice` or `ai` services later.
- **Cons:** REST API, `ws` voice connections, and lightweight Outbox Relay share one Node process during MVP.

## Official Evidence
- ConversationRelay uses lightweight JSON text frames (no audio transcoding), keeping single-process Node.js event-loop load low: https://www.twilio.com/docs/voice/conversationrelay
- Render WebSockets & graceful `SIGTERM` support single-service API + WS deployment: https://render.com/docs/websocket

## Risks & Uncertainties
- Synchronous CPU-heavy work could stall active WS turn delivery (mitigated by async summary offload, streaming, and event-loop lag monitoring during load tests).

## Reconsideration Conditions
- Extract Voice WS Gateway into a separate service when load testing shows sustained concurrent call demand exceeding single-instance headroom or zero-downtime call draining requires independent deployment cadences.
