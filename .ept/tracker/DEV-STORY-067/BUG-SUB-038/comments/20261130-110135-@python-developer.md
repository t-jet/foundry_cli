Subject: Static reproduction, root cause and fix plan
Created: 2026-11-30T11:01:35
Updated: 2026-11-30T11:01:35
---
## 2026-11-30 reproduction and plan
Candidate skills commit 83440babd4e2393ea574103596d56d243c2ce1a5, Windows worktree .ept/tmp/feature015_branch_security_067: references/branching/integrations.md asserts generated external OSDKs are not branchable and prescribes an independent release for old schema. Compare the current Developer Console branching integration page, Capabilities, Limitations, Prerequisites, Update resources, preview and merge: supported TypeScript/npm/Vite 6-8 workflows can use branch SDKs, and unchanged definitions can use an existing SDK. This reproduces the source-fidelity defect by static inspection; no application process, exit code or logs apply.

Root cause: blanket external OSDK exclusion collapses compatible branch SDK development, unsupported configurations, embedded consumers and production deployment into one path. Plan: correct only S7-owned branching integration guidance, preserve supported and unsupported cases, prerequisites and safe branch verification, add narrowly scoped offline regression checks where useful, and request independent review. Preserve other worktrees and changes; no reader, tenant, host configuration or push.

Source observed 2026-11-30 at https://www.palantir.com/docs/foundry/developer-console/branching-integration; source revision and 2026-10-06 content unknown; no immutable snapshot. The versioned REST SDK baseline does not establish this page's platform version. Architect finding QUESTION-211 comment 20261130-105414-@architect remains pending independent source/version gate and QA acceptance.
