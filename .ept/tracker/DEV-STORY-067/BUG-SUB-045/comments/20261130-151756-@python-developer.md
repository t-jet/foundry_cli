Subject: 2026-11-30 reproduction, root cause and fix plan
Created: 2026-11-30T15:17:56
Updated: 2026-11-30T15:17:56
---
## Evidence and plan
- Pinned skills `a5a5d4b`; static guide lines 31, 55 and 122 direct `postinstall`/`npm install`. BA-DES-015 BD-015-11 prohibits new installation prose; existing distributed-skill policy test passes, leaving coverage gap.
- Keep BUG-SUB-038 supported OSDK version, branch synchronization, request/RID and limitations. Replace installation actions with prepared runtime/package prerequisites and authorized provisioning checks. Add focused no-installation-prose assertion; rerun branch/security and distributed-skill checks. No live tenant or runtime behavior claim.
