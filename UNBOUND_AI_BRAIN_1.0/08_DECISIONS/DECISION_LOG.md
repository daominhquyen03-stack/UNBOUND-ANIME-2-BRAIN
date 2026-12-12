DECISION LOG — UNBOUND ANIME 2

1. PURPOSE

This document records important design, gameplay, technical, and development decisions for UNBOUND ANIME 2.

Its purpose is to ensure that all AI assistants and development tools follow the same approved direction.

This document helps prevent:

- Repeating decisions that have already been made.
- Accidentally changing approved systems.
- Confusing confirmed requirements with suggestions.
- Mixing UNBOUND ANIME 2 with other projects.
- Making major design changes without the owner's approval.

The project owner has final decision-making authority.

2. DECISION STATUS

Every decision must use one of the following labels:

APPROVED

The project owner has explicitly agreed to this decision.

AI assistants and developers should follow it unless the owner approves a change.

PROPOSED

A suggestion has been made but has not yet been approved.

It must not be treated as a confirmed requirement.

UNDER DISCUSSION

The project owner and AI assistants are still discussing the decision.

Do not implement it as a final design without approval.

UNDECIDED

No final decision has been made.

Do not invent a decision or assume approval.

REPLACED

A previous decision has been replaced by a newer owner-approved decision.

Keep the historical record.

3. APPROVED PROJECT IDENTITY

Decision ID: DEC-001
Status: APPROVED
Topic: Project identity

Decision:

- The project name is UNBOUND ANIME 2.
- It is a standalone project.
- It must not be confused with the older One Piece Fruit project.
- The number 2 is part of the chosen name and does not represent a sequel requirement.

4. APPROVED GAME DIRECTION

Decision ID: DEC-002
Status: APPROVED
Topic: Game genre and presentation

Decision:

- 3D Open-World Anime Action RPG.
- Genshin-inspired open-world structure.
- Anime-inspired worlds, characters, combat, bosses, and visual effects.
- 3D anime-stylized environments.
- Detailed character models and combat effects.

5. APPROVED PLATFORMS

Decision ID: DEC-003
Status: APPROVED
Topic: Target platforms

Decision:

- Main platform: Android mobile.
- Main mobile orientation: Landscape.
- Additional platform: Desktop browser.
- Technical development direction: HTML and Three.js.

6. APPROVED ANIME WORLDS

Decision ID: DEC-004
Status: APPROVED
Topic: World structure

The game contains exactly 17 planned Anime worlds:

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

Decision:

- These are separate worlds, not one merged map.
- Each world has its own progression and content.
- Each world should load its own resources when needed.
- Progress must be preserved when switching between worlds.

7. APPROVED CHARACTER RULES

Decision ID: DEC-005
Status: APPROVED
Topic: Original character and Anime characters

Decision:

- Players can create an original/base character.
- The original character does not belong to any Anime world.
- Players can return to their original character at any time.
- The original character can be used across all worlds.
- Anime characters are normally restricted to their respective worlds.
- Cross-world Anime character battles are permitted in Nexus Arena.

8. APPROVED PROGRESSION STRUCTURE

Decision ID: DEC-006
Status: APPROVED
Topic: Initial progression

Decision:

- The game begins with the player's original character.
- An introductory learning period teaches the basic gameplay systems.
- Reaching level 50 unlocks a trial Boss.
- Defeating the trial Boss unlocks access to all 17 Anime worlds.
- Each world has its own independent level and progression.
- Switching worlds must not reset previously saved progress.

9. APPROVED COMBAT DIRECTION

Decision ID: DEC-007
Status: APPROVED
Topic: Combat systems

Decision:

- Third-person action combat.
- Character-specific normal attacks.
- Four character-specific skills.
- Dodge and target-lock functionality.
- Character-specific animations, effects, and combat behavior.
- Mobile-friendly controls.

Normal attacks must visually match the character.

Example: Luffy's normal attacks should use stretching-arm punches rather than a generic punch animation.

10. APPROVED TRANSFORMATION STRUCTURE

