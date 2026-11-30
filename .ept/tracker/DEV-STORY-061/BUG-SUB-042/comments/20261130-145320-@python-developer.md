Subject: 2026-11-30 Tech Lead feedback addressed
Created: 2026-11-30T14:53:20
Updated: 2026-11-30T14:53:20
---
## Feedback and repair

- Tech Lead comment 20261130-144931 found that dataset.create needs parent-folder permission. Commit a287db70a275d5282ac7a9343636f6a5eddad1d0 now states that rule and existing-resource permission for other calls. Streams SHA-256: 058e37aec2276a4f7a98f17c0fafb27ebac80459250b970070de12fe158798d7.
- The same commit updates current audit SHA-256 and line counts for the five scoped pages only. Historical review_evidence preserved; all five qa_verdict values remain UNCERTAIN. Operation counts 67/19/15/8 and local links 0 broken; git diff --check passed.
- Scoped tests: 14 passed, three failed only on unchanged pal-found-dev branching pages (contexts hash/URL and integrations install prose). The contexts and integrations blobs match a5a5d4b. No live tenant test. Independent Tech Lead follow-up and QA exact-hash retest requested.
