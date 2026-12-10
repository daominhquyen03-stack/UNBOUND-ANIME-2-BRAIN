# Status and Evidence Rules

## Design status
- `CONFIRMED`: explicitly approved by the owner.
- `PROPOSED`: suggestion awaiting approval.
- `DISCUSSION`: under discussion.
- `BLOCKED`: cannot proceed due to a dependency or decision.

## Implementation status
- `NOT_STARTED`
- `IN_PROGRESS`
- `IMPLEMENTED_UNVERIFIED`
- `TESTED`
- `COMPLETED`

## Evidence
A feature is not `TESTED` or `COMPLETED` without:
- exact source version or commit;
- test steps;
- observed result;
- known limitations and bugs.

Do not confuse an approved design with a working implementation.
