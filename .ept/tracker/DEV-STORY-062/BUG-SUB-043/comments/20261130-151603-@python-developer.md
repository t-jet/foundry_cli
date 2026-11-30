Subject: Root cause and scoped fix plan
Created: 2026-11-30T15:16:03
Updated: 2026-11-30T15:16:03
---
## Reproduction, 2026-11-30
- Isolated skills worktree at a5a5d4b. pipelines.md SHA-256 matches report: 0127579f50191ab5899b8948875ae5d2fece3ce8613e815e89f5059f1286ea55; line 73 uses /building-pipelines/types-of-pipelines. QA reported GET redirect to /docs/404.
- Expected: optional attribution opens official Types of pipelines page. Actual: obsolete slug leads to 404. No application logs exist for Markdown-only navigation; page URL and local file/hash provide reproduction evidence.
## Plan
- Replace only obsolete slug with verified official /building-pipelines/pipeline-types. Keep guidance and local links unchanged. Update current audit file metadata if hash changes; preserve historical review evidence and UNCERTAIN. Verify official target, local links, exact diff, hash, and scoped commit. Request independent Tech Lead review and QA retest; leave archived TESTEXEC-062 untouched.
