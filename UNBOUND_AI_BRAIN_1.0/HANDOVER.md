DEVELOPMENT ROADMAP — UNBOUND ANIME 2

1. ROADMAP PURPOSE

This document defines the development direction and major stages of UNBOUND ANIME 2.

The roadmap helps the project owner, AI assistants, and implementation tools understand:

- What the project is building.
- Which development stage is currently being worked on.
- What each stage is expected to deliver.
- Which systems depend on earlier stages.
- What must be tested before a stage is considered complete.

The project owner has final authority over all roadmap changes.

2. DEVELOPMENT PRINCIPLES

All development stages must follow these principles:

1. Preserve existing working systems.
2. Modify the current project instead of rebuilding it from scratch without approval.
3. Develop reusable and modular systems.
4. Keep the 17 Anime worlds independent.
5. Avoid loading all world resources simultaneously.
6. Separate gameplay data from core code whenever practical.
7. Prioritize Android landscape usability and performance.
8. Do not mark features complete without implementation evidence or testing.
9. Record important approved decisions in the project documentation.

3. STAGE OVERVIEW

Stage| Main Focus| Recorded Status
Stage 1| Initial foundation| Recorded as completed in project plan
Stage 2| Initial core systems| Recorded as completed in project plan
Stage 3| Core gameplay development| Recorded as completed in project plan
Stage 4| Initial gameplay and interface foundation| Recorded as completed in project plan
Stage 5| Character systems and collection| Planned / In Progress
Stage 6| Central city and Nexus Arena| Planned
Stage 7| Online systems and backend| Planned
Stage 8| Visual quality and release preparation| Planned

Important: Stages 1–4 are recorded as completed in the project plan. This does not automatically prove that every feature is fully implemented, stable, or tested in the current game build. Verify against the latest source files and actual gameplay.

---

4. STAGE 1 — INITIAL PROJECT FOUNDATION

Main objective

Establish the initial project foundation and prepare the game structure for further development.

General scope

- Establish the initial game project.
- Prepare the initial HTML and Three.js direction.
- Establish the basic game structure.
- Prepare the foundation for future gameplay systems.

Completion requirements

The initial project foundation should be usable as the starting point for later development.

Recorded status: Completed in project plan. Actual implementation details must be verified against the source files.

5. STAGE 2 — CORE GAME STRUCTURE

Main objective

Establish the basic structure required for the open-world Anime RPG.

General scope

- Establish the main gameplay structure.
- Prepare the player and world architecture.
- Establish the direction for camera and movement systems.
- Prepare the foundation for future combat and progression.

Completion requirements

The project should have a usable foundation that can be extended without replacing the entire architecture.

Recorded status: Completed in project plan. Actual implementation details must be verified against the source files.

6. STAGE 3 — GAMEPLAY FOUNDATION

Main objective

Develop the initial playable gameplay foundation.

General scope

- Player movement and control.
- Third-person camera direction.
- Basic world interaction.
- Initial combat foundation.
- Preparation for further gameplay systems.

Completion requirements

The existing game should provide a foundation for more advanced gameplay development.

Recorded status: Completed in project plan. Actual implementation details must be verified against the source files.

7. STAGE 4 — INITIAL INTERFACE AND GAMEPLAY REFINEMENT

Main objective

Establish and refine the initial playable interface and gameplay foundation.

Known interface and control requirements

- Android landscape interface.
- Third-person camera.
- 360-degree horizontal camera rotation.
- Vertical camera look.
- Adjustable camera zoom.
- Mobile joystick controls.
- Compact HP and EXP bars near the top-right.
- Small quest panel below the status bars.
- Avoid large unnecessary blue interface panels.
- Shift-lock button should replace the target-lock button according to the approved control direction.
- Fix reversed horizontal and vertical joystick behavior if present.

Completion requirements

The initial interface and control foundation should be suitable for continuing into the next development stage.

Recorded status: Completed in project plan. Individual requirements still need to be verified against the latest build.

---

8. STAGE 5 — CHARACTER SYSTEMS AND COLLECTION

