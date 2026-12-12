PROJECT STATUS RULES — UNBOUND ANIME 2

1. PURPOSE

This document defines the official status labels and progress-reporting rules for UNBOUND ANIME 2.

All AI assistants, implementation tools, and developers must use these rules when reporting project progress.

The main objective is to ensure that project status reports accurately reflect what has actually been designed, implemented, tested, and approved.

The project owner has final authority over completion approval.

2. OFFICIAL STATUS LABELS

Use the following status labels consistently.

2.1 NOT STARTED

Meaning: Work has not started.

Conditions:

- No implementation work has been performed.
- No completed deliverable exists.

2.2 PLANNED

Meaning: The feature or task has been identified and scheduled for future development.

Conditions:

- Requirements or goals may be documented.
- Implementation has not started.

2.3 IN PROGRESS

Meaning: Work is actively being performed.

Conditions:

- Implementation or development has started.
- The feature is not yet ready for acceptance.

2.4 IMPLEMENTED — NOT TESTED

Meaning: Code or other implementation work has been produced, but functionality has not been verified.

Conditions:

- Relevant code has been written or modified.
- The result has not been adequately tested.
- Bugs or incomplete behavior may remain.

This status must never be reported as fully completed.

2.5 TESTING

Meaning: The feature is currently being tested.

Conditions:

- An implementation exists.
- Tests are being performed.
- The final result has not yet been confirmed.

2.6 TESTED — ISSUES FOUND

Meaning: Testing has been performed, but one or more problems remain.

Conditions:

- The feature has been tested.
- Bugs, regressions, or missing requirements have been identified.
- Further work is required.

2.7 TESTED — PASSED

Meaning: The feature has passed the required tests.

Conditions:

- The feature works under the tested conditions.
- Relevant requirements have been checked.
- No blocking issues remain in the tested scope.

This status records technical verification. It does not automatically mean the project owner has accepted the feature.

2.8 COMPLETED — OWNER APPROVED

<badge color="success">Final acceptance status</badge>

Meaning: The feature has been tested successfully and explicitly accepted by the project owner.

Conditions:

- Implementation exists.
- Required tests have passed.
- The results have been presented to the project owner.
- The project owner has approved the completed work.

Only the project owner can grant this final approval.

3. IMPORTANT DIFFERENCES

The following distinctions must always be preserved:

Situation| Correct Status
Only an idea exists| PLANNED
Development has started| IN PROGRESS
Code has been written, not tested| IMPLEMENTED — NOT TESTED
Testing is underway| TESTING
Testing found bugs| TESTED — ISSUES FOUND
Tests passed| TESTED — PASSED
Owner explicitly approved| COMPLETED — OWNER APPROVED

Writing a prompt is not the same as implementing a feature.

Generating code is not the same as testing a feature.

Passing tests is not the same as receiving owner approval.

4. EVIDENCE REQUIREMENTS

Every progress report should be supported by appropriate evidence.

Examples include:

- Source code changes.
- Screenshots.
- Test results.
- Gameplay recordings.
- Reproducible test steps.
- Backend test results when relevant.
- Owner confirmation.

AI assistants must not invent evidence or claim to have inspected files they have not accessed.

If evidence is unavailable, clearly state that the status has not been independently verified.

5. TASK-LEVEL REPORTING

Each task should report:

- Task name.
- Development stage.
- Current status.
- Work completed.
- Files modified.
- Tests performed.
- Test results.
- Remaining issues.
- Next action.

Do not hide unfinished work behind a general statement such as "Feature completed."

Report partial completion clearly.

6. STAGE-LEVEL REPORTING

A development stage may contain multiple tasks and features.

A stage must not automatically be marked complete because one major task has finished.

Before reporting a stage as complete:

1. Review its defined requirements.
2. Check the status of all required tasks.
3. Verify implementation evidence.
4. Review test results.
5. Identify unresolved issues.
6. Obtain project owner approval.

A stage with unfinished required tasks must not be reported as fully completed.

7. BUG AND ISSUE REPORTING

When an issue is discovered, record:

- Issue ID.
- Feature or system affected.
- Description.
- Steps to reproduce.
- Expected behavior.
- Actual behavior.
- Severity.
- Current status.
- Proposed resolution.

Do not silently ignore bugs or remove existing functionality to hide them.

8. AI REPORTING RULES

All AI assistants must:

- Report only work actually performed.
- Distinguish plans from implementation.
- Distinguish implementation from testing.
- State when testing has not been performed.
- Report known bugs and limitations.
- Identify modified files accurately.
- Avoid claiming access to files or systems they cannot inspect.
- Avoid inventing successful test results.
- Never grant owner approval on the owner's behalf.

When uncertain, use a less advanced status and explain what evidence is missing.

9. DOCUMENTATION UPDATES

When a task changes status:

1. Update the relevant task record.
2. Update the project status when necessary.
3. Record important decisions in "08_DECISIONS/DECISION_LOG.md".
4. Record completed releases or milestones where appropriate.
5. Keep "CURRENT_STATE.md" consistent with the latest confirmed project state.

Do not mark a task complete in one document while leaving contradictory status information elsewhere.

10. STATUS CHANGE EXAMPLES

Example A — Character model replacement:

- Model replacement architecture planned: PLANNED.
- Implementation started: IN PROGRESS.
- Code completed but model not loaded in game: IMPLEMENTED — NOT TESTED.
- Model loaded and tests underway: TESTING.
- Model loads but animation breaks: TESTED — ISSUES FOUND.
- Model and animations work in required tests: TESTED — PASSED.
- Project owner reviews and accepts the result: COMPLETED — OWNER APPROVED.

Example B — Online multiplayer:

- Multiplayer concept documented: PLANNED.
- Backend development started: IN PROGRESS.
- Interface and local simulation implemented: IMPLEMENTED — NOT TESTED.
- Real multiplayer connections being tested: TESTING.
- Players connect but synchronization fails: TESTED — ISSUES FOUND.
- Required multiplayer tests pass: TESTED — PASSED.
- Project owner approves the result: COMPLETED — OWNER APPROVED.

A local simulation must never be reported as real online multiplayer.

11. FINAL STATUS PRINCIPLE

Project progress must reflect reality, not optimism.

The purpose of status reporting is to make UNBOUND ANIME 2 easier to manage, verify, continue, and improve.

No feature is considered COMPLETED — OWNER APPROVED without explicit approval from the project owner. như
