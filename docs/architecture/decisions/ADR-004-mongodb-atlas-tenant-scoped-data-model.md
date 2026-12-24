# ADR-004: MongoDB Atlas Multi-Tenant Data Model, Transactions & Audit

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.2)
- **Context:** A MongoDB Atlas cluster (`Cluster0`) is provisioned privately (connectivity & exact tier still unverified). VoxCommerce requires strict multi-tenant data isolation, **atomic consistency between business mutations and audit records**, recoverable downstream event publishing, and privacy retention TTLs.

## Alternatives Considered
1. **MongoDB Atlas (`Cluster0`) with non-transactional sequential writes:** Rejected — crashes between `Order.update` and `action_audit.insert` leave silent unaudited mutations.
2. **PostgreSQL with RLS:** Stronger DB-level tenant isolation and relational joins, but requires provisioning a new DB and adding ORM migration overhead during a tight hackathon timeline.
3. **MongoDB Atlas with Multi-Document ACID Transactions + Transactional Outbox + Composite Tenant Indexes *(Proposed)*:** Guarantees Order + Proposal + Audit + Outbox atomicity on existing Atlas replica set.

## Decision
- **Multi-Tenancy:** Single database with mandatory indexed `tenantId: ObjectId` on all tenant-owned collections (`customers`, `orders`, `calls`, `conversations`, `transcript_turns`, `action_proposals`, `action_audit`, `notifications`, `outbox_events`, `job_executions`, `api_keys`). Composite unique order index: `(tenantId, source, externalOrderId)`.
- **Customer Phone Uniqueness, Erasure & Migration (Partial Unique Index):** Standard unique `{ tenantId, phoneE164 }` collides (`E11000`) when erasing a second customer in the same tenant if `phoneE164` is set to `"[ERASED]"` or `null`. Use a **partial unique index**:
  - Keys: `{ tenantId: 1, phoneE164: 1 }`, `unique: true`
  - `partialFilterExpression: { erased: false, phoneE164: { $type: "string" } }` *(MongoDB rejects `$ne` in partial filter expressions)*
  - **Active-customer invariant:** `erased` is a **required Boolean** (`false` for active customers, `true` for erased tombstones).
  - **Erasure (idempotent):** `$set: { name: "[ERASED]", address: null, optedOut: true, erased: true, erasedAt }` and **`$unset: { phoneE164: "" }`** (never `null` or `"[ERASED]"`). Repeated erasure returns `200 OK` and **preserves original `erasedAt`**. Tombstone `_id` remains intact for non-PII `orders`/`calls`/`action_audit` references.
  - **Query coverage & call guard:** Active customer lookups MUST include `{ tenantId, erased: false, phoneE164: { $type: "string", $eq: phone } }` and be verified with `explain("executionStats")` to confirm `IXSCAN` partial-index usage and tombstone exclusion. Pre-dial guards reject `erased: true` or `optedOut: true`.
  - **Migration prerequisite & `IndexOptionsConflict` rule (no migration has run — no app code exists yet):** MongoDB rejects creating a second index with the same key pattern `{ tenantId: 1, phoneE164: 1 }` under a different name or conflicting options (**Error Code 85 `IndexOptionsConflict`**). Any environment with pre-existing customer records MUST use a **controlled write-freeze window**: (1) set `PRIVACY_ERASURE_ENABLED=false` (never run erasure under old full unique index), (2) freeze customer writes (`503`), (3) record actual legacy index name via `getIndexes()`, (4) backfill missing `erased` → `false`, (5) detect/resolve duplicate active `(tenantId, phoneE164)`, (6) drop legacy full unique index, (7) create partial unique index, (8) verify `getIndexes()` + `explain("executionStats")` `IXSCAN`, (9) lift write-freeze then set `PRIVACY_ERASURE_ENABLED=true`. Never recreate a full unique index after multiple erased tombstones exist (full rollback steps in `VOXCOMMERCE_ARCHITECTURE.md` §8.2.1).
  - *(Future tests required upon implementation: multi-erasure in one tenant, active duplicate rejection, cross-tenant phone coexistence, erased-lookup/call exclusion, repeat-erasure preserving `erasedAt`, fresh order with previously erased phone, and `explain()` index-selection check.)*