<badge color="success">Next major development focus</badge>

Main objective

Build the character system and collection architecture, using the One Piece world as the first fully developed Anime world.

The architecture must be reusable for the remaining 16 worlds.

8.1 Character ownership and collection

Develop:

- Character collection interface.
- Character ownership data.
- Character selection.
- Character switching.
- Character recruitment.
- Character-specific progression.

The original player avatar must remain separate from collectible Anime characters.

8.2 Character progression

Develop:

- Character levels.
- Character stats.
- Experience and progression.
- Character-specific development.
- Configurable stat data.

8.3 Character combat

Each character should support:

- Character-specific normal attacks.
- Four unique skills.
- Individual skill animations.
- Individual visual effects.
- Damage configuration.
- Cooldown configuration.
- Range configuration.
- Unlock requirements.

Normal attacks must reflect the character's actual abilities rather than using generic animations.

8.4 Skin system

Develop a system where:

- One character can own multiple skins.
- Skins change appearance.
- Skins do not increase stats by default.
- The player can select owned skins.

Skins must not be treated as separate collectible characters.

8.5 Transformation system

Develop transformations as states of the same character.

The system must support:

- Different forms.
- Different appearances.
- Different normal attacks.
- Different skills.
- Different animations and visual effects.
- Different combat attributes.
- Transformation resource costs.

Preserve the two-part Nộ system:

Nộ duy trì

- Drains while transformed.
- Cannot be replenished by damage dealt.
- Automatically reverts when empty.
- Supports manual reversion.

Nộ tích lũy

- Builds from damage dealt.
- Remains separate from Nộ duy trì.
- Can accumulate while the character is transformed.
- Is stored for subsequent transformation use.

Exact numerical balance remains undecided until further design and testing.

8.6 Replaceable 3D character models

Prepare the architecture to support replaceable:

- GLB / GLTF character models.
- Character rigs.
- Animations.
- Materials and textures.
- Visual effects.

Replacing a character model should not require rebuilding the entire character system.

8.7 One Piece as the first complete world

Use One Piece to validate the reusable character and world architecture.

The first implementation should establish a reliable pattern that can later be adapted to the other Anime worlds.

Stage 5 completion requirements

- Character ownership and selection work.
- Character progression data works.
- Character-specific normal attacks work.
- Four skills can be configured per character.
- Skin selection works.
- Transformation architecture works.
- Character models can be replaced without rebuilding core systems.
- One Piece provides a working example of the architecture.

---

9. STAGE 6 — CENTRAL CITY AND NEXUS ARENA

Main objective

Build the central 3D city connecting the Anime worlds and establish the Nexus Arena as a cross-franchise PvP and social area.

9.1 Central city

Develop:

- Central city environment.
- Seventeen Anime world portals.
- NPCs.
- Shops and services.
- Training facilities.
- Social meeting spaces.
- Access to Nexus Arena.

The central city must be a separate area from the individual Anime worlds.

9.2 World portals

Each portal should connect to its corresponding Anime world.

The portal system should support:

- World selection.
- World entry.
- World exit.
- Independent world loading.
- Preservation of each world's progression.

9.3 Nexus Arena

Develop the cross-franchise arena where characters from different Anime worlds can fight.

Initial priority:

- 1v1 PvP.

Future planned modes:

- 2v2.
- 3v3.
- Team battles.
- Player tournaments.

The final PvP stat-balancing method remains undecided.

9.4 Nexus Arena social systems

Preserve these six approved activities:

1. Watch live battles without participating.
2. Organize player tournaments.
3. Challenge friends.
4. Showcase characters, outfits, and titles.
5. Take photos.
6. Meet players and find teammates.

Additional planned systems may include:

- Spectator areas.
- Rankings and titles.
- Player profiles.
- Friend and team features.
- Events.
- Future guild systems.
- Communication and safety controls.

Stage 6 completion requirements

- Central city is accessible.
- World portals can connect to their respective worlds.
- Nexus Arena can be entered.
- Initial 1v1 arena architecture is established.
- The social hub foundation is prepared.

