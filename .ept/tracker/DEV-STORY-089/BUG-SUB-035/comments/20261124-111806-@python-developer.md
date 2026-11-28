Subject: Root cause confirmed
Created: 2026-11-24T11:18:06
Updated: 2026-11-24T11:18:06
---
## Root cause

Revision 7 reader dispatch reuses final assessor. Its ull_runner_v3.py indexes 49 semantic reviews and asserts PASS before running submitted code. Annex host read guard allows only each submission, output and packaged reader files, while nine frozen annexes import _annex_support.py beside the submission. Written answer validator requires path#heading; 40 submissions use bare headings from the supplied answer schema. These are execution-interface defects, independent of the frozen reader content. I will preserve original manifest and submission hashes while fixing the interface in a new reviewed revision.
