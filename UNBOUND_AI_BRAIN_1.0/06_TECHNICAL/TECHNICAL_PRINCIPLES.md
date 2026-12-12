TECHNICAL PRINCIPLES — UNBOUND ANIME 2

1. PURPOSE

This document defines the technical principles and development rules for UNBOUND ANIME 2.

All AI assistants, implementation tools, and developers working on the project should follow these principles.

The main objective is to build a modular, expandable, maintainable 3D Anime open-world action RPG while preserving existing working systems.

The project owner has final authority over technical decisions.

2. CURRENT TECHNOLOGY DIRECTION

The current development direction includes:

- Three.js for 3D rendering.
- HTML for the browser-based game.
- JavaScript for gameplay and system logic.
- Android mobile devices as the primary target.
- Landscape orientation for mobile gameplay.
- Desktop browser compatibility as an additional target.

The architecture may evolve when necessary, but major technology changes require project owner approval.

Do not assume that a proposed technology has already been adopted.

3. PRESERVE EXISTING WORKING CODE

<badge color="success">Critical rule</badge>

The existing project must be preserved when implementing new features.

Before modifying code:

1. Read the supplied source files.
2. Understand the current project structure.
3. Identify existing systems and dependencies.
4. Determine which files need modification.
5. Preserve unrelated working functionality.

Implementation tools must not rebuild the entire game from scratch unless the project owner explicitly approves it.

Avoid:

- Deleting existing working systems.
- Replacing the entire HTML file unnecessarily.
- Removing existing gameplay features.
- Rewriting unrelated code.
- Changing approved controls without permission.
- Replacing existing systems with nonfunctional placeholders.

When a feature needs substantial restructuring, explain the reason and proposed changes first.

4. MODULAR ARCHITECTURE

The game should use modular architecture.

Major systems should be separated logically so that one feature can be improved without unnecessarily changing other features.

Recommended system boundaries include:

- Player system.
- Camera system.
- Input and control system.
- Combat system.
- Skill system.
- Character system.
- Character collection system.
- Transformation system.
- Inventory system.
- Equipment system.
- Quest system.
- Enemy and Boss system.
- World system.
- World portal system.
- Central city system.
- Nexus Arena system.
- UI system.
- Audio system.
- Save system.
- Online and backend system.

These are logical architecture boundaries. Their exact file organization should follow the existing source code and approved implementation plan.

5. DATA-DRIVEN DESIGN

Where practical, separate configurable game data from core gameplay logic.

Examples include:

Character data

- Character ID.
- Name.
- Anime world.
- Base stats.
- Level.
- Skills.
- Model reference.
- Animation references.
- Available skins.
- Available transformations.

Skill data

- Skill ID.
- Skill name.
- Damage.
- Cooldown.
- Range.
- Resource cost.
- Unlock requirements.
- Animation reference.
- Visual effect reference.

World data

- World ID.
- World name.
- Environment references.
- Enemies.
- Bosses.
- Quests.
- Rewards.
- Progression settings.
- Loading configuration.

Item data

- Item ID.
- Item name.
- Item type.
- Rarity.
- Effects.
- Acquisition method.

Avoid hardcoding large amounts of character, skill, item, and world configuration directly into unrelated gameplay functions.

6. SEPARATE ANIME WORLDS

UNBOUND ANIME 2 contains 17 independent Anime worlds.

The technical architecture should support each world as a separate module.

Requirements:

- Each world has its own content.
- Each world has independent progression.
- Each world has its own enemies and Bosses.
- Each world can have its own quests and rewards.
- Each world can have its own character recruitment systems.
- Each world can be loaded independently.
- Switching worlds must preserve the previous world's progress.

Do not merge all 17 worlds into one continuous world.

7. RESOURCE LOADING AND MEMORY MANAGEMENT

The game targets Android mobile devices, so resource management is important.

The architecture should avoid loading unnecessary content.

Principles:

- Load resources required by the current area.
- Avoid loading all 17 worlds simultaneously.
- Reuse shared assets where appropriate.
- Release unused resources when safe.
- Avoid duplicate copies of large assets.
- Optimize textures and 3D models.
- Use appropriate loading screens or transitions.
- Handle loading failures gracefully.

Resource unloading must not accidentally destroy assets still being used by other systems.

8. CHARACTER AND MODEL ARCHITECTURE

The character system should be independent from the visual model implementation.

Where practical, character gameplay data should not depend on one specific 3D model file.

The architecture should support replaceable:

- GLB models.
- GLTF models.
- Textures.
- Materials.
- Skeletons and rigs.
- Animations.
- Visual effects.

Replacing a character model should not require rebuilding character ownership, progression, skills, or other unrelated gameplay systems.

Character-specific animations must reflect the character's abilities.

Example: Luffy's normal attacks should represent his stretching abilities instead of generic punching animations.

9. COMBAT AND SKILL ARCHITECTURE

Combat logic should be modular and reusable.

Core systems should support:

- Normal attacks.
- Combos.
- Four unique skills per character.
- Skill cooldowns.
- Skill damage.
- Skill range.
- Resource costs.
- Dodge.
- Target locking.
- Enemy attack patterns.
- Boss mechanics.
- Counterattacks.

Character-specific differences should be configurable and supported by the animation and visual effect systems.

Avoid creating four identical generic skills and merely changing their colors or names.

10. TRANSFORMATION ARCHITECTURE

Transformations are states of the same character.

The system should support changes to:

