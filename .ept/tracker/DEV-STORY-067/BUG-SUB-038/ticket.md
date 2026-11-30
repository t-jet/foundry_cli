---
id: BUG-SUB-038
type: bug_subtask
title: Branching integration guide incorrectly excludes supported OSDK workflow
status: Closed
created: 2026-11-30
updated: 2026-11-30
priority: High
assignee: python-developer
reporter: qa-engineer
time_spent_hours: 0.65
---

# BUG-SUB-038: Branching integration guide incorrectly excludes supported OSDK workflow

## Description

## Severity and affected version
High: essential offline branching guidance excludes a documented supported path; candidate commit 83440babd4e2393ea574103596d56d243c2ce1a5. This is a static source-fidelity defect against current public documentation, not a confirmed historical-version or live-tenant defect.

## Reproduction
1. Read the candidate Git object with git -C .ept/tmp/feature015_branch_security_067 --no-pager show 83440babd4e2393ea574103596d56d243c2ce1a5:.agents/skills/pal-found-dev/references/branching/integrations.md.
2. Compare Concept and lifecycle, Worked example and Failures and recovery with https://www.palantir.com/docs/foundry/developer-console/branching-integration, sections Capabilities, Limitations, Prerequisites and Update resources and generate an SDK, observed 2026-11-30.

## Expected
DEV-STORY-067 requires independent source-fidelity review, accurate supported integration boundaries and local essential knowledge. The public page describes branch-generated SDKs for supported TypeScript/npm applications using Vite 6, 7 or 8 with prerequisites, and states existing SDKs may be reused for unchanged definitions. Production deployment must be evaluated separately.

## Actual
The committed guide says Generated external OSDKs are not themselves branchable and directs an external React application and old-schema OSDK to an independent release path without identifying the supported branch integration. This excludes the documented compatible branch SDK path. Static inspection only; no process exit code or runtime error applies.

## Evidence and gate
Architect QUESTION-211 comment 20261130-105414-@architect independently identifies the same conflict. TESTCASE-072 reconciliation; related execution ticket TESTEXEC-072 remains Open, with no formal reader or fixture run. Official pages were observed but not preserved as immutable snapshots and their platform revision and 2026-10-06 content are unknown. Developer and Architect must reconcile version and integration scope, add source-backed local guidance and regression coverage; QA must independently verify a new candidate before closure.

## Acceptance Criteria

- [ ] TODO: Define acceptance criteria

## Related Documentation

TODO: Add links to related documentation

## Notes

TODO: Add any additional notes
