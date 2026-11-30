Subject: Correction and focused regression ready for QA
Created: 2026-11-30T12:55:03
Updated: 2026-11-30T12:55:03
---
## 2026-11-30 implementation
Commit 8b97ad04081e666589969b062b2f07b62c6cfe67, parent 83440bab, updates global.md (blob ccbe4c9a54d40c3017798b8e5677d8af063f8fcd) and compute-branches.md (blob 2e190e6490ed5faedffe01965049ec0714a54252). Both now distinguish normal resource edit permissions from the legacy non-project Ontology branch editor-enforcement exception, and require editor approval before merge. Other resource policies remain. Focused regression in tests/test_branch_security_examples.py blob 38ff8ecccb91a6def48a3d88710d0e375d7609a2.

python -B -m pytest -p no:cacheprovider tests/test_branch_security_examples.py tests/test_foundry_development_skill.py tests/test_offline_development_routing.py -q: 38 passed, exit 0. git diff --check: exit 0; worktree clean. Existing requests dependency and pytest-asyncio fixture-scope warnings were not suppressed. No network, tenant or privileged operation was executed by tests. OWASP self-review: documentation and static tests add no credentials, access bypass or runtime code; exception explicitly preserves approval and other policy checks. Only three guides and one test changed, so CLI identity pages and their previously verified 351 identities are untouched. Current source observation cannot prove historical platform revision. QA must verify candidate independently before closure.