- Appearance.
- Normal attacks.
- Skills.
- Animations.
- Visual effects.
- Combat attributes.

Preserve the two independent transformation resources.

Nộ duy trì

- Drains during transformation.
- Cannot be replenished by damage dealt.
- Causes automatic reversion when empty.
- Supports manual reversion.

Nộ tích lũy

- Accumulates through damage dealt.
- Remains independent from Nộ duy trì.
- Can continue accumulating during transformation.
- Is stored for subsequent transformation use.

Do not merge these two resources into one bar or one calculation.

Exact numerical values remain configurable and subject to future balancing.

11. MOBILE INPUT AND CAMERA

The primary target is Android mobile in landscape orientation.

The input architecture should support:

- Virtual joystick movement.
- Touch-based camera rotation.
- Vertical camera look.
- Adjustable camera zoom.
- Normal attack button.
- Four skill buttons.
- Dodge.
- Transformation controls.
- Shift-lock control according to the approved UI direction.

Camera requirements:

- Third-person perspective.
- 360-degree horizontal rotation.
- Vertical camera adjustment.
- Adjustable zoom from far to close.
- First-person view at the maximum close zoom.
- Ability to move back out of first-person view.

Controls must be tested on actual touch input.

Do not accidentally reverse horizontal and vertical joystick behavior.

12. USER INTERFACE PRINCIPLES

The UI should be suitable for mobile landscape gameplay.

Principles:

- Keep essential combat controls accessible.
- Avoid unnecessary large panels.
- Keep HP and EXP displays compact.
- Place the quest panel in the approved location.
- Make important buttons easy to tap.
- Avoid overlapping controls.
- Preserve screen visibility.
- Ensure the interface adapts to different mobile screen sizes.

The current UI should be improved without unnecessarily removing existing functionality.

13. SAVE AND PROGRESSION ARCHITECTURE

Player progression should be structured to support reliable persistence.

Important data may include:

- Original avatar configuration.
- Character ownership.
- Character progression.
- World progression.
- Inventory.
- Equipment.
- Quests.
- Currency.
- Settings.
- Unlocks.

Each Anime world's progression must remain independent.

The save architecture should be designed so that future cloud synchronization can be added without redesigning every gameplay system.

Do not claim cloud saves are operational until a real backend has been implemented and tested.

14. ONLINE AND MULTIPLAYER ARCHITECTURE

Online features are planned for Stage 7.

Future systems may include:

- Accounts.
- Player profiles.
- Cloud saves.
- Friends.
- Online status.
- Shared instances.
- Co-op.
- Nexus Arena PvP.
- Social communication.

The architecture should distinguish between:

- Local single-player gameplay.
- Local testing simulations.
- Real online multiplayer.

A simulated player or local interface must never be presented as a real connected player.

Security-sensitive account and player data must be handled by appropriate backend systems.

15. PERFORMANCE AND OPTIMIZATION

Performance is especially important for Android devices.

Priorities include:

- Efficient rendering.
- Optimized 3D assets.
- Appropriate texture sizes.
- Controlled draw calls.
- Efficient animation updates.
- Resource loading management.
- Memory management.
- Avoiding unnecessary calculations.
- Testing on real mobile hardware.

Visual quality should be improved without making the game unusable on the target devices.

16. ERROR HANDLING AND STABILITY

Implementation should consider:

- Missing assets.
- Failed resource loading.
- Invalid configuration data.
- Unexpected player input.
- Scene transitions.
- Character switching.
- World switching.
- Save failures.
- Network failures in future online systems.

Errors should be handled without unnecessarily crashing the entire game.

Avoid hiding errors in ways that make debugging impossible.

17. TESTING REQUIREMENTS

After modifying the project:

1. Confirm the game still starts.
2. Check the modified feature.
3. Test important related systems.
4. Check mobile landscape layout.
5. Test touch controls when relevant.
6. Check for JavaScript errors.
7. Verify that existing working features still work.
8. Report anything that remains incomplete or untested.

Do not mark a feature complete merely because code was generated.

18. IMPLEMENTATION WORKFLOW

All implementation tasks should follow this process:

1. Understand the requested feature.
2. Read relevant project documentation.
3. Inspect the existing source code.
4. Identify the smallest safe implementation scope.
5. Explain important changes when necessary.
6. Modify the existing project.
7. Test the result.
8. Report modified files.
9. Report completed and incomplete functionality.
10. Update documentation when approved decisions change.

The project owner decides whether the implementation is accepted.

19. SECURITY AND DATA PROTECTION

Never place the following in a public repository:

- Passwords.
- API keys.
- Authentication tokens.
- Private credentials.
- Sensitive personal information.

Use appropriate environment variables or secure configuration methods for future backend integrations.

Do not expose private player data through public files.

20. TECHNICAL DECISION CONTROL

AI assistants and implementation tools must distinguish:

- Approved technical decisions.
- Existing implementation facts.
- Proposed improvements.
- Unresolved technical questions.

Do not silently introduce a new framework, backend, architecture, or major dependency.

Major technical changes require project owner approval and should be recorded in "08_DECISIONS/DECISION_LOG.md".

21. FINAL TECHNICAL PRINCIPLE

Build UNBOUND ANIME 2 as a modular, expandable, stable 3D Anime action RPG.

Preserve existing working systems, develop features in controlled stages, keep the 17 Anime worlds independent, and ensure that new features can be added without repeatedly rebuilding the entire game.

The project owner has final authority over technical decisions.
