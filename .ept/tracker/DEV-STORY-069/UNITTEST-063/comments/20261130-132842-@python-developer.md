Subject: Offline unit test plan
Created: 2026-11-30T13:28:42
Updated: 2026-11-30T13:28:42
---
## 2026-11-30 plan
- Pin SDK 1.101.0 source and test exact 425 operation identity equality against an independent documentation oracle.
- Assert corrected transitive closure against separately parsed source definitions, including compound forward references; inject missing symbols and changed source to prove failures.
- Verify deterministic regeneration in isolated temporary copies while preserving authored domain pages and review state in the working candidate.
- Exercise representative sync, async, raw, streaming, authentication and timeout paths with synthetic transport only.
- Compile and run scoped gates; record exact results, hashes and limits. Approved design: FEATURE-015-rest-authoring-contract.md and SA-DES-014 rest-and-sources.md.
