PROJECT OVERVIEW — UNBOUND ANIME 2

1. PROJECT IDENTITY

Project Name: UNBOUND ANIME 2
Project Type: 3D Open-World Anime Action RPG
Main Platform: Android Mobile (Landscape)
Additional Platform: Desktop Browser
Development Status: IN PROGRESS
Project Owner: User — Final Decision Authority

UNBOUND ANIME 2 is a standalone 3D open-world Anime Action RPG that brings multiple Anime franchises together through separate explorable worlds, character collection, action combat, progression, transformations, and a shared cross-franchise PvP and social area.

This project is independent from the older One Piece Fruit project. The two projects must never be confused or merged.

2. CORE VISION

The goal is to create a large Anime game where players can:

- Explore 17 separate Anime worlds.
- Collect and use characters from different Anime franchises.
- Fight enemies, complete quests, defeat Bosses, and earn rewards.
- Level up characters and develop their combat abilities.
- Unlock and use character-specific transformations.
- Customize their original player avatar.
- Travel between worlds while preserving individual world progress.
- Meet other players and participate in cross-franchise battles.

The game should combine open-world exploration, action combat, character collection, and long-term progression.

3. THE 17 ANIME WORLDS

The project includes exactly 17 planned Anime worlds:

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
12. Frieren: Beyond Journey's End
13. Death Note
14. JoJo's Bizarre Adventure
15. The Eminence in Shadow
16. Goblin Slayer
17. Sailor Moon

Each world should have its own environment, enemies, quests, Bosses, progression, rewards, and character recruitment systems.

Worlds must be designed as independent modules. The game should load only the resources needed for the current world instead of loading all 17 worlds simultaneously.

4. PLAYER CHARACTER AND ANIME CHARACTERS

4.1 Original Player Avatar

Players begin with an original character that does not belong to any Anime franchise.

The original avatar:

- Can be customized by the player.
- Can be used across all 17 worlds.
- Has its own progression and equipment systems.
- Can be selected again at any time.
- Is separate from collectible Anime characters.

4.2 Collectible Anime Characters

Players can recruit characters belonging to the 17 Anime franchises.

Examples:

- Luffy belongs to One Piece.
- Tanjiro belongs to Demon Slayer.
- Goku belongs to Dragon Ball.

Anime characters are normally restricted to their own franchise worlds. The Nexus Arena is the special exception where characters from different franchises can fight each other.

Character skins are alternate appearances of the same character, not separate characters. Skins should not increase character stats by default.

5. WORLD PROGRESSION

Each Anime world has independent progression.

For example:

- One Piece: Level 35.
- Demon Slayer: Level 12.

Switching to another world must not reset the previous world's progress.

Each world can have its own:

- Levels and experience.
- Quests and missions.
- Enemies and Bosses.
- Currency and materials.
- Equipment and rewards.
- Character recruitment.
- Exploration and unlock systems.

The first world planned for full development is One Piece. Its systems should provide a reusable foundation for other worlds.

6. TRAINING WORLD AND WORLD UNLOCKING

The player begins with the original avatar in a training experience.

The training experience teaches:

- Movement and camera controls.
- Normal attacks and combos.
- Dodging and combat movement.
- Target locking.
- Skills and counterattacks.
- Boss combat.

The player progresses through the training experience until reaching Level 50.

At Level 50, a trial Boss becomes available. Defeating this Boss unlocks access to all 17 Anime worlds.

The trial can be attempted again if the player fails.

7. COMBAT SYSTEM

The combat system is inspired by modern action RPG gameplay.

Core combat features:

- Character-specific normal attacks.
- Combos.
- Four unique skills per character.
- Dodging.
- Target locking.
- Enemy attack patterns.
- Boss mechanics.
- Counterattacks.
- Character-specific animations and visual effects.

Normal attacks must match the character's identity. For example, Luffy's attacks should use his stretching abilities rather than generic punching animations.

Character skills, damage, cooldowns, ranges, and unlock requirements should be configurable separately from core gameplay code whenever practical.

8. TRANSFORMATION SYSTEM

Transformations are different states of the same character, not separate collectible characters.

Example: Luffy can have:

- Base Form.
- Gear 2.
- Gear 4.
- Gear 5.

A transformation may change:

- Character appearance.
- Normal attacks.
- Four skills.
- Animations.
- Visual effects.
- Combat attributes.

