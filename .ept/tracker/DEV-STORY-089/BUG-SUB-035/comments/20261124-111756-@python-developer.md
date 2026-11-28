Subject: Developer fix plan
Created: 2026-11-24T11:17:56
Updated: 2026-11-24T11:17:56
---
## Plan

Reproduced three failures from revision 7 source: semantic PASS required before observation, annex helper blocked by read guard, and 40 bare-heading answers rejected by path-qualified validator. Preserve frozen submission bytes. Add hash-bound observation phase, bind helper explicitly, align heading schema without changing reader meaning, and keep final six-dimension aggregation strict. Rebuild approved manifest and run positive plus negative controls before independent review and QA retest. Environment and reproduction are recorded in ticket body and TESTEXEC-083 comment 20261124-111443-@qa-engineer.
