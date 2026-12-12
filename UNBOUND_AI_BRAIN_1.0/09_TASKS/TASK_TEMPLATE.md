TASK TEMPLATE — UNBOUND ANIME 2

1. PURPOSE

This template defines the standard format for creating, assigning, tracking, and completing tasks in UNBOUND ANIME 2.

All AI assistants and developers should use this template when working on significant project tasks.

The purpose is to make every task clear, measurable, traceable, and consistent with the approved project design.

2. TASK INFORMATION

Task ID: TASK-XXX

Task Name: [Enter task name]

Development Stage: [Stage 1–8]

Category: [Gameplay / Character / World / Combat / UI / Technical / Graphics / Audio / Social / Other]

Priority: [Critical / High / Medium / Low]

Status: [Use the official labels in "07_PROGRESS/STATUS_RULES.md"]

Created Date: [YYYY-MM-DD]

Assigned To: [AI / Developer / Owner]

3. TASK OBJECTIVE

Describe exactly what needs to be achieved.

Main Objective:

[Describe the expected result.]

Reason:

[Explain why this task is necessary.]

Expected Outcome:

[Describe what should exist or work after completion.]

4. REQUIREMENTS

List all requirements that must be followed.

Functional Requirements

- [Requirement 1]
- [Requirement 2]
- [Requirement 3]

Visual Requirements

- [Appearance, animations, effects, or UI requirements.]

Technical Requirements

- [Architecture, compatibility, performance, or implementation requirements.]

Platform Requirements

- Android mobile landscape.
- Desktop browser compatibility when applicable.
- Touch controls and responsive layout when applicable.

Only include requirements relevant to the task.

5. PROJECT CONTEXT

Identify the existing systems and documents that must be considered.

Related Documents:

- "CURRENT_STATE.md"
- "00_CORE/PROJECT_OVERVIEW.md"
- "01_ROADMAP/ROADMAP.md"
- "06_TECHNICAL/TECHNICAL_PRINCIPLES.md"
- "07_PROGRESS/STATUS_RULES.md"
- "08_DECISIONS/DECISION_LOG.md"

Related Systems:

[Identify existing game systems affected by this task.]

Existing Files:

[List the source files or assets that must be inspected.]

6. IMPLEMENTATION RULES

Before implementation:

1. Understand the task and its requirements.
2. Review the relevant project documents.
3. Inspect existing source code when available.
4. Identify dependencies and possible conflicts.
5. Preserve existing working functionality.
6. Ask the project owner before making major design changes.

During implementation:

- Follow approved project decisions.
- Use modular and maintainable code.
- Avoid unnecessary duplication.
- Do not replace unrelated systems.
- Keep data and configuration separate from implementation where appropriate.
- Report limitations honestly.

If an existing file is provided, work from that version rather than rebuilding the project from scratch unless explicitly authorized.

7. SCOPE AND LIMITATIONS

Included in This Task:

- [List exactly what will be implemented.]

Not Included in This Task:

- [List features that must not be changed or implemented.]

Dependencies:

- [List required systems, assets, or previous tasks.]

Potential Risks:

- [List possible bugs, compatibility problems, or performance risks.]

8. ACCEPTANCE CRITERIA

A task can only pass when its defined requirements have been checked.

List measurable acceptance criteria:

- [ ] Required functionality exists.
- [ ] Expected behavior works.
- [ ] Existing related systems still work.
- [ ] No known blocking bugs remain.
- [ ] Relevant Android controls work, when applicable.
- [ ] Desktop browser behavior works, when applicable.
- [ ] Performance is acceptable for the task.
- [ ] Evidence and test results are recorded.
- [ ] Results are presented to the project owner.

Final owner approval is required before using the status "COMPLETED — OWNER APPROVED".

9. TESTING PLAN

Test Environment:

[Device, browser, game version, or development environment.]

Test Steps:

1. [First test step.]
2. [Second test step.]
3. [Third test step.]

Expected Results:

[Describe the correct behavior.]

Actual Results:

[Record what happened.]

Known Issues:

[List bugs or limitations.]

Do not claim a test passed if it was not actually performed.

10. DELIVERABLES

List everything that must be provided.

- [ ] Updated source code.
- [ ] New files, if required.
- [ ] Required assets.
- [ ] Screenshots or recordings, when useful.
- [ ] Testing results.
- [ ] List of modified files.
- [ ] Documentation updates, when necessary.

Output Location:

[Specify where the completed files or changes should be placed.]

11. COMPLETION REPORT

When the task is finished, report:

Task ID: TASK-XXX

Task Name: [Task name]

Final Status: [Official status label]

Work Completed:

[Explain what was actually done.]

Files Created or Modified:

[List exact filenames.]

What Works:

[List verified functionality.]

What Does Not Work:

[List unfinished functionality or known issues.]

Testing Performed:

[Describe actual tests and results.]

Remaining Work:

[List anything still unfinished.]

Recommended Next Step:

[Describe the next action.]

Owner Approval: [Pending / Approved]

12. TASK MANAGEMENT RULES

- Every significant task should have a clear objective.
- Tasks should be small enough to implement and test reliably.
- Large tasks should be divided into smaller subtasks.
- Dependencies must be identified before implementation.
- A task must not silently expand beyond its approved scope.
- New requirements must be discussed with the project owner.
- Important design changes must be recorded in "08_DECISIONS/DECISION_LOG.md".
- Progress must follow "07_PROGRESS/STATUS_RULES.md".
- Completed tasks should be recorded in the relevant progress documentation.

13. FINAL PRINCIPLE

Every task must have a clear goal, defined scope, verifiable results, and an honest completion report.

The project owner has final authority over task acceptance.

Implementation is not completion. Testing is not owner approval.