8.1 Two-Part Nộ System

The transformation system uses two independent resources:

Nộ duy trì

- Drains while the character remains transformed.
- Cannot be replenished by dealing damage.
- Automatically returns the character to base form when empty.
- Allows manual reversion through the transformation button.

Nộ tích lũy

- Accumulates through damage dealt.
- Can continue accumulating while transformed.
- Is stored separately from the maintenance resource.
- Is used for subsequent transformation activation.

Transformation costs can vary depending on the form's strength and rarity.

Exact numerical balance values remain subject to future testing and decisions.

9. CENTRAL CITY

The central city is a separate 3D hub connecting the 17 Anime worlds.

It is planned to contain:

- 17 world portals.
- NPCs and services.
- Shops and character-related services.
- Training facilities.
- Social meeting spaces.
- Access to the Nexus Arena.

The city should function as a central meeting and navigation area.

10. NEXUS ARENA — CROSS-FRANCHISE PvP AND SOCIAL HUB

The Nexus Arena is a separate area where characters from different Anime franchises can interact and fight.

It is both a PvP arena and a social hub.

Approved social activities include:

1. Watching live battles without participating.
2. Organizing player tournaments.
3. Challenging friends.
4. Showing characters, outfits, and titles.
5. Taking photos.
6. Meeting players and finding teammates.

Planned combat modes include:

- 1v1.
- 2v2.
- 3v3.
- Team battles.

The initial development priority is 1v1.

PvP stat balancing rules have not yet been finalized. Do not assume that equalized stats, canon power, or another specific balancing method has been approved.

11. CHARACTER RECRUITMENT

Character recruitment should support multiple methods:

- Boss drops.
- Story quests.
- Special challenges.
- Material exchanges.
- Events.
- World-specific summoning systems.
- Dedicated trials for rare characters.

Recruitment methods should reflect the identity of each Anime franchise.

For example, Blue Lock can use football challenges, while Death Note can use investigation-based gameplay.

12. TECHNICAL AND DEVELOPMENT PRINCIPLES

The game should prioritize:

- Modular architecture.
- Reusable gameplay systems.
- Separate data and configuration.
- Replaceable 3D character models.
- Replaceable animations and visual effects.
- Independent world loading.
- Android performance.
- Landscape mobile controls.
- Desktop browser compatibility where practical.

The initial implementation workflow uses Three.js and HTML.

The game should be developed by improving the existing working project files rather than rebuilding everything from scratch without approval.

Online systems must not be described as operational until real backend implementation and testing have confirmed that they work.

13. DEVELOPMENT ROADMAP

Stage 1–4

Initial foundation and core systems. These stages are recorded as completed in the project plan; actual implementation status must be evaluated against the latest source files and tests.

Stage 5 — Character Systems and Collection

- Character ownership and recruitment.
- Character progression and stats.
- Four character-specific skills.
- Skins and transformations.
- Replaceable 3D character models.
- One Piece as the first fully developed world.

Stage 6 — Central City and Nexus Arena

- Central city environment.
- World portals.
- NPCs and services.
- Social plaza.
- Nexus Arena.
- Initial 1v1 PvP foundation.

Stage 7 — Online and Backend

- Accounts.
- Cloud saves.
- Friends.
- Online status.
- Multiplayer instances.
- Co-op and communication systems.

Stage 8 — Visual Quality and Release Preparation

- High-quality 3D models.
- Rigging and animations.
- Visual effects.
- Environments and lighting.
- Weather and audio.
- Performance optimization.
- Android APK preparation.

14. PROJECT DECISION AUTHORITY

The project owner has final approval over all major design and development decisions.

AI assistants and implementation tools must:

- Read the project documentation before making changes.
- Preserve approved systems and decisions.
- Avoid silently changing established requirements.
- Clearly identify proposals that have not been approved.
- Avoid claiming that unfinished features are complete.
- Preserve existing working code when modifying the game.
- Update project documentation when approved decisions change.

When information is missing or undecided, mark it as UNDECIDED rather than inventing a final decision.

15. OVERALL PROJECT GOAL

Build UNBOUND ANIME 2 into a large, modular, 3D Anime open-world action RPG with 17 independent Anime worlds, collectible characters, unique combat systems, transformations, persistent progression, and a cross-franchise social PvP hub.

The long-term goal is a complete and expandable game that can continue growing without having to rebuild its core architecture whenever new content is added.
