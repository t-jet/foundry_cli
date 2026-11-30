---
id: BUG-SUB-039
type: bug_subtask
title: Branch security guide omits legacy Ontology editor enforcement exception
status: Closed
created: 2026-11-30
updated: 2026-11-30
priority: Medium
assignee: python-developer
reporter: qa-engineer
time_spent_hours: 0.35
---

# BUG-SUB-039: Branch security guide omits legacy Ontology editor enforcement exception

## Description

## Severity and affected version
Medium: offline authorization guidance universalizes editor enforcement across resource models and may misdiagnose legacy branch behavior. Candidate commit 83440babd4e2393ea574103596d56d243c2ce1a5; static current-source comparison only.

## Reproduction
1. Read git -C .ept/tmp/feature015_branch_security_067 --no-pager show 83440babd4e2393ea574103596d56d243c2ce1a5:.agents/skills/pal-found-dev/references/security/compute-branches.md, Procedure step 4, and the same commit at .agents/skills/pal-found-dev/references/branching/global.md, Prerequisites.
2. Compare https://www.palantir.com/docs/foundry/global-branching/branch-security, Roles and Merge permissions, observed 2026-11-30.

## Expected
DEV-STORY-067 covers current and legacy resource permissions. Owner role does not grant resource edit rights; the guide must identify the documented legacy non-project Ontology exception to editor enforcement and the required approval from an editor, while retaining normal resource-policy checks.

## Actual
The guide says to verify each author has resource edit access, and global guidance says resource editors author changes, with no identified legacy exception. This represents a universal prerequisite for the covered context even though the source documents an enforcement exception. It is not evidence that an unprivileged user should be granted access or a tenant was tested; no runtime exit code applies.

## Evidence and gate
QUESTION-211 architect comment 20261130-105414-@architect flags the exact resource-model boundary. Related TESTCASE-072 and TESTEXEC-072; no formal readers or fixtures executed. Public page snapshot and historical version remain unverified. Developer and Architect should reconcile scope and update local guidance and regression coverage, then QA independently retests.

## Acceptance Criteria

- [ ] TODO: Define acceptance criteria

## Related Documentation

TODO: Add links to related documentation

## Notes

TODO: Add any additional notes
