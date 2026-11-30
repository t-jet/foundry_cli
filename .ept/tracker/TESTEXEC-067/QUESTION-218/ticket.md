---
id: QUESTION-218
type: question
title: Confirm isolated Windows guest controls for TESTEXEC-067 phased annex reader
status: Closed
addressed_to: architect
created: 2026-11-30
updated: 2026-11-30
priority: High
assignee: architect
reporter: qa-engineer
time_spent_hours: 0.6
---

# Governance annex reader isolation question

## Question
Do the QUESTION-203/204/205 common Windows host and disposable guest controls cover TESTEXEC-067's phased D01-D03 discovery and seven-annex reader? Define exact session-specific enforcement, evidence and stop conditions before any reader launch.

## Public input binding
Approved v3 full projection SHA-256 `463dcd4b9ef66b279a85dcab4bd58141aed59a0ee49465138a55f5c7f013cf6d` (4,371 skill files and six task files). First-disclosure path `.ept/tmp/testexec067_annex_reader_stage_v3_20261130/phase1_discovery` has 4,371 skill files and D01-D03 file SHA-256 `92b896ddc7c4377e34c0b49675c6f47edd3c48f9a92584d2e3be321224c38649`; stage projection SHA-256 `b891129e2953a9ace490adc13fa428b2bf0832ab7451298f60f296962c548405`. Named packet remains withheld until discovery answer hash freezes.

## Acceptance criteria for answer
- Decide whether existing common host/guest authorization covers this projection and reader session; name any additional owner approval.
- Define phase-one and phase-two input allowlists and exclusion of private scorer/oracle, source/tracker, sibling skills, credentials, host paths, inherited handles, IPC and output channels.
- Specify positive access probes and file/drive/UNC/traversal/junction, process escape and DNS/IPv4/IPv6/TCP/UDP/HTTP/proxy/loopback denial canaries for reader and descendants, with operator, guest/runtime hashes, nonce, time and host observations.
- Bind identity/session, discovery freeze, phase-two projection, reset and fresh preflight to QUESTION-203/204/205; state fail-closed stop conditions.

## Boundary and references
No reader launch, named packet disclosure, live tenant claim or QA PASS until decision and observed controls satisfy the gate. QUESTION-217 architect answer `20261130-145804-@architect` says REST76 canaries do not transfer to governance reader. See SA-DES-014 verification-and-delivery sections 3.1-3.3, BA-DES-015 section 6, TESTEXEC-067 comments `20261130-145445-@qa-engineer` and `20261130-150451-@qa-engineer`, and this ticket's Research Done comment.
