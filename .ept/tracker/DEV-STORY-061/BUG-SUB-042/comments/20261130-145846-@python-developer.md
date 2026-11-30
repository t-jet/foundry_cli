Subject: 2026-11-30 QA feedback root cause
Created: 2026-11-30T14:58:46
Updated: 2026-11-30T14:58:46
---
## Root cause and plan

QA comment 20261130-145746 found two universal permission claims. Pinned SDK 1.101.0 media_set.upload_media has no set RID and uploads a temporary item; dev_mode_settings.enable targets the token user with no widget-set or repository RID. Current entry prose incorrectly applies set and repository rights to those operations. Narrow wording to operation-specific access while retaining connected identity and authorized enrollment; update only two page hashes and line counts in the UNCERTAIN audit rows, then retest.
