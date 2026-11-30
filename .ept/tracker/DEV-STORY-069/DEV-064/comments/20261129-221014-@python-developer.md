Subject: Bounded catalog navigation correction
Created: 2026-11-29T22:10:14
Updated: 2026-11-29T22:10:14
---
## 2026-11-29 increment
The approved handoff assigns structural contracts and catalog navigation to this ticket. The current generator searches only resource parts 2 through 11, so a method in part 12 silently links to the wrong guide and duplicate detection misses it. Reproduction: python -m pytest pal_found_cli_skills/tests/test_offline_rest_catalog.py -q --basetemp=.ept/tmp/dev064_catalog_leaf_red returned exit 1: 2 failed, 2 passed. Plan: discover canonical numbered sibling parts without a fixed upper bound, retain missing-guide fallback and reject duplicates, then rerun offline regression and relevant acceptance tests. This is a bounded increment, not a closure or independent review claim.
