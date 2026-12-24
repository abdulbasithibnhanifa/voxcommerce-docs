# ADR-004: MongoDB Atlas Multi-Tenant Data Model, Transactions & Audit

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.1)
- **Context:** A MongoDB Atlas cluster (`Cluster0`) is provisioned privately (connectivity & exact tier still unverified). VoxCommerce requires strict multi-tenant data isolation, **atomic consistency between business mutations and audit records**, recoverable downstream event publishing, and privacy retention TTLs.

## Alternatives Considered
1. **MongoDB Atlas (`Cluster0`) with non-transactional sequential writes:** Rejected — crashes between `Order.update` and `action_audit.insert` leave silent unaudited mutations.
2. **PostgreSQL with RLS:** Stronger DB-level tenant isolation and relational joins, but requires provisioning a new DB and adding ORM migration overhead during a tight hackathon timeline.
3. **MongoDB Atlas with Multi-Document ACID Transactions + Transactional Outbox + Composite Tenant Indexes *(Proposed)*:** Guarantees Order + Proposal + Audit + Outbox atomicity on existing Atlas replica set.

## Decision
- **Multi-Tenancy:** Single database with mandatory indexed `tenantId: ObjectId` on all tenant-owned collections (`customers`, `orders`, `calls`, `conversations`, `transcript_turns`, `action_proposals`, `action_audit`, `notifications`, `outbox_events`, `job_executions`, `api_keys`). Composite unique indexes (`(tenantId, source, externalOrderId)`, `(tenantId, phoneE164)`).
- **Identity Model (Option A):** Globally unique `users.email` + `tenant_memberships` unique on `(userId, tenantId)` with per-tenant roles (`OWNER`/`OPERATOR`).
- **Atomic Action + Audit + Outbox:** Execute `Order` update (`$inc: { version: 1 }`), `action_proposals` status, `action_audit` insert, and `outbox_events` (`PENDING`) insert inside a **single short MongoDB ACID transaction (`< 200ms`)**. External calls (QStash, Twilio, webhooks) never run inside transactions; a recoverable Outbox Relay delivers `PENDING` rows post-commit.
- **Audit Claim Precision:** MVP `action_audit` is **append-only at the application layer** (insert + find repo methods only). DB-enforced insert-only user roles (`Should Have`), hash-chained tamper-evidence (`Future`), and WORM storage (`Future`) are explicitly distinct tiers.
- **Retention:** TTL indexes (`expiresAt`) on `conversations`, `transcript_turns`, and `job_executions` (default 30d transcripts).

## Trade-offs
- **Pros:** Zero orphaned mutations or silent audit gaps; works on Atlas M0 (3-node replica set); native TTL deletion; zero extra DB provisioning.
- **Cons:** Atlas M0 enforces `100 ops/sec`, `512 MB` storage, `500` connections, and non-overridable `60s` `transactionLifetimeLimitSeconds`. No DB-level RLS — requires strict typed repository helpers + 9-resource cross-tenant test suite.

## Official Evidence
- MongoDB Atlas Free (M0) replica set supports multi-document ACID transactions with listed limits: https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/ · https://www.mongodb.com/docs/atlas/

## Risks & Uncertainties
- Exact cluster tier (`M0` vs paid) and IP allowlist for Render egress are unverified.
- High transaction contention under bursts could hit M0 `100 ops/sec` throttle (verified via load test).

## Reconsideration Conditions
- Upgrade off M0 if load test approaches `100 ops/sec` or `512 MB` storage.
- Revisit PostgreSQL with RLS or database-per-tenant if enterprise compliance requires physical/engine-level tenant isolation.
