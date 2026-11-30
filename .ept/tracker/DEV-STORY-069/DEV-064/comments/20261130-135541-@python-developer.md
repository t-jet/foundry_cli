Subject: Literal collision correction and scoped review response
Created: 2026-11-30T13:55:41
Updated: 2026-11-30T13:55:41
---
## 2026-11-30 correction
- Tech Lead review on CODEREVIEW-064 identified that the first string pass counted a Literal value as a model dependency when its text matched another symbol. Added a non-self collision regression: it failed before the fix and passed after. The parser now skips Literal subtrees in both string passes while retaining compound forward-reference extraction.
- Skills branch codex/dev064-full-catalog, follow-up commit 14e371d3df4fc38aa58622a224a33cb54be10cb5 after c26f4ba. Modified scripts/offline_rest_catalog.py and tests/test_offline_rest_catalog.py; created/deleted none in this follow-up. Files verified on disk; SHA-256 generator d50ad301362d657d8f5075d289001e6535738843699b3b559d9b290b2e155bb4, test 77a6c3417fba6aa740127cde933b8719d5436dd73d1573102e3d25cde3b68c1d. Isolated worktree clean.
- Pinned SDK 1.101.0 source extraction: 425 operations, 3,251 reachable symbols including core. Full scratch rerender: 4,373-file digest 10986ecbe4a248a1879c3a082a5187872ff9fbcda2d811b95aa4e4208c322c5d, identical to prior two runs. Offline catalog/source/preservation/SDK fixture gates: 550 passed, exit 0; py_compile, Ruff and staged diff check exit 0. No public connection or credential used.
- Reviewer also found 164 behavior links without the exact method heading. These require domain author and QA work; this parser correction does not establish full reader semantics. DEV-064 remains In Progress and CODEREVIEW-064 remains Blocked under LINK-01679. No documentation deliverable changed. Measured additional minimum 0.05 hour from this follow-up; cumulative reported DEV time 0.20 hour, excluding unmeasured history.
