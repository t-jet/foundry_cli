Subject: Ontology example test revision
Created: 2026-11-29T15:33:45
Updated: 2026-11-29T15:33:45
---
## Test evidence
- Commit `5b33261` replaces earlier `1380605` checkpoint; source branch `codex/feature015-ontology-064`.
- `pytest tests/test_ontology_decision_examples.py -q`: 10 passed. Includes pure Python Function example extracted from T15 and executed without Foundry decorator/runtime. Existing model/action/query fixture scripts pass.
- Tests cover synthetic local decisions only. Published runtime and source-version acceptance await independent review. UNITTEST remains In Progress pending complete DoD.
