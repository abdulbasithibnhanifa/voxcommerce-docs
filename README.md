# VoxCommerce Documentation

Documentation-only repository for **VoxCommerce** — an independent, multi-tenant B2B SaaS **AI Voice Commerce Verification & Action Engine** built for the **Twilio Voice AI Hackathon — Track 1: *The Voice AI Agent***.

> **Scope Policy:** This repository contains **project documentation only**. It must never contain application source code, `node_modules`, build outputs, binaries, runtime data, `.env` files, credentials, API keys, tokens, passwords, or private customer information.

## Repositories

- **Main Application Repository (Canonical Source):** https://github.com/abdulbasithibnhanifa/voxcommerce
- **Documentation-Only Mirror (This Repository):** https://github.com/abdulbasithibnhanifa/voxcommerce-docs

## Documentation Inventory

### Architecture
- [`VOXCOMMERCE_ARCHITECTURE.md`](VOXCOMMERCE_ARCHITECTURE.md) — Foundational system architecture (v1.1.0, `Proposed`)

### Architecture Decision Records (ADRs)
- [ADR-001: Twilio ConversationRelay as Primary Voice Layer](docs/architecture/decisions/ADR-001-twilio-conversationrelay.md) (`Proposed`)
- [ADR-002: Gemini Orchestration, Concurrency Cancellation & Action Boundary](docs/architecture/decisions/ADR-002-gemini-orchestration-and-action-boundary.md) (`Proposed`)
- [ADR-003: TypeScript Modular Monolith Backend Architecture](docs/architecture/decisions/ADR-003-backend-and-modular-monolith.md) (`Proposed`)
- [ADR-004: MongoDB Atlas Multi-Tenant Data Model, Transactions & Audit](docs/architecture/decisions/ADR-004-mongodb-atlas-tenant-scoped-data-model.md) (`Proposed`)
- [ADR-005: Background Processing — Upstash QStash vs BullMQ on Redis](docs/architecture/decisions/ADR-005-background-processing-qstash-vs-bullmq.md) (`Proposed`)
- [ADR-006: Render Always-On Deployment & WebSocket Reliability](docs/architecture/decisions/ADR-006-render-deployment-topology.md) (`Proposed`)

### Planned Documents (Not Yet Created in Main Repository)
- `VOXCOMMERCE_DEVELOPMENT_PLAN.md`
- `VOXCOMMERCE_AGENT_GUIDELINES.md`
- `VOXCOMMERCE_FEATURE_LIST.md`
- `security-checklist.md`

## Documentation Authority & Synchronization

- **Canonical Source of Truth:** `abdulbasithibnhanifa/voxcommerce` (main application repository).
- **Path Convention:** Identical relative paths are preserved between both repositories so every internal link remains valid without rewriting and drift can be checked via SHA-256 hashes.

### Checking for Drift (Read-Only)

Run from the sibling `VoxCommerce/` directory:

```powershell
$files = @(
  "VOXCOMMERCE_ARCHITECTURE.md",
  "docs\architecture\decisions\ADR-001-twilio-conversationrelay.md",
  "docs\architecture\decisions\ADR-002-gemini-orchestration-and-action-boundary.md",
  "docs\architecture\decisions\ADR-003-backend-and-modular-monolith.md",
  "docs\architecture\decisions\ADR-004-mongodb-atlas-tenant-scoped-data-model.md",
  "docs\architecture\decisions\ADR-005-background-processing-qstash-vs-bullmq.md",
  "docs\architecture\decisions\ADR-006-render-deployment-topology.md",
  "LICENSE"
)
foreach ($f in $files) {
  $hA = (Get-FileHash ".\$f" -Algorithm SHA256).Hash
  $hB = (Get-FileHash "..\voxcommerce-docs\$f" -Algorithm SHA256).Hash
  if ($hA -eq $hB) { Write-Host "OK     $f" } else { Write-Host "DRIFT  $f" }
}
```

### Safe Sync Workflow

1. Make canonical documentation edits in `abdulbasithibnhanifa/voxcommerce` first (or if drafted here, port and review them into `VoxCommerce` before treating them as final).
2. Run `git status` in both repos to avoid overwriting uncommitted work.
3. Compare diffs (`git diff --no-index ..\voxcommerce-docs\<file> .\$file`) before copying.
4. Copy only approved, secret-free documentation files. Never copy `.env*`, credentials, source code, or unrelated/private files.
5. Re-run the SHA-256 drift check so every mirrored file prints `OK`.
6. Review and commit/push explicitly when approved.

## License

MIT — see [`LICENSE`](LICENSE).
