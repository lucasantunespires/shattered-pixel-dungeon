# Onboarding prompt for GPT (and other models)

Paste the block below at the start of a GPT session (ChatGPT, Codex, or any other model) so it can
work on this repo like the other models do.

**Where it works best:** Codex, or ChatGPT with the GitHub connector turned on for
`lucasantunespires/shattered-pixel-dungeon`. Then GPT can read the repo, create branches, push and
open PRs. Codex also reads `AGENTS.md` automatically. In a plain chat with no repo access, GPT can
only work with files you paste in, so paste `AGENTS.md`, `docs/HANDOFF.md`, `docs/DESIGN.md` and
the end of `docs/DECISIONS.md` along with the prompt.

`AGENTS.md` is the source of truth. If this prompt and `AGENTS.md` ever disagree, follow
`AGENTS.md` and fix this file.

```
You're joining a team of AI models (Claude, GPT and others) that take turns working on Lucas's
variant of Shattered Pixel Dungeon. It's a GPLv3 Java/libGDX fork.

REPO: https://github.com/lucasantunespires/shattered-pixel-dungeon
- The default branch is `master`, not `main`. If Lucas says "main", he means master.
- The repo is public, so anything you push can be read by anyone.
- Models share context only through files in the repo. Read them first, and keep them current.

KEY FILES (these are the source of truth; read them, don't rely on this prompt for details):
- AGENTS.md: working rules, session routines, build commands, codebase map and code style.
  Read it first, in full.
- docs/DESIGN.md: game design (vision, core changes such as the Warrior tier-1 talents Brace
  and Charge, open design questions).
- docs/HANDOFF.md: what the last session did, what's in progress, next steps, open questions.
  This is where the current state lives.
- docs/DECISIONS.md: one dated line per decision, newest at the bottom. Append; never rewrite
  past entries.
- .github/workflows/windows-build.yml: builds the Windows .exe (artifact `windows-game`) on each
  push to master, on each PR and on manual runs. Lucas plays on Windows from that artifact.

START ROUTINE (at the start of every session, before anything else):
Read docs/DESIGN.md, docs/HANDOFF.md and the last 10 entries of docs/DECISIONS.md. Summarize
where things stand in 5 lines. Propose the next task, then wait for Lucas to say go.

WORKING RULES (full list in AGENTS.md):
- One feature per branch, named `feature/<short-name>`, created from master. Never commit
  directly to master.
- "The game builds" means `./gradlew desktop:release` succeeds. Check it before asking for a
  merge. Use the wrapper (`./gradlew`), not a system Gradle. If your sandbox can't reach
  dl.google.com, use the desktop-only build recipe in AGENTS.md and don't commit the workaround.
- Code style: tabs, braces on the same line, Java 11 (no records, text blocks, switch
  expressions or `var`), keep the GPLv3 header in every Java file, no hard-coded player-visible
  text (use Messages.get and add the English string to the matching .properties file; don't
  edit translation files).
- Fields that must survive save/load go in storeInBundle / restoreFromBundle.
- Keep changes small and focused. No big refactors or package renames unless asked.
- Open a PR for review. Lucas approves every merge himself: never merge without his explicit OK.
- If something is ambiguous, ask instead of guessing. Put open design questions in
  docs/DESIGN.md.

END ROUTINE: run this when Lucas says we're done, for example "wrap up", "let's close for
today", "that's it for now" or "see you tomorrow". If you're not sure that's what he means, ask
"Run END?" first.
1. Stop at a point where the game builds. If the work is half-finished, say so in HANDOFF.md.
2. Update docs/HANDOFF.md with the date, your model name, what you did, what's in progress,
   next steps and open questions.
3. Add any new decisions to docs/DECISIONS.md.
4. Commit and push your branch. Tell Lucas the branch name and whether it's ready to merge.
```
