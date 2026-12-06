# Handoff

Update this file at the end of every session (replace "Last session", keep it short).

## Last session

- **Date:** 2026-12-06
- **Model:** Claude Opus 5.5
- **Branch:** everything below is merged into `master` (PRs #1 to #4). This handoff is on `claude/project-thread-ovoxxt`.
- **Completed:**
  - **Talent design (PR #1):** Lucas chose Warrior (the only class unlocked on a fresh install) and two new tier-1 talents that mirror each other: Brace (wait a turn, then block damage) and Charge (step toward an enemy, then hit harder). Builds, test encounter and code plan are in `docs/DESIGN.md`, Core Change 1.
  - **Brace/Charge prototype (PR #2):** Warrior tier 1 is now Hearty Meal, Brace, Charge, Iron Will. `Talent.java` has the `BRACE`/`CHARGE` entries and `ChargeTracker`, and the Charge bonus is applied in `onAttackProc`. `actors/buffs/Brace.java` is new. `Hero.java` applies Brace in `rest()`, adds it in `drRoll()`, and has `updateCharge()` after steps in `getCloser()`. The toolbar wait button also applies Brace. Strings are in `actors.properties`. Veteran's Intuition and Provoked Anger stay in the enum but are no longer offered.
  - **Build check (PR #3):** the Warrior starts with 2 rations instead of 1 (`HeroClass.initWarrior`), so a playtester can tell they are on this build.
  - **Windows .exe (PR #4):** `.github/workflows/windows-build.yml` runs `desktop:jpackageImage` on a Windows runner and uploads the `windows-game` artifact (a zip containing `Shattered Pixel Dungeon.exe` with a bundled Java). It runs on every push to master, on PRs, and on demand. The first run passed. Lucas plays from this download.
- **Build evidence:** `./gradlew desktop:release` succeeded on the prototype and ration branches (desktop-only copy recipe). The release JAR launched under Xvfb with no exceptions. The Windows workflow succeeded on PR #4. Nobody has played a real run with the talents yet.

## In progress

Nothing half-finished. Talent icons reuse the slots of the replaced talents (1 and 2), so Brace shows Veteran's Intuition's icon and Charge shows Provoked Anger's.

## Next steps

1. Lucas's first playtest: confirm the Warrior starts with 2 rations, then play the Sewers doorway fight once with Bulwark (Brace) and once with Vanguard (Charge). Check that the buff icons appear when expected and that the effects are noticeable. Record the observations against the criteria in `docs/DESIGN.md`, Core Change 2.
2. Decide how Hold Fast upgrades Brace instead of stacking with it.
3. New talent icons for Brace and Charge.

## Open questions

- Are the Brace and Charge numbers right?
- What is Hold Fast's new role?
- Existing saves lose points spent in Veteran's Intuition and Provoked Anger. Is that acceptable for a prototype?
- What does defeat award, and when does it ship?
- Should the Windows build also be published as a GitHub Release? The repo is public, so a release would make the game downloadable by anyone.
- Later release decisions: the variant name and package, title art and icons, and the upstream update checker and news feed. Upstream asks users to avoid generative AI and declines support for AI-assisted work.
