Subject: Offline catalog test result
Created: 2026-11-30T13:46:46
Updated: 2026-11-30T13:46:46
---
## 2026-11-30 result
- Test file tests/test_offline_rest_catalog.py committed in skills branch codex/dev064-full-catalog at c26f4bacb91c646606d99bd750b34aa9bc59f482. SHA-256 098a39b14aee05a2b6bcffff1e2ba1f3bebf586b19ca95fe2f0ebe8c1d929856; verified on disk.
- New assertions compare all 425 identities with an independent documentation oracle, traverse registered dependencies and page hashes, and prove missing-symbol and stale-page controls fail. Compound forward references, Literal values, late numbered guides, duplicate headings, missing-guide fallback, fresh output, review reset and deterministic output are covered.
- Offline catalog, source acceptance, skill preservation, repository hygiene and SDK fixture suites: 550 passed, exit 0. Full renderer run under coverage: 93 percent of 467 statements. Compile, Ruff and staged diff check: exit 0. Tests use local files and synthetic SDK transport; no public connections.
- Full 425-operation scratch regeneration repeated with identical 4,373-file digest 10986ecbe4a248a1879c3a082a5187872ff9fbcda2d811b95aa4e4208c322c5d. This is structural evidence; independent model meaning and domain example acceptance remain separate.
- Measured minimum 0.15 hour UNITTEST work within 11:28-11:46 UTC interval; earlier historical work excluded. Approved handoff and SA-DES-014 consulted through the document index.
