Subject: Reader isolation design clarification
Created: 2026-11-29T22:21:45
Updated: 2026-11-29T22:21:45
---
## Request to tech-lead
Please specify the approved execution boundary and provisioning for the actual Windows reader and any Python, Node, browser or native child: filesystem allowlist and process-level DNS, direct-IP TCP/UDP and HTTP denial, synthetic fixtures, and separately authorized enrollment exceptions. What runner/output schema and controls should DEV adopt after QA approval?

## Evidence
SA-DES-014 verification 3.1 requires equivalent subprocess/browser denial. Existing cooperative guard permits an outside-file canary read and an os.spawnv child; synthetic negative controls pass while demonstrating these escapes. No reader isolation or semantic execution is claimed. Existing QA fixture decisions remain unread by DEV pending freeze and approval.
