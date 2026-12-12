# Decisions

One line per decision, newest at the bottom. Format: `YYYY-MM-DD — decision (optional short reason)`.

- 2026-12-06 — Base the game on Shattered Pixel Dungeon.
- 2026-12-06 — Design for newcomers and preserve grid movement, enemy movement, potions, and enchantments.
- 2026-12-06 — Start with early talents for one existing class so leveling can produce distinct playstyles within a class.
- 2026-12-06 — Gate the first public release on newcomer playtests of at least two builds with understandable choices and observable effects in combat.
- 2026-12-06 — Reward completed losses across runs, once per loss. Leave the reward and its release timing open.
- 2026-12-06 — Keep the extra Warrior ration exclusively as a build test.
- 2026-12-06 — Revisit a new class after playtests show what playstyles the existing classes can support.
- 2026-12-06 — First class is Warrior; tier 1 swaps Veteran's Intuition and Provoked Anger for Brace (wait, then block) and Charge (step toward an enemy, then hit harder), and the prototype ships both so the two builds can be compared (Warrior is the only class unlocked for newcomers).
- 2026-12-06 — Keep Veteran's Intuition and Provoked Anger in the Talent enum but drop them from the Warrior tier-1 list, so old saves and existing references keep working; Charge checks game time so only an immediate attack after the step counts.
- 2026-12-06 — Warrior starts with one extra ration (2 total) as a visible build check for playtests; respects the no-food challenge. Remove or revisit once playtests no longer need it.
- 2026-12-06 — Ship playable Windows builds as a GitHub Actions artifact (`windows-game`, built with jpackage on a Windows runner) rather than a public release, so playtesters need no Java or command line.
- 2026-12-12 — Keep a copy-paste onboarding prompt for GPT in `docs/GPT_PROMPT.md`; it points to AGENTS.md and the docs instead of repeating the current state, and AGENTS.md wins if they disagree.
