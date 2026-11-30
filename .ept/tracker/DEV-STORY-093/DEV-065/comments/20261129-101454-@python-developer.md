Subject: Historical formal domain adapter committed
Created: 2026-11-29T10:14:54
Updated: 2026-11-29T10:14:54
---
## Change
- Commit a76bb8e on codex/feature015-dev065-formal-adapter, based on skills integration a21a3be, adds tests/fixtures/offline/rest-acceptance/formal_domains.py and partitions.json and updates test_offline_rest_acceptance.py plus test_offline_rest_acceptance_guards.py. Files verified in isolated worktree .ept/tmp/dev065_formal_adapter_work.
- Gate checks eight accepted formal reports against exact approved partition IDs, report hashes, 6,316 PASS rows, source identity, independent QA roles, case provenance and 337 current behavior/example blobs. It reports 261 accepted operations and 164 pending, with no all-425 claim. New accepted rows fail closed until report mapping is updated and reviewed.
## Verification
- Frozen SDK 1.101.0 overlay: 25 targeted tests passed in 34.83 seconds. Python compile, Ruff and git diff --check passed. Direct adapter run verified eight reports and 337 candidate blobs. Unit guards reject duplicate operation rows and wrong report path.
- OWASP review: evidence files are local Git blobs; subprocess arguments use fixed lists without a shell; no network or credentials; hashes and paths are checked before acceptance.
- QA-owned prompts.json and expected.json were untouched. DEV-065 stays In Progress until remaining 164 formal operation reports, model closure, examples and J11-J14 reader acceptance are complete.
