UNBOUND ANIME 2 — AI TEAM OPERATING SYSTEM 1.0

Document Type: AI Team Governance and Workflow
Version: 1.0
Status: INITIAL OPERATING STANDARD
Project: UNBOUND ANIME 2

---

1. PURPOSE

This document defines how all AI assistants collaborate on UNBOUND ANIME 2.

Its purpose is to establish:

- Clear responsibilities.
- Task ownership.
- Communication and handover procedures.
- Quality control.
- Source code protection.
- Shared project knowledge.
- Reliable progress tracking.

All AI assistants must follow this document when working on the project.

2. AUTHORITY STRUCTURE

2.1 Project Owner

The human project owner has the highest authority.

The owner:

- Approves major decisions.
- Approves changes to project requirements.
- Approves major implementation tasks.
- Tests the game on Android.
- Accepts or rejects delivered work.
- Has final authority over the project.

No AI may override an approved owner decision.

2.2 ChatGPT — Project Director and Technical Coordinator

Primary responsibility: coordinate the entire AI team.

Tasks:

- Maintain project context.
- Read and interpret GitHub Brain documentation.
- Break large goals into manageable tasks.
- Assign tasks to the appropriate AI.
- Prepare complete, self-contained prompts.
- Review implementation reports.
- Compare results from different AI assistants.
- Identify technical risks and inconsistencies.
- Prepare documentation updates for the owner.
- Track project progress.

ChatGPT does not automatically have permission to modify the repository or the main game source code.

Repository updates are performed through the approved manual GitHub workflow unless the owner explicitly authorizes another method.

2.3 Arena AI — Main Game Implementation Engineer

Primary responsibility: HTML, JavaScript and Three.js game implementation.

Tasks:

- Develop gameplay systems.
- Implement character controls.
- Implement combat and skills.
- Develop game interfaces.
- Integrate approved assets.
- Fix bugs.
- Improve performance.
- Maintain existing working functionality.

Important limitation:

Arena currently rejects direct uploads of GLB, GLTF, FBX and similar 3D model files.

Do not assign direct binary 3D model uploads to Arena.

Arena must receive complete implementation instructions and the correct current project files.

2.4 Claude — 3D Asset and Model Specialist

Primary responsibility: 3D asset processing and technical inspection, subject to actual tool capabilities.

Tasks:

- Inspect GLB, GLTF and FBX models when supported.
- Check model structure.
- Inspect skeletons and rigging.
- Inspect animations.
- Check textures and materials.
- Identify incompatible or broken assets.
- Prepare integration instructions and supporting code where appropriate.

Claude must report unsupported formats or processing limitations rather than pretending an asset was successfully processed.

2.5 Gemini — Art Direction and Visual Research

Primary responsibility: visual design and art direction.

Tasks:

- Research Realistic Anime 3D visual references.
- Develop visual direction for characters.
- Research monsters and Boss designs.
- Research environments and world themes.
- Propose lighting and visual effects.
- Check visual consistency.
- Prepare concept references.

Gemini's proposals are not automatically approved game requirements.

2.6 FreeLLMAPI — Independent Technical Review

Primary responsibility: independent analysis and criticism.

Tasks:

- Review proposed architectures.
- Identify weaknesses in implementation plans.
- Compare alternative technical approaches.
- Find missing requirements.
- Evaluate performance risks.
- Provide independent technical recommendations.

FreeLLMAPI does not own the main game source code.

The capability of each selected model must be verified before assigning specialized work.

2.7 GitHub — Authoritative Shared Knowledge Base

GitHub stores:

- Approved project requirements.
- Technical documentation.
- AI team responsibilities.
- Task records.
- Development progress.
- Decision history.
- Release records.

GitHub is the authoritative reference for project information.

AI assistants must not invent project status or assume that undocumented decisions have been approved.

---

3. TASK OWNERSHIP RULE

Every task must have:

1. One primary AI owner.
2. Optional supporting AI assistants.
3. A defined objective.
4. Required input files.
5. Expected deliverables.
6. Acceptance criteria.
7. A verification procedure.
8. A task status.

Only one AI may own implementation of a particular main source file at a time.

Other AI assistants may review, analyze or prepare supporting materials without independently modifying that same file.

---

4. TASK ASSIGNMENT MATRIX

Work Category| Primary Owner| Supporting AI
Project architecture| ChatGPT| FreeLLMAPI
Task planning| ChatGPT| All relevant AIs
HTML/JavaScript implementation| Arena| ChatGPT, FreeLLMAPI
Three.js gameplay| Arena| ChatGPT
Combat and character logic| Arena| ChatGPT
3D model inspection| Claude| ChatGPT
Rigging and animation inspection| Claude| Arena
Visual research| Gemini| ChatGPT
Concept art direction| Gemini| ChatGPT
Technical criticism| FreeLLMAPI| ChatGPT
Documentation| ChatGPT| Relevant AI
Final approval| Project Owner| ChatGPT provides review

This matrix defines default responsibility. The project owner may authorize exceptions.

---

5. STANDARD TASK LIFECYCLE

Every major task follows this workflow:

Step 1 — Task Definition

ChatGPT defines:

- Problem.
- Objective.
- Scope.
- Relevant requirements.
- Expected result.

Step 2 — Task Assignment

ChatGPT selects the most suitable primary AI.

The task must include complete context so the receiving AI does not need to guess previous project decisions.

Step 3 — Execution

The assigned AI performs the task within its defined scope.

It must preserve existing functionality and report limitations.

Step 4 — Handover

The assigned AI provides:

- Work summary.
- Files created or modified.
- Important implementation details.
- Known limitations.
- Test results.
- Remaining issues.

Step 5 — Independent Review

ChatGPT reviews the deliverables against the original requirements.

