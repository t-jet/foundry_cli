Subject: Owner completion: retained Geotemporal compatibility fix published and verified
Created: 2026-11-21T00:36:00
Updated: 2026-11-21T00:36:00
---
## In Progress to Resolved DoD, 2026-11-21

Root cause: admitted SDK1.101.0/1.111.0 removed two legacy resource methods while retained CLI operation records still dispatch to those names; AttributeError occurs before HTTP. Closed QUESTION196 classifies compatibility defect and fixes exact1.79 legacy routes/models, not loadEntries substitution. Implemented resource-scoped SDK adapter uses authenticated AsyncApiClient and minimal attributed legacy model closure, retains native1.79 route and shared auth/guards/timeout/retry/tracing/output/download behavior. Typing-only correction preserves callable/awaitable identity and RequestInfo AST, independently reviewed20261118-075106-@architect.

Fix verification: renewed independent197-check native-client MockTransport QA20261118-075212-@qa-engineer covers SDK101/111/179, exact wire/model/guard/error/retry/timeout/cleanup and inventory controls; original failures retained. Mandatory qualification20261119-085137-@qa-engineer: empty HTTP200/204 bodies decodeNone; literal JSONnull raises native ValidationError and is not a197-check CLI acceptance claim. No tenant/backend availability or everySDK guarantee.

Publication gate now met: BUG051Closed and TASK022Closed, scoped paired-source/pin acceptance recorded by QA20261120-192945. Published merged main01cd9e91 has eight exactmain checks; successor ef3c6cc261289bd9116a4b12315dfe6ea0a9c78c/v0.1.6 retains compatibility bytes and parent52319535 pins ef3. Owner independently verifies01cd ancestry, no ontology source/test delta, compatibilitySHA4b63847e..., and current parentgitlink. Broader urgent proxy release changes remain separately accepted BUG052.

Indexed design/G6/REST handoff, original contracts and all required question answers studied; no unresolved question or incomingBlock remains. Implementation/rootcause/testing/publication documented; owner resolves. QA must independently confirm closure and remove outgoing02078 only on acceptance. REST425 counts, live tenant success and whole FEATURE015 acceptance remain separate.
