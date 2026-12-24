# ADR-005: Background Processing — Upstash QStash vs BullMQ on Redis

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.1)
- **Context:** VoxCommerce needs delayed outbound call scheduling, retries, customer-requested callbacks, post-call summaries, and notifications. An Upstash Redis instance (`voxcommerce-redis`) exists privately (plan tier unverified).

## Critical Distinction: Publish Deduplication ≠ Execution Idempotency & REST ≠ TCP/TLS
1. **BullMQ & Upstash Redis:** BullMQ **cannot** use Upstash's HTTP REST API (`@upstash/redis`); it requires TCP/TLS (`ioredis` with `tls: {}`, `maxRetriesPerRequest: null`, and `noeviction`). Continuous BullMQ Lua polling burns PAYG/Free command quotas rapidly — Upstash advises a Fixed plan if running BullMQ.
2. **QStash Delivery Semantics:** QStash provides **at-least-once delivery** (duplicates possible). `Upstash-Deduplication-Id` only suppresses duplicate publishes inside a **10-minute window** (`HTTP 202`) — it does **not** guarantee once-only execution across retries or delayed callbacks.

## Verified QStash Limits & Quota Check
| Feature | Verified Official Behavior |
| :--- | :--- |
| **Retries & Backoff** | Automatic on non-`2xx`/timeout with exponential backoff (customizable); max retries depend on plan. **Every attempt counts as 1 billed message.** |
| **Dead-Letter Queue** | Retained **3 days on Free tier**; manual retry/delete via Console/API. |
| **Message Size Limit** | **`1 MB` on Free tier** (`HTTP 412` if exceeded). |
| **Delay Window** | Up to **7 days on Free tier** (`1 year` on Pay-As-You-Go). |
| **Daily Quota** | **`1,000 messages/day` soft limit** on Free tier (sustained overage → `429`). |
| **Hackathon Volume Fit** | ~100 demo orders/day × ~4 jobs × ~1.25 avg attempts ≈ **500 msgs/day** (fits Free tier comfortably!). |
| **Signature Auth** | `Upstash-Signature` JWT verified via `@upstash/qstash` `Receiver` against **raw request body string** (`QSTASH_CURRENT_SIGNING_KEY` + `QSTASH_NEXT_SIGNING_KEY`). |

## Decision
**Propose Upstash QStash** behind **`JobSchedulerAdapter`** for MVP, paired with:
- **Transactional Outbox (`outbox_events`)** so DB commits never lose scheduled jobs if publishing fails.
- **Database-backed `job_executions` table** (unique `idempotencyKey`) so duplicate QStash deliveries never trigger duplicate calls, summaries, or notifications.
- Lightweight ID-only job payloads (`< 1 KB`).
- Callback horizon capped `≤ 7 days` on Free tier (72h default).
- Permanent failures return `200 OK` after recording terminal failure (`NEEDS_REVIEW`) to prevent wasting retry quota.
- Keep `voxcommerce-redis` reserved for optional low-volume REST caching / rate-limiting (never idle BullMQ polling) unless owner confirms a Fixed Redis plan.

## Trade-offs
- **Pros:** Zero idle polling costs, zero extra paid Render background worker, cryptographic raw-body webhook auth, clean DLQ & retry primitives.
- **Cons:** Local dev requires QStash dev server or tunnel; 7-day max delay and 3-day DLQ retention on Free tier; retry attempts count toward daily message quota.

## Official Evidence
- Upstash QStash docs (retries, dedupe 10-min window, DLQ, 1 MB, delays, quotas, `Upstash-Signature`): https://upstash.com/docs/qstash
- Upstash Redis / BullMQ compatibility notes: https://upstash.com/docs/redis · https://docs.bullmq.io/guide/going-to-production

## Reconsideration Conditions
- Swap `JobSchedulerAdapter` to **BullMQ on dedicated Redis / Upstash Fixed plan** if message volume outgrows QStash pricing, scheduling delays exceed 7 days without PAYG, or complex job-dependency DAGs become necessary.
