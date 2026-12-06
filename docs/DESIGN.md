# Design

Design document for this variant of Shattered Pixel Dungeon. Owner: Lucas.

## Vision

Build a newcomer-friendly variant of Shattered Pixel Dungeon where leveling lets players decide what kind of hero their class becomes. Someone playing for the first time should be able to read a talent, picture when they would use it, and notice its effect after choosing it. Preserve grid movement, enemy movement, potions, and enchantments.

The first public release depends on how well the revised class skills play. Two players should be able to choose the same class, spend their early points differently, and have good reasons to play the next room differently. In time, a defeat should also give the player something useful for the next attempt. An additional class is a possibility once the existing classes demonstrate the kinds of choices the variant aims to offer.

## Core Changes (3–5)

1. **Rework one existing class’s early talents.** Start with choices that lead to different turns in familiar encounters. A Warrior who wants to hold a doorway and one who wants to step out and engage illustrate the difference. The first class and its abilities are still open.
   - **Chosen (2026-12-06): Warrior**, the only class unlocked on a fresh install. Tier 1 replaces Veteran's Intuition and Provoked Anger with two mirrored talents; Hearty Meal and Iron Will stay.
     - *Brace* (Bulwark build, hold the doorway): after waiting a turn, block 1–2 damage per hit (2–3 at +2) until the Warrior moves. Leads into Hold Fast (tier 3), which must become its upgrade rather than a copy.
     - *Charge* (Vanguard build, step out and engage): if the last turn was a step toward an enemy, the next melee hit deals +1–2 damage (+2–3 at +2). Stepping away does not count. Leads into Lethal Momentum (tier 2).
     - Reference builds: Bulwark = Brace 2, Iron Will 2, Hearty Meal 1. Vanguard = Charge 2, Hearty Meal 2, Iron Will 1.
     - Test encounter: Sewers floor 2–3, the Warrior stands in a doorway when a gnoll scout and two rats notice him across a room. Bulwark waits in the doorway and fights them one at a time; Vanguard steps out to hit the gnoll first.
     - Code plan: two new `Talent` entries and the tier-1 list in `Talent.java`; Brace as a small buff modelled on `actors/buffs/HoldFast.java`, applied in `Hero.rest()`; Charge as a tracker set on a hero move toward an enemy and read in the attack bonus code near Patient Strike in `Talent.java`; English text in `actors.properties`; talent icons.
   - Likely code: `actors/hero/Talent.java` defines class talent lists and many effects. `actors/hero/Hero.java` handles talent points and upgrades. English descriptions live in `core/src/main/assets/messages/actors/actors.properties`. Each chosen effect determines which combat or buff classes are involved.
2. **Make leveling choices readable and useful for newcomers.** Explain each talent’s trigger and benefit. Before the first public release, playtest at least two builds of the first class. A newcomer should be able to explain their choice, deliberately use its effect in a real encounter, and give a reason to try the other build in a later run. Use those observations to decide which talents or class to revise next.
   - Likely code: `ui/TalentsPane.java`, `windows/WndHero.java`, and the English actor messages above. If playtests point to a timing change, inspect `Hero.java` and `Talent.java` for point availability and tier unlocks.
3. **Reward a completed loss across runs.** Show what the player earned and how it can help the next hero. A new starting option and a modest advantage are possibilities. Award the reward once per completed loss, accounting for resurrection and save reloads. Its form, strength, and release timing are open.
   - Likely code: trace `Dungeon.fail(...)`, `actors/hero/Hero.java`, and `Rankings.java` for loss finalization. `Badges.java` is an example of saving progress across runs. Depending on the reward, `scenes/HeroSelectScene.java` or `actors/hero/HeroClass.java` may present or apply it.

Java paths above are relative to `core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/`.

## Heroes

TODO

## Items

TODO

## Enemies

TODO

## Levels/Regions

TODO

## Out of Scope

The extra Warrior ration is a build test only. A new class is a future design question.

## Open Questions

- Brace and Charge numbers are first guesses; tune them after the first playtest.
- How should Hold Fast change so it upgrades Brace instead of duplicating it?
- What should a completed loss award, how strong should it be, and in which release should it ship?
- Which playstyle would justify adding a new class after testing the existing ones?
