Subject: Frozen SDK verification and acceptance dependency
Created: 2026-11-24T11:16:05
Updated: 2026-11-24T11:16:05
---
## Verification
- Installed SDK 1.101.0 into .ept/tmp/sdk101 and ran targeted harness and guard tests with that overlay: 23 passed. Workspace .venv alone has SDK 1.102.0 and produced three expected frozen-source mismatches.
- Current harness defines domain acceptance and staged example helpers but does not invoke them. Three formal domain acceptance manifests cover 103 operations (072=40, 074=52, 085=11). Remaining accepted domain evidence is needed before 425-operation aggregation can pass.
- DEV-065 remains In Progress pending complete evidence and gate wiring. QA-owned prompts.json and expected.json were not changed.
