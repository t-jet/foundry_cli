Subject: Open readiness: reproduction and plan
Created: 2026-11-30T09:27:54
Updated: 2026-11-30T09:27:54
---
## 2026-11-30 readiness and fix plan
- Consulted document index, BA-DES-015 T35/J10 and SA-DES-014 verification-and-delivery G1/G2/G7/G8. Parent DEV-STORY-068 is in QA; TESTEXEC-073 is in progress. Existing BUG-SUB-036 architect review is scoped to content at 65a18d25, not this metadata correction.
- Reproduce: on Windows_NT, Python pytest 8.3.5, run from clean skills worktree at 2d65c9c: python -m pytest -p no:cacheprovider --tb=short -q tests/test_development_author_evidence.py::test_authored_topics_have_current_guides_and_source_attribution tests/test_offline_topic_acceptance.py::test_offline_knowledge_audit_tracks_current_local_pages tests/test_offline_topic_acceptance.py::test_all_public_url_contexts_have_nonblocking_local_disposition. Expected three passes; actual exit 1, 3 failed in 0.50s.
- Reproduction log: T35 expected ledger 10d343b940761a4a89090deb13e5912075a621eb73f04ec5ed93230d60d9586b vs page 7ff357b8f7c47c2e1d9f366be1621fbc490d8ec363e54298d70c415ecebb394e; operations.md ledger dfed3a68a35f3d476a7f408594d7b777326a60aec76f3ad5e62237ebac0d7a78 vs page 0c5f03d15430150e9e3fea85bf2dc9456280ac6609d153eade7c2d60ae7db561; monitoring.md:74 stale URL context.
- Candidate 25e90edf4544c68d276f00dff5de839c80fb8bad is a child of 2d65c9c; identical command in clean candidate worktree exits 0: 3 passed in 1.02s. Both runs emitted RequestsDependencyWarning and PytestDeprecationWarning; no warnings suppressed.
- Original CI job https://github.com/t-jet/pal_found_cli_skills/actions/runs/46302108564/job/141469128676 confirms Ubuntu run validation failure on 2d65c9c; GitHub log download returned HTTP 403, so local reproduction log above is the accessible log, not a copy of CI output.
- Plan: validate metadata and review provenance at exact candidate; request independent review and delivery-owner CI coordination; keep prior dispositions and history. No push, merge, or shared infrastructure changes. Treat local results as distinct from CI, and wait for reviewed corrected integration SHA and successful CI before closure.
