Subject: 2026-11-30 root cause and repair plan
Created: 2026-11-30T14:41:33
Updated: 2026-11-30T14:41:33
---
## Root cause and plan

- Pinned SDK 1.101.0 OntologyTransactionClient exposes post_edits only. The 67-command CLI has no transaction-state read. Current page tells readers to inspect nonexistent state after timeout. Static review only; no timeout log or exit code exists.
- Expected: bounded readback or unresolved outcome. Actual: impossible instruction.
- State unresolved outcome, forbid blind replay, and require authorized operator reconciliation using available object reads or transaction records outside this CLI. Preserve operation record.
