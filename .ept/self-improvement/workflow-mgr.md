## Improvement: build-queue all needs no author flag

Condition:
- When executing build-queue all on tracking system

Action:
- Do run exact command python .ept/tools/tracker/tracker_cli.py build-queue all from workspace root; don't add flags; return full output verbatim; exit 0 = success.

## Improvement: read-only retrieval needs no author flag

Condition:
- When running read-only tracker CLI retrieval (for example, get <ticket-id>)

Action:
- Do run the exact documented command from workspace root without --author or extra flags; capture terminal exit code; return complete CLI output verbatim; exit 0 = success.

## Improvement: verify isolation before acceptance

Condition:
- When offline acceptance relies on a shared host or cooperative runtime guards

Action:
- Do require independently verified process, network, and filesystem boundaries before reader execution; record owner approval separately from proof of isolation.

## Improvement: report measured coordination only

Condition:
- When subtask DoD requires reported time and owner time is unknown

Action:
- Do record measured own coordination interval with timestamps and conservative hours; exclude unknown human time.

## Improvement: check closure field support

Condition:
- When question closure instructions require a resolution field

Action:
- Do verify question type permits that field before closure handoff; report unsupported mandatory field as workflow blocker.
