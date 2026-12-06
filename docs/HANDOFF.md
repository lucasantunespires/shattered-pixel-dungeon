# Handoff

Update this file at the end of every session (replace "Last session", keep it short).

## Last session

- **Date:** 2026-12-06
- **Model:** Claude Opus 5.5
- **What was done:**
  - Read the README and build docs; built and launched the desktop game (`desktop:classes`,
    `desktop:release`, `desktop:debug` and the release JAR all work; title screen renders).
  - No repo changes were needed for the build. In the cloud sandbox `dl.google.com` was
    blocked, so the build ran from a throwaway copy without the Android/iOS modules
    (steps in AGENTS.md → "Headless / sandboxed environments").
  - Added `AGENTS.md`, `CLAUDE.md`, `docs/DESIGN.md` (skeleton), `docs/HANDOFF.md`, `docs/DECISIONS.md`.
  - Follow-up: added Session routines (START/END) and the model-notes line to `AGENTS.md`,
    and a `/end` command in `.claude/commands/end.md`.
  - No gameplay code changed. Base is upstream v4.0.3 (`appVersionCode` 932).

## In progress

- Nothing.

## Next steps

- Lucas fills in `docs/DESIGN.md`.
- Pick a name and package for the variant and change `appName` / `appPackageName` in the root
  `build.gradle` (see `docs/recommended-changes.md`), plus title banner and icons.
- Decide whether to disable or repoint the update checker and news feed (`services/`).

## Open questions

- What is the variant called?
- Upstream's README asks that its code not be used with generative AI. GPLv3 allows it, but
  Lucas may want to note it, e.g. not ask upstream for support (see Decisions if decided).
