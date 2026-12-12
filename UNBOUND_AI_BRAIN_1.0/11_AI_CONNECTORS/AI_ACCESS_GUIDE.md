AI ACCESS GUIDE — UNBOUND ANIME 2

1. PURPOSE

This document explains how AI assistants and development tools should access, understand, and work with the UNBOUND ANIME 2 project.

The goal is to create a shared project reference that helps different AI assistants follow the same approved direction.

This repository is the project's documentation and knowledge source.

It does not automatically synchronize the internal memory of different AI systems.

Each AI assistant must independently access and read the relevant project documents.

2. PROJECT REPOSITORY

Repository Name: UNBOUND-ANIME-2-BRAIN

Repository Owner: daominhquyen03-stack

Visibility: Public

Main Purpose: Shared documentation and project context for UNBOUND ANIME 2.

The repository contains project identity, approved requirements, development roadmap, technical principles, progress rules, decisions, task templates, release records, and AI handover instructions.

3. REQUIRED DOCUMENTS

Before working on the project, an AI assistant should read these documents:

1. "README.md"
2. "README_AI.md"
3. "CURRENT_STATE.md"
4. "00_CORE/PROJECT_OVERVIEW.md"
5. "HANDOVER.md"
6. "01_ROADMAP/ROADMAP.md"
7. "05_SOCIAL/NEXUS_ARENA.md"
8. "06_TECHNICAL/TECHNICAL_PRINCIPLES.md"
9. "07_PROGRESS/STATUS_RULES.md"
10. "08_DECISIONS/DECISION_LOG.md"

When performing a specific task, also read the relevant task and release documentation.

4. GENERAL AI ACCESS PROCEDURE

When a new AI assistant joins the project:

1. Open the public GitHub repository.
2. Read the README and AI instructions.
3. Review the current project state.
4. Read the project overview and roadmap.
5. Review approved decisions.
6. Identify the current development stage.
7. Understand the task assigned by the project owner.
8. Confirm any important missing context before implementation.

Do not assume that an AI assistant has read the repository simply because its URL was provided.

5. AI-SPECIFIC WORKFLOW

ChatGPT

Primary responsibilities:

- Project planning.
- Game system design.
- Documentation.
- Reviewing implementation results.
- Preparing detailed implementation prompts.
- Helping the owner make design decisions.

ChatGPT should use the repository as a reference when available.

Arena.ai

Primary responsibilities:

- Prompt-based implementation.
- HTML and Three.js development.
- Extending existing game systems.
- Fixing bugs.
- Producing updated game builds.

Arena.ai should inspect existing source files before making changes.

It must preserve working systems unless the project owner authorizes a replacement.

Claude

Planned responsibilities:

- Graphics improvement.
- Character and environment model work.
- Animation and visual effects assistance.
- Technical support for advanced visual assets.

The exact division of work may evolve as development progresses.

6. IMPLEMENTATION HANDOVER

When transferring work to another AI:

Provide:

- Repository URL.
- Relevant project documents.
- Current game source files.
- Exact task description.
- Current development stage.
- Existing limitations.
- Required output format.
- Testing requirements.

An AI receiving a task must not assume it has access to files that were not actually provided or made accessible.

7. SHARED KNOWLEDGE RULES

All AI assistants must:

- Follow "CURRENT_STATE.md" for the current confirmed project direction.
- Follow "08_DECISIONS/DECISION_LOG.md" for approved decisions.
- Follow "01_ROADMAP/ROADMAP.md" for development stages.
- Follow "06_TECHNICAL/TECHNICAL_PRINCIPLES.md" for technical direction.
- Follow "07_PROGRESS/STATUS_RULES.md" when reporting progress.
- Avoid inventing missing requirements.
- Clearly distinguish proposals from approved decisions.
- Report contradictions or outdated information to the project owner.

The repository is the shared reference, but the project owner remains the final authority.

8. DOCUMENT UPDATE RULES

When an AI proposes a documentation change:

1. Explain what should change.
2. Explain why it should change.
3. Identify affected documents.
4. Obtain owner approval when the change affects approved requirements.
5. Update the relevant documents.
6. Keep project status and decision records consistent.

Do not silently modify important approved project requirements.

9. SECURITY AND ACCESS

The repository is public to make project documentation easier for supported AI tools to read.

Public visibility does not grant permission to:

- Change project requirements.
- Modify the repository without authorization.
- Publish private game assets or credentials.
- Expose passwords, API keys, or personal account information.

Never place passwords, private tokens, secret keys, or sensitive account information in project documentation.

Use appropriate secure configuration methods for external services.

10. LIMITATIONS

Different AI systems have different capabilities and access permissions.

An AI may be able to read GitHub but may not be able to:

- Edit repository files.
- Download or run the game.
- Access external development accounts.
- Test on a real Android device.
- Inspect private assets.
- Share memory with another AI.

Always verify actual access and capabilities before assigning work.

11. NEW AI STARTING INSTRUCTION

When a new AI assistant joins UNBOUND ANIME 2, give it this instruction:

"Your task is to help develop UNBOUND ANIME 2.

First, read the project's public GitHub repository and its required documentation.

Understand the project identity, 17 separate Anime worlds, gameplay systems, approved decisions, current development stage, and technical principles.

Do not confuse UNBOUND ANIME 2 with the older One Piece Fruit project.

Do not invent requirements or change approved decisions.

When implementing features, inspect existing source code and preserve working functionality.

Clearly report what has been planned, implemented, tested, and approved.

The project owner has final authority over all important decisions and acceptance."

12. FINAL PRINCIPLE

The purpose of this repository is to help multiple AI assistants collaborate using one consistent project reference.

Each AI must read the documentation, respect the approved decisions, and communicate its actual capabilities and limitations.

Shared documentation does not replace owner approval, actual implementation, or testing.
