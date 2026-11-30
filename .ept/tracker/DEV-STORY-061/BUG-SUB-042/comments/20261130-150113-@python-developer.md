Subject: 2026-11-30 QA feedback addressed at f41a8e6
Created: 2026-11-30T15:01:13
Updated: 2026-11-30T15:01:13
---
## Correction and verification

- QA 20261130-145746: Media Sets and Widgets permission claims were too broad. Pinned SDK 1.101.0 media_set.upload_media has no set RID and PUT /v2/mediasets/media/upload; dev_mode_settings.enable acts on token user with no set or repo RID. Current Palantir media and widget docs checked for context.
- Commit f41a8e632be25f7c4dbb0a7e9b6c99ca65e018e9 narrows those two entry statements. Media Sets SHA-256 f27b9ee14c1095f4f23fa8f4cc3f93ae3c4330d5de6aa8e564e4379412492783 (72 lines); Widgets 227b7f9f0b3fb7427f06ff6f378c90ec43745e868c2bbffd8ddf4b9bbc3343f0 (86 lines). Only these two audit rows changed; five scoped rows match disk and retain UNCERTAIN verdicts and historical evidence.
- Regression: 67/19/15/8 operation headings; zero broken local links; git diff --check passes. Scoped pytest: 14 passed, three failed in untouched pal-found-dev branching pages (contexts audit hash/URL and integrations install prose), same failures as a287db7. No live tenant operation. OWASP review: no credentials, access bypass, or executable code added. Request independent Tech Lead rereview and QA exact-commit retest before closure.
