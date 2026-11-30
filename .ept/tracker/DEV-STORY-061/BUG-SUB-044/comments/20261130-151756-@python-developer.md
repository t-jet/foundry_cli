Subject: 2026-11-30 reproduction, root cause and fix plan
Created: 2026-11-30T15:17:56
Updated: 2026-11-30T15:17:56
---
## Evidence and plan
- Pinned skills `a5a5d4b`; focused audit/URL pytest exit 1, 2 failures. Fixture addition `6562cd8` added five lines to `contexts.md` without reconciling current audit SHA, line count, or three URL positions. Expected current SHA `eb9ab189857363c2dc3c0c522da095eb1ec188b66888c1220b3905288ea2d825`, 78 lines, URLs 76-78.
- Preserve prior independent review and UNCERTAIN history. Recheck added fixture text and local link, bind current review to exact bytes, update URL rows, rerun focused gates. No tenant execution claim.
