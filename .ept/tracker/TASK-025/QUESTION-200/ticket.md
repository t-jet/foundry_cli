---
id: QUESTION-200
type: question
title: Choose supported scanner remediation before filelock exception expiry
status: Closed
addressed_to: architect
created: 2026-11-23
updated: 2026-11-23
priority: High
assignee: architect
reporter: devops-engineer
due_date: 2026-11-24
time_spent_hours: 0.0080277
---

# QUESTION-200: Choose supported scanner remediation before filelock exception expiry

## Question
Safety 3.8.1 still requires filelock >=3.16.1,<4.0. No published Safety release resolves patched filelock >=4.2.1. Which maintained scanner and dependency graph should replace the temporary mitigation before the 2026-12-02 UTC exception expiry? Define acceptance criteria and required security and compatibility review. QUESTION-198 established that Safety branding is not mandatory, but did not authorize a tool change.

## Research Done
Reviewed TASK-025, BUG-051, QUESTION-198, the document index, WORK-007 release-pin plan, tool pyproject, CI workflow and check_safety.py. On 2026-11-23 official PyPI JSON reported Safety 3.8.1 (uploaded 2026-05-29; Python >=3.9; filelock >=3.16.1,<4.0), filelock 4.3.0 (uploaded 2026-11-22; Python >=3.11), and filelock 4.2.1 (Python >=3.11). On Python 3.11.9, a fresh pip dry-run of safety>=3.8.1 with filelock>=4.2.1 exited 1 ResolutionImpossible. TASK-025 comment 20261123-092057-@devops-engineer records source URLs and output. Tracker search found no duplicate open question; QUESTION-198 is Closed.

## Decision constraints
Keep full installed-environment scanning including scanner dependencies, strict failure on unsuppressed and unrelated findings and expired entries, existing nltk policy, Bandit, and lint, type, test and build gates. Do not force incompatible bounds, downgrade, renew exceptions, narrow scope or add a waiver. Require independent security and compatibility QA, reviewed source, fresh normal candidate and merged-main eight-check success before removal. If no supported route exists by expiry, keep the security gate failing and identify the owner decision needed.

## Acceptance Criteria
- Architect identifies a supported scanner and dependency route with compatibility evidence, or names the owner decision needed.
- Architect defines review and validation criteria that preserve the listed gates and 2026-12-02 UTC expiry.
- This question alone authorizes no source or policy change.

## Related Documentation
.ept/docs/document_index.md; .ept/docs/deliverables/qa/WORK-007-release-pin-plan.md; TASK-025 comment 20261123-092057-@devops-engineer; QUESTION-198 answer 20261118-131817-@architect.
