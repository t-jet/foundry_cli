Subject: Ontologies repair and verification
Created: 2026-11-30T14:43:13
Updated: 2026-11-30T14:43:13
---
## Fix and evidence

- Root cause: standalone entry page omitted live access boundary. Commit e317fee90a335af5dde202957ff862e001e80b33 adds local fixture, authorized enrollment, preprovisioned types, and admin prerequisites. New SHA-256: 25f4bcdc797ce5ac622c104e5b63a91f8bfa694c8cb27d708360f21861b118c5.
- Regression: 67 operation headings, zero broken local links; git diff --check passed. Pinned SDK 1.101.0 and current Palantir Apply Action docs checked. No live tenant run. Security review: no credential, policy bypass, or executable change added.
- Shared tests: 11 passed, 1 failed in untouched pal-found-dev/references/branching/integrations.md due forbidden install prose. Request independent Tech Lead review and QA exact-hash retest before closure.
