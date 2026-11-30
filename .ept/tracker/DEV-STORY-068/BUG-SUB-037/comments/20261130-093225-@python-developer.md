Subject: Root cause and independent review correction plan
Created: 2026-11-30T09:32:25
Updated: 2026-11-30T09:32:25
---
## 2026-11-30 root cause
PR 6 changed guide content and inserted two monitoring lines without refreshing the maintainer ledger: T35 digest, operations.md digest and monitoring URL line references remained pinned to old content. Local baseline reproduction in 20261130-092754 confirms all three failures. Candidate 25e90edf refreshes those metadata and preserves URL dispositions, but independent Tech Lead review 20261130-093151 requests corrections to review provenance.
## Review response
- Whole-page review claim: accepted. Preserve prior review unchanged, identify its one-hour example finding as superseded, and describe composite earlier full-page review plus scoped architect change review at 65a18d25.
- Guarded P05/P06 attribution: accepted. Replace the misleading T35 guarded-observation check with the separately documented P04 local guide interpretation and negative control in TESTEXEC-073 comments 20261128-213035 and 20261129-101347; no live enrollment claim.
- CRLF-aware diff check: noted; do not normalize unrelated bytes or treat a CRLF-aware result as a default diff-check pass.
- After correction rerun the three regressions and request independent review of the new exact commit. Corrected integration CI remains pending and requires separate push or merge authorization; delivery-owner handoff is DEVOPS-047 comment 20261130-092932-@devops-engineer.
