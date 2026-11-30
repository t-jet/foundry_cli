---
id: BUG-SUB-046
type: bug_subtask
title: Four branch and security pages retain stale audit review and URL bindings
status: New
created: 2026-11-30
updated: 2026-11-30
priority: Medium
assignee: qa-engineer
reporter: qa-engineer
---

# BUG-SUB-046: Four branch and security pages retain stale audit review and URL bindings

## Description

# Four stale branch and security audit rows

## Severity and affected version
Medium. Skills candidate 2fe1438b1ed6d089133bb83f6e435560d667dd57 (parent a5a5d4b), inspected 2026-11-30. Static audit defect; no runtime error.

## Reproduction
From the pinned skills worktree run `python -B -m pytest -p no:cacheprovider tests/test_offline_topic_acceptance.py::test_offline_knowledge_audit_tracks_current_local_pages tests/test_offline_topic_acceptance.py::test_all_public_url_contexts_have_nonblocking_local_disposition -q`. Independently compare `maintainer/offline-knowledge-audit.json` file rows and URL occurrences with actual `.agents/skills/pal-found-dev/references` pages.

## Expected and actual
DEV-STORY-061 audit must bind current independently reviewed bytes and every optional URL at its actual line. Instead: `branching/global.md` audit SHA 3854b2efbb6f7972059018c5e0aa819156579fdefc48f1f822dd103e4317130f/89 lines vs page ae9bbd587af190e87296c10b0e6f4bcfa6d9062c4a9d3b44e957b86640b51ce3/92, URLs 88-89 vs 91-92; `branching/integrations.md` audit SHA 65854e4e747403cc56833fb6d80e5aee80ffd0d0f17c789166e0e272ac19bead/71 vs page 8a3ec628ddb87bd21f49461c827817cc926677125df43e9111d259a18b344bdb/133, old URL rows 67-71 vs actual 128-133, with new Developer Console URL at 131 absent from audit; `security/compute-branches.md` audit SHA dff393c7a4cb504c4e5bd0c66ecf818ea9083f8ccc43c04aa29a6414f9c16ee4/72 vs page d641d92f628e89ebdd05ee89f670d9759569591b79751c8a29557805def4fb68/79, URLs 70-72 vs 77-79; `security/platform.md` audit SHA 68990679bdfb8d29d4582c003699da9f2ca26a33f29f26b56e6c05a8cb84b02b/70 vs page 453453ee49b8dd176f9e9eec6b4e32c1a549515abdaf685041721cc240d6d1e7/74, URL 70 vs 74. Prior PASS must not be carried to changed bytes without independent review.

## Acceptance criteria
- [ ] Reconcile all four file rows, all moved URL rows, and newly added Developer Console URL; retain review history.
- [ ] Independently review changed pages before asserting current PASS.
- [ ] Both focused audit tests pass at corrected pinned candidate, without altering guide meaning.

## References
DEV-STORY-061 audit owner, TESTEXEC-061 primary test execution, TESTEXEC-072 integrated gate. BUG-SUB-044 is limited to contexts.md and does not cover these four rows.

## Acceptance Criteria

- [ ] TODO: Define acceptance criteria

## Related Documentation

TODO: Add links to related documentation

## Notes

TODO: Add any additional notes
