CURRENT STATE — UNBOUND ANIME 2

Document purpose: This file records the current authoritative project state for UNBOUND ANIME 2 and the UNBOUND AI BRAIN knowledge repository.

Last updated: 2026-12-10
Project status: IN PROGRESS
Owner authority: The project owner has final approval over all design and implementation decisions.

---

1. PROJECT IDENTITY

- Project name: UNBOUND ANIME 2
- Type: 3D Open-World Anime Action RPG
- Core concept: A shared Anime gaming experience featuring 17 Anime franchises, character collection, exploration, combat, progression, transformations and cross-franchise PvP in a dedicated arena.
- Main platform target: Android mobile, landscape orientation.
- Additional platform: Desktop browser.
- Camera: Third-person camera, 360-degree horizontal rotation, vertical look and adjustable zoom.
- Main development priority: Mobile performance, modular architecture and replaceable 3D assets.

UNBOUND ANIME 2 is a standalone project. Do not confuse it with the older One Piece Fruit project.

---

2. THE 17 ANIME WORLDS

The project includes these 17 worlds:

1. One Piece
2. Demon Slayer / Kimetsu no Yaiba
3. Dragon Ball
4. Jujutsu Kaisen
5. Hunter x Hunter
6. Black Clover
7. Sword Art Online
8. Blue Lock
9. Kaiju No. 8
10. Solo Leveling
11. Chainsaw Man
12. Frieren: Beyond Journey’s End
13. Death Note
14. JoJo’s Bizarre Adventure
15. The Eminence in Shadow
16. Goblin Slayer
17. Sailor Moon

Each world is designed to have independent progression, levels, quests, bosses, currencies, items, equipment, exploration and character collection.

Worlds should be loaded or streamed separately instead of loading all 17 simultaneously.

---

3. CORE WORLD STRUCTURE

3.1 Training World

- Players begin with an original customizable character.
- The training world teaches movement, camera control, running, jumping, dodging, target locking, normal attacks, combos, skills and counterattacks.
- Players progress to level 50.
- A training Boss tests whether players understand the combat system.
- Defeating the Boss unlocks all 17 Anime worlds simultaneously.
- Players can retry the Boss after practicing.
- Progress must be saved and must not reset when changing worlds.

3.2 The 17 Anime Worlds

After unlocking the worlds:

- Players can travel freely between them.
- Each world has Solo and Online modes.
- Solo mode is a private instance.
- Online mode is a shared instance with other players in the same world.
- Ordinary worlds remain franchise-isolated.
- Anime characters cannot freely enter other franchises' worlds.
- Multiple instances may exist for the same world.

3.3 Central City

The central city is a separate, explorable 3D hub, not merely a menu.

It is intended to contain:

- 17 world portals.
- NPCs and shops.
- Training facilities.
- Player services.
- Social meeting areas.
- Access to Nexus Arena.

---

4. PLAYER AND CHARACTER SYSTEM

4.1 Original Player Character

- Every player starts with an original customizable avatar.
- The original avatar can be used in all 17 worlds.
- Players can customize appearance without changing combat statistics.
- Multiple appearance presets are supported.
- Presets should support saving, loading, editing, overwriting and deleting.

4.2 Anime Characters

- Anime characters are separately collectible characters.
- Each has their own appearance, combat identity and unique moveset.
- Anime characters are restricted to their corresponding franchise worlds during ordinary gameplay.
- Players can switch between their original avatar and owned Anime characters where allowed.

4.3 Skins

- A skin changes the appearance or outfit of an owned character.
- A skin is not a separate character.
- Character ownership and skin ownership must be handled separately.

4.4 Character Recruitment

Planned recruitment methods include:

- Boss drops.
- Quests.
- World events.
- Material exchanges.
- World-specific summoning systems.
- Dedicated story quests and trials for rare or special characters.

Recruitment methods should reflect the identity of each Anime franchise instead of using one generic system for every world.

---

5. COMBAT, SKILLS AND TRANSFORMATIONS

5.1 Combat

The combat design includes:

- Normal attacks.
- Combos.
- Four unique skills per character.
- Dodge and movement.
- Target locking.
- Enemy and Boss attack patterns.
- Counterattacks and opportunities to punish enemy openings.

Each character should have a recognizable combat identity.

5.2 Forms and Transformations

