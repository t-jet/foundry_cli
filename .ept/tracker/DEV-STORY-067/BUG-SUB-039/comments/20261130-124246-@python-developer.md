Subject: Root cause and correction plan
Created: 2026-11-30T12:42:46
Updated: 2026-11-30T12:42:46
---
## 2026-11-30 analysis
Static reproduction at 83440bab: branching/global.md says resource editors author changes, while security/compute-branches.md instructs checking each author's edit access. Current Palantir branch-security documentation says legacy Ontology resources not migrated to projects do not enforce editor-only branch modification, but require editor approval before merge. This omission can misclassify a legacy branch edit as impossible. No tenant operation or runtime error.

Plan: qualify normal edit rule in both guides, require editor approval for the scoped exception, retain other resource policies, and add a focused regression check. Source is a current public page observed 2026-11-30; historical platform version remains unproven. Indexed BA-DES-015 T33 and SA-DES-014 T33/verification consulted.
