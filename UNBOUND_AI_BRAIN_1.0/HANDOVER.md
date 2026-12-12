HANDOVER — UNBOUND ANIME 2

1. PURPOSE OF THIS DOCUMENT

This document explains how a new AI assistant or implementation tool should receive, understand, and continue the UNBOUND ANIME 2 project.

It is a handover guide, not permission to change approved project decisions.

The project owner retains final decision authority.

2. PROJECT IDENTITY

Project: UNBOUND ANIME 2
Type: 3D Open-World Anime Action RPG
Primary Platform: Android Mobile (Landscape)
Additional Platform: Desktop Browser
Engine / Technology Direction: Three.js and HTML
Status: IN PROGRESS

UNBOUND ANIME 2 is a standalone project. Do not confuse it with the older One Piece Fruit project.

3. DOCUMENTATION TO READ FIRST

Before proposing changes or implementing features, read these files in order:

1. "README.md" — repository introduction.
2. "README_AI.md" — instructions for AI assistants.
3. "CURRENT_STATE.md" — latest recorded project state.
4. "00_CORE/PROJECT_OVERVIEW.md" — complete project vision and systems.
5. "01_ROADMAP/ROADMAP.md" — development stages and planned work.
6. "06_TECHNICAL/TECHNICAL_PRINCIPLES.md" — technical rules.
7. "08_DECISIONS/DECISION_LOG.md" — approved decisions.
8. Relevant feature documents before working on those features.

Do not rely on an old conversation summary when a newer repository document is available.

4. CURRENT PROJECT DIRECTION

The game is planned around 17 separate Anime worlds:

- One Piece
- Demon Slayer
- Dragon Ball
- Jujutsu Kaisen
- Hunter x Hunter
- Black Clover
- Sword Art Online
- Blue Lock
- Kaiju No. 8
- Solo Leveling
- Chainsaw Man
- Frieren: Beyond Journey's End
- Death Note
- JoJo's Bizarre Adventure
- The Eminence in Shadow
- Goblin Slayer
- Sailor Moon

Each world has independent content and progression. World resources should be loaded modularly rather than loading all worlds at once.

The original player avatar can travel across worlds. Anime characters are normally restricted to their own franchise worlds, with Nexus Arena as the cross-franchise exception.

5. DEVELOPMENT APPROACH

The project owner prefers a prompt-first workflow:

1. Discuss and clarify the feature with the project owner.
2. Prepare a detailed implementation prompt.
3. Identify the correct development stage and relevant existing systems.
4. The project owner reviews and approves the prompt.
5. The implementation AI modifies the existing project files.
6. The owner tests the result.
7. Record confirmed changes in the project documentation.

ChatGPT primarily acts as the design, planning, review, and prompt-writing partner.

Arena.ai is used for prompt-based implementation with Three.js and HTML.

Claude may be used later for advanced graphics, models, and visual improvements.

Do not assume that an AI assistant has direct access to Arena.ai or the user's local files.

6. DEVELOPMENT STAGES

Stages 1–4

These stages are recorded as completed in the project plan. Do not assume every feature is fully implemented or tested without checking the latest source files.

Stage 5 — Character Systems and Collection

The next major gameplay development focus is the character system.

Priorities include:

- Character ownership and collection.
- Character recruitment.
- Character levels and stats.
- Four unique skills per character.
- Character-specific normal attacks.
- Skins and transformations.
- Replaceable 3D character models.
- One Piece as the first fully developed Anime world.

The architecture should be reusable for the remaining Anime worlds.

Stage 6 — Central City and Nexus Arena

Planned work includes:

- Central 3D city.
- 17 world portals.
- NPCs and services.
- Social meeting spaces.
- Nexus Arena.
- Initial 1v1 PvP system.

Stage 7 — Online and Backend

Planned work includes:

- Accounts.
- Cloud saves.
- Friends.
- Online status.
- Multiplayer instances.
- Co-op and communication systems.

These features must not be described as operational until implemented and tested with a real backend.

Stage 8 — Visual Quality and Release Preparation

Planned work includes:

- High-quality 3D models.
- Rigging and animations.
- Character and combat effects.
- Environment improvements.
- Lighting and weather.
- Audio.
- Mobile optimization.
- Android APK preparation.

7. IMPORTANT APPROVED REQUIREMENTS

The following requirements must be preserved:

- Android landscape gameplay.
- Third-person camera with 360-degree horizontal rotation.
- Vertical camera control and adjustable zoom.
- Original player avatar separate from Anime characters.
- Seventeen independent Anime worlds.
- Independent progression for each world.
- Character-specific normal attacks and four skills.
- Transformations are states of the same character, not separate characters.
- Two independent Nộ resources: Nộ duy trì and Nộ tích lũy.
- Central city connecting the worlds.
- Nexus Arena for cross-franchise PvP and social activities.
- Modular architecture and replaceable 3D assets.
- Preserve existing working code when modifying the game.

For exact details, consult "CURRENT_STATE.md" and "00_CORE/PROJECT_OVERVIEW.md".

8. UNDECIDED ITEMS

Do not invent final decisions for unresolved topics.

Examples include:

- Exact transformation resource costs and balance values.
- Final PvP stat-balancing method.
- Detailed implementation of some online features.
- Final content and technical specifications for every world.

Mark unresolved items as "UNDECIDED" and discuss them with the project owner.

9. IMPLEMENTATION RULES

When working with existing game files:

1. Inspect the supplied source files before editing.
2. Understand the current architecture and working systems.
3. Modify the existing project rather than rebuilding it from scratch without approval.
4. Do not remove working features unless explicitly approved.
5. Avoid unnecessary changes outside the requested task.
6. Keep character, world, skill, and progression data modular.
7. Clearly report changed files and implemented features.
8. Identify features that remain incomplete or untested.
9. Do not claim successful implementation without evidence or testing.

10. COMMUNICATION WITH THE PROJECT OWNER

The project owner prefers collaborative discussion before implementation.

AI assistants should:

- Explain technical concepts in understandable language.
- Ask only necessary clarification questions.
- Respect the owner's decisions.
- Distinguish confirmed requirements from suggestions.
- Provide detailed, ready-to-copy implementation prompts when requested.
- Avoid making major design decisions independently.

The project owner has final approval over all changes.

11. HANDOVER CHECKLIST

Before continuing work, the receiving AI should:

- [ ] Read the required documentation.
- [ ] Understand the 17-world structure.
- [ ] Understand the character and transformation systems.
- [ ] Understand the current development stage.
- [ ] Identify confirmed decisions and undecided topics.
- [ ] Check the latest source files before implementation.
- [ ] Confirm the next task with the project owner.

12. HANDOVER PRINCIPLE

Continue from the latest confirmed project state.

Preserve approved decisions, existing working systems, and the long-term vision of UNBOUND ANIME 2.

Never silently replace the owner's design with a different concept.

The project owner has final authority.