---

10. STAGE 7 — ONLINE SYSTEMS AND BACKEND

Main objective

Develop real online functionality and persistent player data.

Planned systems

- Account registration and login.
- Player profiles.
- Cloud saves.
- Cross-device save synchronization.
- Friends.
- Online status.
- Shared multiplayer instances.
- Co-op gameplay.
- Multiplayer communication.
- Player interaction and social features.

Technical requirements

- Use a real backend.
- Persist important player data.
- Protect account information.
- Handle connection failures.
- Avoid losing player progress.
- Test synchronization and multiplayer behavior.

Important rule

A user interface that looks like an online system is not proof of a working online system.

Do not claim that accounts, multiplayer, cloud saves, or friends are operational until real backend functionality has been implemented and tested.

Stage 7 completion requirements

The online systems must work with real accounts, real persistent data, and tested multiplayer connections.

---

11. STAGE 8 — VISUAL QUALITY AND RELEASE PREPARATION

Main objective

Improve the game's visual quality, performance, content, and readiness for distribution.

11.1 Character graphics

- High-quality 3D Anime character models.
- Accurate character proportions and appearance.
- Character rigging.
- Detailed animations.
- Character-specific combat effects.
- Transformation effects.

11.2 World graphics

- Detailed environments.
- Better terrain and buildings.
- Improved materials and textures.
- Lighting.
- Weather.
- Environmental effects.
- World atmosphere.

11.3 Combat presentation

- Improved skill effects.
- Better impact effects.
- Improved Boss animations.
- Transformation presentation.
- Better combat feedback.

11.4 Audio

- Background music.
- Environment sounds.
- Combat sounds.
- Skill sounds.
- Character voice and effects where appropriate.

11.5 Optimization

- Android performance optimization.
- Memory management.
- Resource loading optimization.
- Reduce unnecessary draw calls.
- Optimize 3D assets.
- Improve loading times.
- Test on real mobile devices.

11.6 Release preparation

- Final gameplay testing.
- Interface testing.
- Performance testing.
- Bug fixing.
- Android APK preparation.
- Desktop browser compatibility testing where practical.

Stage 8 completion requirements

The game should reach the agreed visual and performance quality, pass the required tests, and be prepared for release on the intended platforms.

---

12. STAGE DEPENDENCIES

The major development sequence is:

1. Initial foundation — Stages 1–4.
2. Character systems and collection — Stage 5.
3. Central city and Nexus Arena — Stage 6.
4. Online systems and backend — Stage 7.
5. Visual quality and release preparation — Stage 8.

Some work may overlap when approved, but later systems should respect the architecture and dependencies of earlier systems.

13. HOW TO MARK A STAGE COMPLETE

A stage must not be marked complete merely because:

- A prompt was written.
- An AI said the work was completed.
- A feature appears in the interface.
- A code file was generated.
- A system has not yet been tested.

Before marking a stage or feature complete:

1. Check the actual source files.
2. Confirm the requested feature exists.
3. Run the game.
4. Test the feature.
5. Check for regressions in existing systems.
6. Record remaining issues.
7. Obtain project owner approval where required.

Use the project status rules in "07_PROGRESS/STATUS_RULES.md".

14. ROADMAP CHANGE CONTROL

The roadmap can evolve as the project develops.

However:

- The project owner must approve major changes.
- New features should be assigned to an appropriate stage.
- Existing approved requirements must be preserved.
- Unresolved decisions must remain marked as "UNDECIDED".
- Completed work must be supported by implementation and testing evidence.
- Important changes should be recorded in "08_DECISIONS/DECISION_LOG.md".

15. OVERALL ROADMAP GOAL

Develop UNBOUND ANIME 2 from its initial playable foundation into a modular 3D Anime open-world action RPG with 17 independent worlds, collectible characters, unique combat systems, transformations, a central city, cross-franchise PvP, social features, real online functionality, and high-quality graphics.

The long-term goal is to expand the game without repeatedly rebuilding its core architecture.
