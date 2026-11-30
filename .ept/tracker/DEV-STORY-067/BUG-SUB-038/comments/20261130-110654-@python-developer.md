Subject: Candidate correction, checks and independent review
Created: 2026-11-30T11:06:54
Updated: 2026-11-30T11:06:54
---
## 2026-11-30 correction
Isolated skills worktree .ept/tmp/bugsub038_osdk_reconcile is based on 83440babd4e2393ea574103596d56d243c2ce1a5; only owned branching/integrations.md and tests/test_branch_security_examples.py changed. Original shared candidate remains clean. Guide now distinguishes compatible TypeScript/npm/Vite branch generation, unchanged-SDK reuse, unsupported and embedded applications, branch identity, action indexing, rebase and production deployment. Current public source observed 2026-11-30; vendor page revision and historical 2026-10-06 content unknown.

Independent Architect static review requested changes: rebase order, dependency-file publication for preview, cross-branch restrictions, and named plugin/dependency/local branch configuration. All four corrected; added focused order and content checks. Guide blob 0e5d12baf7277a016210aa242e2dfe3854f2ebd1; test blob a378942605675387a67260b343bbcb16b9136b88. Re-review pending; first review does not approve corrected candidate.

Regression: new focused test failed on original blanket exclusion (exit 1). After correction, python -m pytest tests/test_branch_security_examples.py tests/test_foundry_development_skill.py tests/test_offline_development_routing.py -q: 35 passed, exit 0. Existing environment emitted requests dependency and pytest-asyncio fixture-scope warnings; not suppressed. Diff check exit 0. Checks are static/fixture and routing evidence, not source acceptance or a tenant test. No formal readers, host settings, tenant operations, or pushes.

Security self-review: documentation and local read-only text assertions only; no secrets, added network calls, authorization changes or production code. Guidance warns incorrect branch setup can direct actions to main; actual permissions and deployment remain enrollment-specific. QA retest and source/version gate remain pending.
