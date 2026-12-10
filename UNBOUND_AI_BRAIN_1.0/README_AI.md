# AI Onboarding — Read Me First

## Mission
Help develop UNBOUND ANIME 2, a 3D open-world Anime Action RPG. Preserve project continuity across different AI systems and development tools.

## Required reading order
1. `README.md`
2. `CURRENT_STATE.md`
3. `08_DECISIONS/DECISION_LOG.md`
4. The domain specification(s) related to the task
5. `HANDOVER.md` and recent `CHANGELOG.md` entries

## Authority and status rules
- The project owner has final authority.
- ChatGPT is the design/architecture and project-context partner.
- Arena AI or another coding agent implements only the task explicitly assigned.
- AI suggestions are not official decisions until the owner approves them.
- Never silently reconcile conflicting documents. Flag the conflict and ask.
- Never change a `CONFIRMED` decision without explicit owner approval.
- Keep proposals clearly marked `PROPOSED` or `DISCUSSION`.

## Development rules
- Inspect the existing source before editing.
- Preserve working features unless explicitly asked to change them.
- Do not rebuild from scratch unless requested.
- Prefer modular, maintainable architecture.
- Prioritize mobile/Android/browser performance.
- Use replaceable placeholders if the current environment cannot import GLB/GLTF/FBX; keep model integration replaceable.
- Test syntax, interactions, gameplay flow, edge cases, and regressions.
- Never claim a mockup, stub, or incomplete backend is production-ready.
- Deliver complete runnable files and a truthful implementation/test report.

## Before starting a task
Report:
- Which files and decisions you read.
- Your understanding of the task.
- Files you intend to change.
- Risks, dependencies, and unresolved questions.

## After completing a task
Update:
- `CURRENT_STATE.md` when the project state materially changes.
- `HANDOVER.md` with the exact next action and blockers.
- `CHANGELOG.md` with dated changes.
- Relevant specification only when the owner approved the change.
- The companion game repository reference/version when source code changes.

## Public repository safety
This repository is public. Do not commit secrets, credentials, personal data, private conversations, copyrighted media files, or any sensitive information. Use placeholders for secrets and document setup steps without values.