Decision ID: DEC-008
Status: APPROVED
Topic: Character transformations

Decision:

- Transformations are states or forms of the same character.
- They are not separate collectible characters.
- Transformations may change appearance, normal attacks, skills, effects, and stats.
- Different transformations may have different Nộ costs.

The transformation system must preserve two separate resource pools:

A. Nộ duy trì

- Drains while the character remains transformed.
- Cannot be replenished by damage.
- Automatically reverts when empty.
- The player can manually revert using the transformation button.

B. Nộ tích lũy

- Accumulates through combat damage.
- Is stored separately from Nộ duy trì.
- Can continue accumulating while transformed.
- Is reserved for subsequent transformations.

Exact balance values remain adjustable and must not be treated as permanently finalized.

11. APPROVED CHARACTER COLLECTION DIRECTION

Decision ID: DEC-009
Status: APPROVED
Topic: Character recruitment

Recruitment may use different methods, including:

- Quests.
- Boss rewards.
- Special items.
- Material exchanges.
- Challenges.
- Events.
- World-specific summoning resources.

Each Anime world may have recruitment methods that match its identity.

Skins are appearance-only by default. They are not separate characters and do not automatically increase character stats.

12. APPROVED CENTRAL CITY AND NEXUS ARENA

Decision ID: DEC-010
Status: APPROVED
Topic: Shared social structure

Decision:

- A central city connects the 17 Anime worlds through portals.
- Nexus Arena is a cross-franchise PvP area.
- Nexus Arena also serves as a social hub.

Approved social activities:

1. Watch live battles.
2. Organize player tournaments.
3. Challenge friends.
4. Showcase characters, outfits, and titles.
5. Take photos.
6. Meet players and find teammates.

Initial PvP priority: 1v1.

Team battles and additional formats may be developed later.

13. APPROVED DEVELOPMENT WORKFLOW

Decision ID: DEC-011
Status: APPROVED
Topic: AI collaboration

Decision:

- ChatGPT acts as a design, planning, documentation, and review partner.
- Arena.ai is used for prompt-based implementation.
- Claude may be used later for graphics and model-related work.
- Implementation prompts should contain enough project context for a new AI session.
- Existing working code must be preserved when extending the project.
- Major rebuilds or destructive changes require owner approval.

The owner has final approval over implementation and project direction.

14. UNDECIDED ITEMS

The following topics have not yet received final decisions:

- Exact transformation balance values.
- Final character rarity and recruitment rates.
- Detailed economy and reward balancing.
- Full PvP balancing rules.
- Detailed online multiplayer architecture.
- Final account and cloud-save implementation details.
- Exact graphics quality targets for every device.
- Detailed world-specific progression and recruitment rules.

AI assistants must not present these items as approved decisions.

15. DECISION CHANGE RULES

When an approved decision needs to change:

1. Explain why the change is necessary.
2. Describe the current decision.
3. Present the proposed replacement.
4. Explain its effects on existing systems.
5. Obtain explicit owner approval.
6. Update this document.
7. Mark the old decision as REPLACED where appropriate.
8. Update other affected project documents.

Do not silently overwrite approved decisions.

16. DECISION RECORD TEMPLATE

Use this format when adding a new decision:

Decision ID: DEC-XXX
Date: YYYY-MM-DD
Status: PROPOSED / UNDER DISCUSSION / APPROVED / UNDECIDED / REPLACED
Topic: Decision subject

Context:
Why this decision is needed.

Options:
Available alternatives, if applicable.

Final Decision:
The exact approved decision.

Reason:
Why this decision was selected.

Affected Systems:
Features, documents, or development stages affected.

Approved By:
Project Owner.

17. FINAL AUTHORITY

UNBOUND ANIME 2 is controlled by its project owner.

AI assistants may propose ideas, identify problems, explain trade-offs, and recommend improvements.

However:

No AI assistant may independently change an APPROVED decision or claim that a PROPOSED decision has been approved.

The project owner's explicit approval is required for major changes.
