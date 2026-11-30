---
id: QUESTION-215
type: question
title: Extend TESTEXEC-067 public annex packet for adverse branches
status: Closed
addressed_to: tech-lead
created: 2026-11-30
updated: 2026-11-30
priority: High
assignee: tech-lead
reporter: qa-engineer
time_spent_hours: 0.1
---

# QUESTION-215: Extend TESTEXEC-067 public annex packet

## Question
Can the test author provide reviewed reader-visible annex prompts, response sequences, budgets and observation fields for the seven annexes, or define a narrower accepted scope?

## Evidence
The public transport contains 48 operation prompts, one success response and named errors per operation, plus seven null annex observation slots. The v4 trace covers 48/48 operations; Tech Lead feedback 20261130-141845 records 0/7 annexes clear. Reader v5 freezes public-stage facts and marks unsupported branches. Missing approved inputs cover repeated cursor/page budget/cancellation, per-operation generic 401/429/503 and timeout/connect paths, stateful restore/lost-write recovery, oversized binary/bounds, and conflict atomicity. J13 Website.deploy requested qa release+7/=, while Website.get returned qa-deployed-version; confirmation remains UNRESOLVED with zero replay.

## Acceptance criteria for answer
- Provide exact reader-visible input, synthetic response/error sequences, finite page/item/byte/time/attempt budgets, expected observable result or uncertainty decision, and output fields for each required annex branch.
- Identify branches intentionally blocked by absent live tenant authorization.
- Retain J13 mismatched readback as UNRESOLVED with one deploy, one get readback and zero replay.
- Publish a reviewed public transport extension and hash projection, or explicitly exclude unsupported branches from this test execution acceptance.

## Related documentation
- .ept/docs/document_index.md: FEATURE-015 REST authoring handoff and exact partition index.
- Public staged pal-found-dev/references/rest-api.md and references/rest/client-behavior.md.
- TESTEXEC-067 comments 20261130-140036-@qa-engineer and 20261130-141845-@tech-lead.
