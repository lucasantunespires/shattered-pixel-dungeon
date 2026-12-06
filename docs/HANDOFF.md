# Handoff

Update this file at the end of every session (replace "Last session", keep it short).

## Last session

- **Date:** 2026-12-06
- **Model:** OpenAI Codex (Astra High)
- **Branch:** `design/initial`
- **Completed:** Lucas approved the initial vision, three core changes, first-release playtest criteria, and code pointers in `docs/DESIGN.md`. Decisions are recorded in `docs/DECISIONS.md`.
- **Guide audit:** Checked the build tasks and sampled the mapped classes against the fork. Useful omissions are PowerShell wrapper and JAR commands, the GNU/Linux assumptions in the temporary-build recipe, Android SDK Platform 37 and the debug ID suffix, and pointers to `GamesInProgress`, `Challenges`, `Badges`, and `journal/`. The guide was reviewed only.
- **Build evidence:** Claude previously built `desktop:release` and launched the game from a desktop-only copy as described in `AGENTS.md`. This session changes only these three Markdown documents on top of `2c5633f`. This workspace lacked a JDK and terminal access to GitHub, so the branch has no fresh desktop build result from this session.

## In progress

The design is approved. Selection of the first class and its early talents is the next design task. Gameplay implementation has not started on this branch.

## Next steps

1. Run `./gradlew desktop:release` (Windows: `.\gradlew.bat desktop:release`) from this branch and record the result before merging. See the sandbox recipe in `AGENTS.md` if Google Maven is blocked.
2. With Lucas, choose the first class and review its current early talents. Propose two builds and an encounter in which they would lead a newcomer to take different turns. Warrior is a candidate. The ration is only a build test.
3. After Lucas selects the talents, implement one focused prototype on a feature branch and playtest the criteria in `docs/DESIGN.md`.

## Open questions

Which class and talents come first? What does defeat award, and when should it ship? Later release decisions include the variant name and package, title art and icons, and whether to disable or repoint the upstream update checker and news feed. Upstream asks users to avoid generative AI and declines support for AI-assisted work.
