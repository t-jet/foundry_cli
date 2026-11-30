Subject: 2026-11-30 scoped correction and remaining gate drift
Created: 2026-11-30T15:21:17
Updated: 2026-11-30T15:21:17
---
## Scoped result
- Commit `2fe1438` from exact `a5a5d4b`: current `contexts.md` audit SHA `eb9ab189857363c2dc3c0c522da095eb1ec188b66888c1220b3905288ea2d825`, 78 lines; optional URL rows 76-78 match page. The five added fixture lines have local link and no tenant request. Prior independent PASS at old SHA preserved in review history; current developer delta review remains `UNCERTAIN` pending independent review.
- Two requested acceptance tests still exit 1: after context correction, audit first fails at `branching/global.md` stale hash and URL row. Read-only sweep found four independently stale pages: `global.md`, `integrations.md`, `compute-branches.md`, `platform.md`. Reported to manager/QA triage. No out-of-scope audit rows changed.
- `git diff --check` pass. BUG044 stays In Progress until cross-scope gate reconciliation and QA retest. OWASP review: documentation and JSON metadata only; no credentials, network behavior, access-control code or executable entry point changed.
