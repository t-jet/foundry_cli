Subject: Rereview candidate updated with journey prompt guard
Created: 2026-11-30T14:51:16
Updated: 2026-11-30T14:51:16
---
## Addendum
Rereview branch tip 20731c4ffdbef117384d67c2780ddb297007960d (test file blob 8af93ddcf9d62b537ef3d381ef3bc2a657aacc35), following 8f8f5cc. The added guard rejects full or partial resource.method answers in J11-J14 public journey prompts, with a Dataset.get regression. Focused suites 34 passed; py_compile, Ruff and diff check exit 0. QA packet blobs remain unchanged. Scope and pending 164-operation/OS-isolation limits from prior request still apply.
