---
id: BUG-SUB-040
type: bug_subtask
title: Ontologies skill omits live enrollment and admin boundary
status: Closed
created: 2026-11-30
updated: 2026-11-30
priority: Medium
assignee: python-developer
reporter: qa-engineer
time_spent_hours: 0.1
---

# BUG-SUB-040: Ontologies skill omits live enrollment and admin boundary

## Description

## Defect
Severity: Medium. Affected candidate: a5a5d4bd0f990095e5b8aad639cd9590e1d13e26; pal-found-ontologies/SKILL.md SHA-256 215232788ee3e8cea8553101c966464ea7af9342adbcb55b2f92943da18be6f3.

## Reproduce
1. Open .agents/skills/pal-found-ontologies/SKILL.md at the candidate revision.
2. Read Capability and source, Usage, Parameters and JSON, then follow the action apply example.
3. Search that standalone skill and its linked local pages for explicit local fixture, authorized live enrollment, and administrator provisioning boundaries.

## Expected
DEV-STORY-061 acceptance requires the owning standalone skill to declare preprovisioned artifacts and authorized enrollment boundaries. BA-DES-015 section 3.1 and SA-DES-014 verification-and-delivery section 3.1 require explicit local, enrollment, and admin distinctions before any write. Source: https://www.palantir.com/docs/foundry/api/ontologies-v2-resources/actions/apply-action describes OAuth scopes and live effects.

## Actual
The skill describes action execution and a runnable write command but does not say the command requires a connected authorized Foundry enrollment or distinguish local mock/fixture checks from live changes and administrator prerequisites. No runtime command was executed; this is a source-reviewed guidance gap, not a live failure. Test execution reference: TESTEXEC-061 comment 20261130-143518-@qa-engineer. Exit code: not applicable to static page review.


## Acceptance Criteria

- [ ] TODO: Define acceptance criteria

## Related Documentation

TODO: Add links to related documentation

## Notes

TODO: Add any additional notes
