# ADR-002: Gemini Orchestration, Concurrency Cancellation & Action Boundary

- **Status:** Proposed (Awaiting Product-Owner Approval)
- **Date:** 2026-12-24 (Revised v1.2)
- **Context:** VoxCommerce requires low-latency multi-turn conversation, grounded order/FAQ Q&A, safe interruption handling, and structured action proposals — without allowing stale, interrupted, or prompt-injected model outputs to execute unauthorized business mutations.

## Alternatives Considered
1. **Deterministic Keyword Tree (No LLM):** Zero hallucination, but cannot handle natural phrasing, Q&A, or modifications.
2. **Direct LLM-to-DB Tool Execution:** Unacceptable security risk (prompt injection, stale execution, cross-tenant tampering).
3. **Unified `@google/genai` Streaming + Generation-Epoch Cancellation + Deterministic Policy & Action Executor *(Proposed)*:** Best balance of natural UX, latency, safety, and auditability.

## Decision
- **SDK & API:** Use official **`@google/genai`** calling `ai.models.generateContentStream` with `config.tools.functionDeclarations`. Note: `config.abortSignal` support depends on the installed `@google/genai` minor version (`googleapis/js-genai`) — verify with a unit test during scaffold and treat **server-side generation-epoch gating as the authoritative safeguard**.
- **Model Selection:** Never hardcode deprecated models (`gemini-2.0-flash` shut down mid-2026; `gemini-2.5-flash-lite` deprecated/sunsetting). Configure **`GEMINI_MODEL`** via fail-closed Zod env var. **Keep four categories distinct:** (1) documented Gemini Developer API models (verify exact active Flash ID at https://ai.google.dev/gemini-api/docs/models before locking `.env`), (2) Antigravity coding-agent models (unrelated — never use as runtime `GEMINI_MODEL`), (3) account-specific model access (`UNKNOWN` until tested with owner's key), and (4) preview/restricted tiers (avoid for live demo).
- **Concurrency & Cancellation Protocol:**
  - Track monotonic `turnSeq` and UUID `generationId` per call.
  - Abort active `AbortController` (`config.abortSignal` if supported by pinned SDK) on `interrupt`, newer `prompt`, WS close, or latency timeout.
  - Deterministically check `(wsOpen && !terminated && genId === activeGenerationId && turnSeq === currentTurnSeq)` **before streaming tokens AND before executing any tool call**; stale tool calls are recorded as `STALE_ABORTED` in `action_audit` and never mutate `Order`.
  - Clear pending high-impact confirmation state (`pendingActionConfirmation`) on any customer interruption.
  - Deduplicate repeated tool proposals via unique `proposalKey = sha256(tenantId:callId:turnSeq:actionType:canonicalPayload)`.
- **Security Boundary:** Exclude `tenantId`, `orderId`, `price`, `discount`, and `quantity` from tool declarations; all mutations go through the deterministic Policy & Action Executor (ADR-004).
- **Data Handling:** Use **synthetic/demo data only** if running on Gemini Free tier (prompts may be used to improve Google products); upgrade to paid Tier 1+ before handling real customer PII.

## Trade-offs
- **Pros:** Guarantees interrupted/delayed LLM calls cannot mutate orders; clean model portability; clear audit evidence of `BLOCKED_BY_POLICY` and `STALE_ABORTED`.
- **Cons:** Slight state-bookkeeping overhead per turn; requires verifying exact active Flash model ID, RPM/TPM limits, and billing tier in AI Studio.

## Official Evidence
- Gemini API docs (`@google/genai`, streaming, function calling, models, rate limits, billing/data terms): https://ai.google.dev/gemini-api/docs

## Risks & Uncertainties
- Model ID availability/latency varies by account tier and region.
- Free-tier `429` rate limits during rapid testing (mitigated by 1 fast retry + safe fallback to `NEEDS_REVIEW`).
- Cooperative HTTP stream abort cannot guarantee zero in-flight bytes — hence server-side epoch gating is mandatory.

## Reconsideration Conditions
- Upgrade immediately to paid Tier 1+ or Vertex AI for real customer PII / stricter DPAs.
- Add fallback provider behind `ConversationModelAdapter` if Gemini latency or uptime misses load-test targets.