- Forms are states of the same character, not duplicate characters.
- Each form can change appearance, animations, normal attacks, skills and visual effects.
- Forms can have different strengths, weaknesses and resource requirements.
- Transformations are activated during combat when requirements are met.

5.3 Nộ System

The confirmed design uses two separate resource pools:

1. Nộ duy trì: Drains while a character remains transformed. Damage cannot refill this pool. When depleted, the character automatically returns to base form. Manual reversion is allowed.
2. Nộ tích lũy: Records Nộ earned through damage dealt for the next transformation. It remains separate from the current maintenance pool.

The exact numerical balance remains subject to future testing.

Still undecided: Whether direct transformation from one form into another should be allowed, or whether the character must return to base form first.

---

6. NEXUS ARENA — ĐẤU TRƯỜNG GIAO THOA

Nexus Arena is a separate cross-franchise PvP and social hub.

It is the designated exception to the ordinary franchise-world restrictions.

Approved social activities:

1. Spectate live battles without participating.
2. Organize player-created tournaments.
3. Challenge friends.
4. Showcase characters, outfits and titles.
5. Take photos with other players.
6. Meet other players and find teammates.

Planned development:

- Main plaza.
- 1v1 PvP first.
- Future 2v2, 3v3 and team battles.
- Spectator areas.
- Challenge requests.
- Rankings, titles and champion boards.
- Player profiles.
- Friend and co-op systems.
- Future guilds and events.
- Safety features such as blocking, reporting and message controls.

Still undecided: Final PvP stat-balancing model. The options include equalized stats, preserving canon power differences, or preserving character identity while normalizing stats. No option has been approved as final.

Online features must not be presented as functional until a real backend has been implemented and tested.

---

7. DEVELOPMENT ROADMAP

The project roadmap has eight stages.

Stage 1 — Foundations

Design scope includes:

- 3D world foundation.
- Character foundation.
- Camera and movement.
- Core architecture.

Stage 2 — Combat

Design scope includes:

- Normal attacks.
- Combos.
- Skills.
- Nộ system.
- Transformations.

Stage 3 — Training World

Design scope includes:

- Tutorial.
- NPCs.
- Quests.
- Enemies.
- Level progression.
- Level-50 training Boss.

Stage 4 — Architecture for 17 Anime Worlds

Design scope includes:

- Separate world architecture.
- Independent world progression.
- World-specific systems.
- World loading and isolation.

Important status note for Stages 1–4: The owner previously stated that these stages were completed at the design/roadmap level. Their actual implementation status must be verified against the current game source code and test evidence. Do not automatically mark them as production-complete.

Stage 5 — Character Systems and Collection

Planned:

- Character recruitment and ownership.
- Character levels and statistics.
- Four unique skills per character.
- Skins.
- Forms and transformations.
- Complete the One Piece world as the first reusable character-system model.
- Prepare replaceable GLB/GLTF assets so gameplay does not need to be rewritten when models are upgraded.

Stage 6 — Central City and Nexus Arena

Planned:

- 17 portals.
- Shops, NPCs and services.
- Central 3D plaza.
- Nexus Arena.
- Spectator areas.
- Initial 1v1 PvP.
- Architecture prepared for future team modes and social activities.

Stage 7 — Online and Social Systems

Planned:

- Accounts.
- Cloud saves.
- Friends.
- Friend requests.
- Online status.
- Co-op invitations.
- Chat.
- Multiplayer instances.
- Online social features.

Do not claim these systems are operational until implemented with a real backend and tested.

Stage 8 — Graphics Upgrade and Android APK

Planned:

- High-quality 3D character models.
- Rigging and animations.
- Visual effects.
- Environments.
- Lighting.
- Weather.
- Audio.
- Performance optimization.
- Android APK preparation.

---

8. UNBOUND AI BRAIN — CURRENT REPOSITORY STATUS

8.1 Repository Decisions

- Brain repository: "UNBOUND-ANIME-2-BRAIN"
- Repository owner/account: "daominhquyen03-stack"
- Visibility: Public — confirmed by owner.
- Game source repository: Separate repository planned.
- Game repository visibility: Not yet decided.

8.2 Completed Setup Actions

- [x] Separate brain and game repositories selected.
- [x] Brain repository name selected.
- [x] Public visibility selected.
- [x] GitHub brain repository created.
- [x] Starter ZIP uploaded.
- [x] Starter ZIP extracted through GitHub Actions.
- [x] Extraction workflow completed successfully.
- [x] Initial knowledge-base files and folders appeared in the repository.

