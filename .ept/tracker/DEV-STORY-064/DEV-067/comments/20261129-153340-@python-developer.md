Subject: Ontology source and runnable checks
Created: 2026-11-29T15:33:40
Updated: 2026-11-29T15:33:40
---
## Verification
- Branch `codex/feature015-ontology-064` at `5b33261`, based on integration `a21a3be`. Six Ontology leaves and three local fixtures remain unchanged.
- Compared T15 runtime guidance with official TypeScript v1, TypeScript v2, Python Function, and Python Ontology edit sources linked in `functions.md`. Decorator/export paths, branch/version warning, and Action persistence boundary match those sources.
- Added 10 local tests for object/link identity, interface mappings, Action validation and recovery, and executable pure Python Function example. `pytest tests/test_ontology_decision_examples.py -q`: 10 passed. Existing model/action/query fixtures passed.
- This is synthetic source/example verification. No tenant execution, J4/J5 independent review, or published Function runtime result claimed. DEV remains In Progress for full DoD and CODEREVIEW-067.
