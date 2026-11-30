Subject: Architect findings corrected; focused regression
Created: 2026-11-30T11:13:58
Updated: 2026-11-30T11:13:58
---
## 2026-11-30 correction
QUESTION-212 Architect comment 20261130-111034 required the procedure to prepare/sync the branch SDK, preview and verify, conditionally rebase and retest, review approvals, merge, then inspect production. Reordered those steps and changed unsupported-resource recovery to assess actual supported handling and dependencies, without prescribing a separate release. Existing candidate edits and unrelated work were preserved.

Candidate base 83440babd4e2393ea574103596d56d243c2ce1a5; isolated worktree .ept/tmp/bugsub038_osdk_reconcile. Immutable local Git blobs: guide ae76f717db6f1018b23079734ef0daf9eb5c6371, test c362df24db71830cc24c05e53d0e39ecdf980ebc. Raw SHA-256: guide c1370326d75c528b8d716a78d6b947effc81bf1e573ae9046577a49dbdcf38c3; test bf3cd40da702c950fa8b9f74bdd43b5c135f28140288151a6e0f259b688aaE95. Blobs are not a committed or integrated candidate.

Added sequence and unsupported-resource assertions; new targeted test on prior candidate failed exit 1 because explicit merge step was absent. After correction, python -B -m pytest -p no:cacheprovider tests/test_branch_security_examples.py tests/test_foundry_development_skill.py tests/test_offline_development_routing.py -q: 36 passed, exit 0; existing requests dependency and pytest-asyncio fixture-scope warnings were not suppressed. git diff --check exit 0. Static/fixture checks do not prove source fidelity or QA acceptance. Documentation-only correction adds no network calls, credentials, permissions or production code.

QUESTION-212 closed after parent restoration; independent review of new blobs, approved QA cases and separate QA retest remain required. Vendor revision and 2026-10-06 source/platform version remain unknown; SDK version does not prove them. No live reader, tenant operation, host setting change, source disclosure or push.
