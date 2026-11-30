---
id: BUG-SUB-042
type: bug_subtask
title: Media Sets, Streams, and Widgets skill entry pages omit execution boundary
status: Closed
created: 2026-11-30
updated: 2026-11-30
priority: Medium
assignee: python-developer
reporter: qa-engineer
time_spent_hours: 0.4
---

# BUG-SUB-042: Media Sets, Streams, and Widgets skill entry pages omit execution boundary

## Description

## Defect
Severity: Medium. Affected candidate: a5a5d4bd0f990095e5b8aad639cd9590e1d13e26. Scope is exactly three namespace entry pages:
- .agents/skills/pal-found-media-sets/SKILL.md SHA-256 b2566e5e4c3dd78a926de48a2ea83f7b8392560ac2d2772a09674dfd1b59d100
- .agents/skills/pal-found-streams/SKILL.md SHA-256 f850099a02c81c5d933651ad1457c3b4fe0d7ad02a5316d8197454e8433dea77
- .agents/skills/pal-found-widgets/SKILL.md SHA-256 bc83eea31eef18ae68e356d07a0f82745f0f5647d17a3a329bcce4883f6cf3c7

## Reproduce
1. Open each exact page in the candidate checkout.
2. Read Capability and source, Usage, Parameters and JSON, and linked operation index.
3. Search each entry page for local fixture/mock checks, authorized live enrollment/connectivity, and administrator provisioning or feature enablement boundary.
4. Observe no explicit separation in any of the three entry pages. No CLI or tenant command was executed; exit code is not applicable.

## Expected
DEV-STORY-061 requires preprovisioned artifacts and authorized enrollment boundaries in the owning standalone skill. BA-DES-015 section 3.1 element 7 and SA-DES-014 verification-and-delivery section 3.1 require clear local versus live versus administrator prerequisites. Entry pages should tell a reader that local static/fixture checks do not perform Foundry changes; CLI reads/writes need configured identity, permitted resources, and authorized connected enrollment; administrator provisioning/feature enablement is a prerequisite where required, especially widget dev mode. Preserve all 19/15/8 operation records and existing local navigation. Do not add installation or copy prose.

## Actual
Media Sets describes transactions and downloads, Streams describes branch/view and offsets, and Widgets describes personal dev mode, but none labels the execution boundary. A reader can mistake the commands and examples for disconnected local checks or assume tenant/admin access is already available. This is a three-page guidance gap, distinct from BUG-SUB-040, which concerns pal-found-ontologies/SKILL.md. Test execution reference: TESTEXEC-061 comment 20261130-143603-@qa-engineer.

## Acceptance
Add concise accurate boundary language to these three owning entry pages. Independent QA rechecks exact new page hashes, local links, and boundary meaning against frozen CLI/SDK and current official capability context. Live effects remain unverified without authorized enrollment.

## Acceptance Criteria

- [ ] TODO: Define acceptance criteria

## Related Documentation

TODO: Add links to related documentation

## Notes

TODO: Add any additional notes
