# Handoff

Update this file at the end of every session (replace "Last session", keep it short).

## Last session

- **Date:** 2026-12-06
- **Model:** Claude Opus 5.5
- **Branch:** `feature/warrior-brace-charge` (built on top of the docs branch `claude/project-thread-ovoxxt`)
- **Completed:** Prototype of the two new Warrior tier-1 talents from `docs/DESIGN.md`.
  - `Talent.java`: new `BRACE` and `CHARGE` entries; Warrior tier 1 is now Hearty Meal, Brace, Charge, Iron Will. `VETERANS_INTUITION` and `PROVOKED_ANGER` are kept in the enum (old saves, other code still reference them) but no longer offered. New `ChargeTracker` buff; the Charge bonus is applied in `onAttackProc` next to Patient Strike (melee only).
  - `actors/buffs/Brace.java` (new): modelled on `HoldFast`; applied in `Hero.rest()` and the toolbar wait button; adds 1-2 / 2-3 to `Hero.drRoll()` until the Warrior moves. Stacks with Hold Fast for now.
  - `Hero.java`: `updateCharge()` runs after each step in `getCloser()`. A step that brings the Warrior closer to a visible enemy readies Charge; it only pays out if the very next action is a melee attack (checked by game time, so waiting or using an item in between cancels it).
  - English strings in `actors.properties` (talents and both buff icons).
- **Build evidence:** `./gradlew desktop:release` BUILD SUCCESSFUL (desktop-only copy recipe from `AGENTS.md`); the release JAR launched under Xvfb for 25 s with no exceptions. Not playtested in a real run yet.

- **Also (same day):** Added the extra Warrior starting ration (2 rations total) on `feature/warrior-extra-ration` as a build test: if a playtester's new Warrior starts with 2 rations, they are running this variant's build. `desktop:release` succeeds.

## In progress

Nothing half-finished. Talent icons reuse the slots of the replaced talents (1 and 2), so Brace looks like Veteran's Intuition and Charge like Provoked Anger in the talent pane until new art exists.

## Next steps

1. Playtest the Sewers doorway encounter with the Bulwark and Vanguard builds (debug build unlocks everything; use `./gradlew desktop:debug`). Check that the Brace and Charge buff icons appear when expected and that the numbers feel noticeable.
2. Decide how Hold Fast upgrades Brace instead of stacking with it.
3. New talent icons for Brace and Charge.

## Open questions

Exact Brace/Charge numbers; Hold Fast's new role; existing saves lose points spent in Veteran's Intuition/Provoked Anger (acceptable for a prototype?); what defeat awards and when it ships. Later release decisions include the variant name and package, title art and icons, and the upstream update checker and news feed. Upstream asks users to avoid generative AI and declines support for AI-assisted work.
