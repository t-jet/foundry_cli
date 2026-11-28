Subject: Corrected widget manifest inputSpec guidance
Created: 2026-11-23T09:19:29
Updated: 2026-11-23T09:19:29
---
Implemented the correction requested in 20261121-094837-@architect. The guide now identifies devSettings.inputSpec as optional in the pinned widget dev-manifest interface. The example still supplies an empty discovered SDK list, and the guide retains the enrollment compatibility check. Verified the pinned builder's optional declaration and consulted the indexed REST authoring handoff and DEV-STORY-091 operation partition. No Question child or link is present.

Local commit 73ca32c6c3912def8270b4be6d30a6293f6a169f in .ept/tmp/feature015_cr085_inputspec_20261123 contains exactly the guide and authoring register. Guide SHA-256 aea38b9e4dcdefbd4245cc907579e99c4da246370645d25fe8de397f4a9d3c46. Register SHA-256 0b77dbf06f23cfd5b00e5b76b575978d3287da9faf89582592a2fc7b388e92c0. Only v2.widgets.DevModeSettingsV2.enable and v2.widgets.DevModeSettingsV2.set_widget_set_manifest have refreshed behavior hashes and pending semantic review. The other 423 rows and prior reviewer provenance are preserved. The focused offline SDK suite passed 930 tests in 4.10 seconds. The diff check passed with CR-at-EOL enabled to preserve existing register line endings. The worktree is clean.

Ready for architect re-review of both bindings. LINK-02127 remains in place. The correction is local and formal acceptance stays pending.
