# Handoff

Update this file at the end of every session (replace "Last session", keep it short).

## Last session

- **Date:** 2026-12-06
- **Model:** OpenAI Codex (Astra High)
- **Branch:** `design/initial`
- **Completed:** Lucas approved the initial vision, three core changes, first-release playtest criteria, and code pointers in `docs/DESIGN.md`. Decisions are recorded in `docs/DECISIONS.md`.
- **Guide audit:** Checked the build tasks and sampled the mapped classes against the fork. Useful omissions are PowerShell wrapper and JAR commands, the GNU/Linux assumptions in the temporary-build recipe, Android SDK Platform 37 and the debug ID suffix, and pointers to `GamesInProgress`, `Challenges`, `Badges`, and `journal/`. The guide was reviewed only.
- **Build evidence:** 2026-12-06, Claude Opus 5.5 ran `./gradlew desktop:release` on `design/initial` (commit 9727fbe, docs-only on top of `2c5633f`) using the desktop-only copy recipe in `AGENTS.md` (Google Maven blocked in that sandbox). Result: BUILD SUCCESSFUL, produced `desktop-4.0.3.jar`.
- **Merged `master` into this branch** to bring in commit 7f0d83e (Session routines and model notes in `AGENTS.md`, `/end` command in `.claude/commands/end.md`). The only conflict was this file; this version keeps the design-session handoff.

## In progress

The design is approved. Selection of the first class and its early talents is the next design task. Gameplay implementation has not started on this branch.

## Next steps

1. Merge `design/initial` into `master` (build verified, docs-only).
2. With Lucas, choose the first class and review its current early talents. Propose two builds and an encounter in which they would lead a newcomer to take different turns. Warrior is a candidate. The ration is only a build test.
3. After Lucas selects the talents, implement one focused prototype on a feature branch and playtest the criteria in `docs/DESIGN.md`.

## Open questions

Which class and talents come first? What does defeat award, and when should it ship? Later release decisions include the variant name and package, title art and icons, and whether to disable or repoint the upstream update checker and news feed. Upstream asks users to avoid generative AI and declines support for AI-assisted work.
