Subject: Transaction timeout repair and verification
Created: 2026-11-30T14:43:14
Updated: 2026-11-30T14:43:14
---
## Fix and evidence

- Root cause: guidance presumed a transaction-state read absent from pinned SDK 1.101.0 OntologyTransactionClient and CLI. Commit e317fee90a335af5dde202957ff862e001e80b33 marks timeout unresolved, disallows blind replay, and directs authorized operator reconciliation. New SHA-256: 3575be9bf487036256d357baad9a30e7d00728d4b49c7d366cb74d11d1f56573.
- Regression: 67 ontology operation headings, zero broken local links; git diff --check passed. No timeout or tenant operation executed. Security review: no credential, policy bypass, or executable change added.
- Shared tests: 11 passed, 1 failed in untouched pal-found-dev/references/branching/integrations.md due forbidden install prose. Request independent Tech Lead review and QA exact-hash retest before closure.