8.3 Current Knowledge-Base Limitations

The initial starter pack is a framework, not a complete project knowledge base.

Detailed specifications, character records, world records, technical documentation, implementation evidence and decision history still need to be developed and maintained.

A successful ZIP extraction does not mean the entire AI brain is complete.

---

9. CURRENT PRIORITIES

Work should continue in this order:

1. Update "CURRENT_STATE.md" to reflect the actual repository setup and project status.
2. Complete "PROJECT_OVERVIEW.md".
3. Expand the eight-stage "ROADMAP.md".
4. Add detailed game design specifications.
5. Record the 17 Anime worlds and their individual systems.
6. Document character, combat, skills, forms and Nộ systems.
7. Complete Nexus Arena documentation.
8. Record approved decisions and unresolved discussions separately.
9. Maintain development history, implementation status and test evidence.
10. Prepare clear AI onboarding and handover instructions.

---

10. STATUS AND DECISION RULES

Every important feature must distinguish between design status and implementation status.

Design status

- "CONFIRMED"
- "IN PROGRESS"
- "DISCUSSION"
- "PROPOSED"
- "BLOCKED"
- "COMPLETED"

Implementation status

- "NOT_STARTED"
- "IN_PROGRESS"
- "IMPLEMENTED_UNVERIFIED"
- "TESTED"
- "COMPLETED"

A design being confirmed does not mean it has been implemented.

A feature being implemented does not mean it has passed testing.

Only the owner can approve final project decisions.

AI assistants must not silently turn proposals or discussions into confirmed specifications.

---

11. AI WORKING RULES

Every AI system helping with UNBOUND ANIME 2 must:

1. Read "README_AI.md" first.
2. Read this "CURRENT_STATE.md".
3. Read relevant specifications before changing or implementing features.
4. Respect confirmed owner decisions.
5. Preserve existing working features unless explicitly instructed otherwise.
6. Inspect the current source code before modifying it.
7. Prefer modular, maintainable architecture.
8. Prioritize Android/mobile performance.
9. Use replaceable placeholders when final 3D assets are unavailable.
10. Never claim a feature is complete without appropriate implementation and test evidence.
11. Keep proposed ideas separate from approved decisions.
12. Update relevant documentation and handover records after completed work.

Roles

- Project owner: Final authority for all decisions.
- ChatGPT: Long-term project planning, architecture, documentation and context support.
- Arena AI: Implementation assistant for explicitly assigned development tasks.
- Other AI systems: May assist when given the appropriate repository access, onboarding instructions and relevant project documents.

AI systems do not automatically share memory. They must read the repository or receive the relevant documents through an available access method.

---

12. PUBLIC REPOSITORY SECURITY

Because the brain repository is Public:

- Never store passwords.
- Never store API keys, access tokens or credentials.
- Never store private personal information.
- Never store private conversations or confidential account data.
- Do not assume that Public means every AI automatically reads or updates the repository.
- Public reading access does not grant write access.
- Repository modifications remain controlled by GitHub permissions.

---

13. CURRENT OVERALL STATUS

- UNBOUND ANIME 2: IN PROGRESS.
- Game design and roadmap: Ongoing documentation and refinement.
- Stages 1–4: Reported complete at design/roadmap level; implementation verification pending.
- Stage 5: Planned next development stage.
- UNBOUND AI BRAIN repository: Created and initialized successfully.
- Starter knowledge base: Uploaded and extracted successfully.
- Detailed knowledge documentation: IN PROGRESS.
- Game source repository: Not yet established in the current recorded setup.
- Online/backend implementation: Must be verified separately; do not assume it is complete.

---

14. NEXT HANDOVER

The next AI or development session should:

1. Read "README_AI.md".
2. Read this file.
3. Review "PROJECT_OVERVIEW.md" and "ROADMAP.md".
4. Identify which detailed specifications are already documented and which remain incomplete.
5. Continue expanding the knowledge base without changing approved decisions.
6. Ask the owner before resolving any undecided design issue.

The immediate priority is to build a complete, accurate and maintainable knowledge base for UNBOUND ANIME 2, so that different AI systems can continue the same project without losing its decisions, architecture or development history.