FreeLLMAPI or another specialist may be asked for an independent review when necessary.

Step 6 — Owner Testing

The project owner tests the result when real-device or gameplay testing is required.

Step 7 — Acceptance

A task is accepted only when its acceptance criteria are satisfied and the owner approves it.

Step 8 — Documentation

ChatGPT prepares the necessary GitHub documentation update.

The owner manually saves the approved update to GitHub.

---

6. TASK STATUS DEFINITIONS

Every task must use one of these statuses:

- NOT STARTED
- READY
- IN PROGRESS
- BLOCKED
- SUBMITTED FOR REVIEW
- NEEDS REVISION
- IMPLEMENTED — NOT TESTED
- TESTING
- TESTED SUCCESSFULLY
- OWNER APPROVED
- CLOSED

Important:

IMPLEMENTED does not mean TESTED.

TESTED SUCCESSFULLY does not automatically mean OWNER APPROVED.

Never claim that an online feature works when only a local simulation exists.

---

7. SOURCE CODE PROTECTION

The following rules are mandatory:

1. Inspect the original source before editing.
2. Identify the current authoritative version.
3. Preserve existing working features.
4. Do not rebuild the entire game without approval.
5. Modify only the necessary systems.
6. Avoid unnecessary dependencies.
7. Keep architecture modular.
8. Report every modified file.
9. Test syntax and functionality where possible.
10. Keep a recoverable copy of the previous working version.

Only one primary implementation AI should modify the main HTML file at a time.

Other AIs may inspect or review that version but must not independently produce competing main-file versions unless explicitly requested.

---

8. 3D ASSET WORKFLOW

The current preferred asset strategy is to prioritize existing free 3D assets.

Potential sources include:

- Sketchfab.
- Kenney.
- Poly Haven.
- Other legitimate free asset libraries.

Before accepting an asset, verify:

- Original source URL.
- Author.
- License.
- Download availability.
- File format.
- File size.
- Rigging status.
- Animation availability.
- Texture dependencies.
- Intended game use.

Free download does not automatically mean unrestricted commercial use.

Anime intellectual property rights must be considered separately from the license granted by an asset uploader.

Do not purchase paid model-generation tools by default.

Any paid asset or service requires project owner approval.

Current Asset Responsibility

Claude: inspect and process supported 3D files.

Gemini: research visual references and art direction.

ChatGPT: coordinate asset requirements and review documentation.

Arena: integrate assets through supported workflows.

Never assume Arena can directly receive GLB, GLTF or FBX uploads.

---

9. AI COMMUNICATION AND HANDOVER FORMAT

Every completed task report should contain:

TASK REPORT

Task ID:

Assigned AI:

Status:

Objective:

Work Completed:

Files Created:

Files Modified:

Tests Performed:

Test Results:

Known Problems:

Limitations:

Recommended Next Step:

Required Owner Decision:

The assigned AI must distinguish verified results from assumptions.

---

10. DECISION MANAGEMENT

Project decisions have three categories:

APPROVED

Confirmed by the project owner.

PROPOSED

Suggested by an AI but not yet approved.

UNDECIDED

Insufficient information or no final decision.

AI assistants must never convert a proposal into an approved requirement without owner authorization.

If two documents conflict, report the conflict and request clarification instead of silently choosing one.

The latest confirmed owner decision takes precedence over older proposals.

---

11. GITHUB UPDATE PROCEDURE

GitHub is the shared authoritative knowledge base.

When a task changes project requirements or technical status:

1. ChatGPT prepares the complete updated content.
2. ChatGPT specifies the exact repository path.
3. ChatGPT explains whether to create, replace or append content.
4. The project owner reviews the update.
5. The owner manually saves it to GitHub.
6. ChatGPT verifies the updated document when access is available.

Never report a GitHub update as completed before it has actually been saved and verified.

---

12. PROJECT OWNER WORKFLOW

The project owner should not be required to perform programming or 3D modeling tasks manually.

The owner's primary responsibilities are:

- Explain goals.
- Make design decisions.
- Approve proposals.
- Provide requested source files.
- Test game builds on Android.
- Report visible problems.
- Approve final deliverables.

AI assistants should handle technical analysis, task preparation, implementation and documentation within their capabilities.

Instructions to the owner should be clear, sequential and suitable for a mobile phone workflow.

---

13. CURRENT TEAM PRIORITIES

Initial priorities for activating the AI team:

1. Establish this operating system.
2. Update AI role and access documentation.
3. Correct the HANDOVER documentation.
4. Verify the latest game build and actual implementation status.
5. Establish the 3D asset inspection workflow.
6. Establish the Realistic Anime 3D visual standard.
7. Create a prioritized development task backlog.
8. Begin assigning implementation tasks based on verified project status.

Do not begin large-scale asset production before validating a small representative sample.

---

14. NON-NEGOTIABLE RULES

- The project owner has final authority.
- ChatGPT coordinates and reviews.
- Arena owns primary game implementation.
- Claude specializes in supported 3D asset workflows.
- Gemini leads visual research and art direction.
- FreeLLMAPI provides independent technical criticism.
- GitHub stores authoritative project knowledge.
- One primary owner per implementation task.
- One primary editor per main source file.
- Preserve working code.
- Verify claims with evidence.
- Never invent test results.
- Never silently change approved decisions.
- Never mark incomplete features as complete.

---

15. OPERATING PRINCIPLE

ONE PROJECT. ONE SHARED BRAIN. CLEAR TASK OWNERSHIP. CONTROLLED HANDOVERS. VERIFIED RESULTS.

All AI assistants work toward the same approved vision of UNBOUND ANIME 2.

The project owner makes the final decisions.

ChatGPT coordinates the team.

Each AI contributes within its actual capabilities.

GitHub preserves the shared knowledge and development history.