- **Identity Model (Option A):** Globally unique `users.email` + `tenant_memberships` unique on `(userId, tenantId)` with per-tenant roles (`OWNER`/`OPERATOR`).
- **Atomic Action + Audit + Outbox (and Post-Abort Denial Rule):**
  - On **executed (`ALLOW`)**: update `Order` (`$inc: { version: 1 }`), `action_proposals`, `action_audit` (`EXECUTED`), and `outbox_events` (`PENDING`) inside a **single short MongoDB ACID transaction (`< 200ms`)**. External calls never run inside transactions.
  - On **rejected / invalid / stale / unconfirmed**: **remember an aborted transaction rolls back all writes inside it.** Always abort any mutation transaction **first**, then persist denial/stale/confirmation-needed outcomes to `action_proposals` + `action_audit` in a **separate committed write/tx** (with zero `Order` mutation).
  - Deduplicate proposals via `proposalKey = sha256(tenantId:callId:turnSeq:actionType:canonicalPayload)` unique index.
- **Required `tenantId` on Infrastructure Tables:** `outbox_events` and `job_executions` carry **required `tenantId`** and contain **IDs only** (zero customer PII).
- **Audit Claim Precision & Erasure:** MVP `action_audit` is **append-only at the application layer** (insert + find repo methods only). DB-enforced insert-only user roles (`Should Have`), hash-chained tamper-evidence (`Future`), and WORM storage (`Future`) are distinct tiers. Privacy erasure scrubs PII fields inside snapshots/quotes/notes/summaries while preserving anonymized operational metrics.
- **Retention & TTL Alignment (matches `VOXCOMMERCE_ARCHITECTURE.md` §10.1):**
  - `conversations` & `transcript_turns`: **30d TTL from call end** (`expiresAt`, configurable 7–90d).
  - `notifications`: **30–90d TTL from creation** (`expiresAt`).
  - `outbox_events`: **7–14d TTL *after `PUBLISHED`*** (partial index — never expire `PENDING`/`FAILED`!).
  - `job_executions`: **14–30d TTL from creation** (exceeds QStash Free 7d delay + 3d DLQ = 10d!).
- **DB Unavailability Audit Limitation:** Committed Order mutations guarantee atomic `action_audit` writes. If MongoDB itself is unreachable, business audit writes **cannot commit** — only operational logs (`pino` / Render log stream) record the failure; alerting handles reconciliation.

## Trade-offs
- **Pros:** Zero orphaned mutations or silent audit gaps; works on Atlas M0 (3-node replica set); native TTL deletion; zero extra DB provisioning.
- **Cons:** Atlas M0 enforces `100 ops/sec`, `512 MB` storage, `500` connections, and non-overridable `60s` `transactionLifetimeLimitSeconds`. No DB-level RLS — requires strict typed repository helpers + 9-resource cross-tenant test suite.

## Official Evidence
- MongoDB Atlas Free (M0) replica set supports multi-document ACID transactions with listed limits: https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/ · https://www.mongodb.com/docs/atlas/
- MongoDB Partial Indexes (`partialFilterExpression` operators, `$ne` disallowed, query coverage rule) & `createIndexes` (`IndexOptionsConflict` Code 85): https://www.mongodb.com/docs/manual/core/index-partial/ · https://www.mongodb.com/docs/manual/reference/command/createIndexes/

## Risks & Uncertainties
- Exact cluster tier (`M0` vs paid) and IP allowlist for Render egress are unverified.
- High transaction contention under bursts could hit M0 `100 ops/sec` throttle (verified via load test).

## Reconsideration Conditions
- Upgrade off M0 if load test approaches `100 ops/sec` or `512 MB` storage.
- Revisit PostgreSQL with RLS or database-per-tenant if enterprise compliance requires physical/engine-level tenant isolation.
