Subject: Compute fixture network-isolation gate
Created: 2026-11-29T15:32:02
Updated: 2026-11-29T15:32:02
---
## Evidence
- Exact skills base a21a3be; branch codex/feature015-compute-071; commit 5b308bf adds tests/test_offline_compute_fixture.py.
- Test executes existing verify_fixture.py while denying socket connections and requests dispatch. It checks calculation, invalid input, required bindings/branch fallback, record and byte budgets, partial write timeout and elapsed budget through existing fixture assertions.
- Focused pytest: 1 passed, exit 0. Coverage over Compute example tree: 87% total; bindings 86%, logic 100%, pipeline 87%. app.py is an enrollment SDK worker entrypoint and remains unexecuted in local synthetic test.
- No external connection was made. Fixture output states no Foundry deployment tested.
- No deliverable/index change; scope is a committed test file.
