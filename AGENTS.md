# AGENTS.md

Guide for any AI model (Claude, GPT, others) or human working on this repo.
This is a personal variant of **Shattered Pixel Dungeon** (GPLv3, Java 11 source level, libGDX).
Models work in turns and share context **only through files in this repo**. Read this file,
then `docs/HANDOFF.md`, `docs/DECISIONS.md` and `docs/DESIGN.md` before starting work.

Models used on this project: Claude Opus (architecture and hard bugs), Claude Sonnet (routine implementation), GPT. Write handoffs so any of them can continue.
To bring GPT (or another model without repo instructions) up to speed, paste the prompt in `docs/GPT_PROMPT.md` at the start of its session.

## Session routines

START: At the beginning of every session, before doing anything else, read docs/DESIGN.md, docs/HANDOFF.md and the last 10 entries of docs/DECISIONS.md. Summarize where things stand in 5 lines, then propose the next task and wait for my go-ahead.

END: Run this when I say anything that means we're done, such as "let's close for today", "wrap up", "that's it for now" or "see you tomorrow". If you're not sure that's what I mean, ask "Run END?" before doing it.
END steps:
1. Stop at a point where the game builds. If the work is half-finished, say so in HANDOFF.md.
2. Update docs/HANDOFF.md: date, your model name, what you did, what's in progress, next steps, open questions.
3. Add any decisions to docs/DECISIONS.md.
4. Commit and push your branch. Tell me the branch name and whether it's ready to merge.

## Build and run

Requirements: a JDK (Java 21 recommended; 17+ works). No Android SDK is needed for desktop.
Gradle is provided by the wrapper (`./gradlew`, Gradle 9.9.1); use it, not a system Gradle.

| What | Command |
|---|---|
| Compile desktop only (fast check) | `./gradlew desktop:classes` |
| Run the game (debug) | `./gradlew desktop:debug` |
| Build release JAR → `desktop/build/libs/desktop-<version>.jar` | `./gradlew desktop:release` |
| Run the release JAR | `java -jar desktop/build/libs/desktop-*.jar` |
| Native executable for current OS → `desktop/build/jpackage` | `./gradlew desktop:jpackageImage` |
| Windows .exe without a Windows PC | GitHub Actions workflow `Windows build` (`.github/workflows/windows-build.yml`): runs on each push to master; download the `windows-game` artifact from the run |
| Android debug APK (needs Android SDK) | `./gradlew android:assembleDebug` |

"The game builds" (see working rules) means `./gradlew desktop:release` succeeds.

### Headless / sandboxed environments

- **No display:** run under Xvfb with software GL:
  `LIBGL_ALWAYS_SOFTWARE=1 xvfb-run -a -s "-screen 0 1280x800x24" ./gradlew desktop:debug`.
  ALSA "cannot find card" messages are harmless (no sound device).
- **`dl.google.com` blocked** (some cloud sandboxes): the root `build.gradle` loads the Android
  Gradle Plugin from Google's Maven, so configuration fails even for desktop tasks. Do **not**
  commit a workaround. Build from a throwaway copy that drops the Android/iOS modules:
  ```sh
  rm -rf /tmp/spd-build && mkdir /tmp/spd-build
  git ls-files -z | xargs -0 cp --parents -t /tmp/spd-build
  cd /tmp/spd-build && chmod +x gradlew
  sed -i "/com.android.tools.build:gradle/d; /google()/d" build.gradle
  sed -i "/include ':android'/d; /include ':ios'/d" settings.gradle
  ./gradlew desktop:release
  ```
  Re-copy after each code change (or edit in the copy and port back).

## Codebase map

Gradle modules: `SPD-classes` (engine, package `com.watabou`), `core` (all game logic),
`desktop`, `android`, `ios` (platform launchers), `services` (update checker, news feed).

Game code root: `core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/` (below: `<core>`)

| Area | Location |
|---|---|
| Entry point / global state | `<core>/ShatteredPixelDungeon.java`, `<core>/Dungeon.java` (current run, depth, level generation) |
| Heroes | `<core>/actors/hero/` — `Hero.java`, `HeroClass.java`, `HeroSubClass.java`, `Talent.java`, `abilities/`, `spells/` |
| Shared actor logic | `<core>/actors/Actor.java`, `Char.java`; buffs in `actors/buffs/`; gases/fire in `actors/blobs/` |
| Mobs (enemies) | `<core>/actors/mobs/` — base `Mob.java`; NPCs in `mobs/npcs/`; spawn tables in `MobSpawner.java` |
| Items | `<core>/items/` — base `Item.java`; subfolders `weapon/`, `armor/`, `potions/`, `scrolls/`, `wands/`, `rings/`, `artifacts/`, `trinkets/`, etc.; random drop tables in `Generator.java` |
| Levels / regions | `<core>/levels/` — `SewerLevel`, `PrisonLevel`, `CavesLevel`, `CityLevel`, `HallsLevel` + boss levels; generation in `builders/`, `painters/`, `rooms/`; `traps/` |
| Plants | `<core>/plants/` |
| UI | `<core>/scenes/` (screens, e.g. `TitleScene`, `GameScene`), `<core>/windows/` (popup windows `Wnd*`), `<core>/ui/` (widgets) |
| Sprites / effects | `<core>/sprites/`, `<core>/effects/`, `<core>/tiles/` |
| Text (all player-visible strings) | `core/src/main/assets/messages/<area>/<area>.properties` (English); `_xx` files are translations |
| Art, sound, music | `core/src/main/assets/` (`sprites/`, `interfaces/`, `sounds/`, `music/`, ...) |
| Desktop launcher | `desktop/src/main/java/com/shatteredpixel/shatteredpixeldungeon/desktop/` |
| App name, package, version | root `build.gradle` (`appName`, `appPackageName`, `appVersionCode`, `appVersionName`) |

Things to know:
- Save data uses `com.watabou.utils.Bundle`. Classes persist state in `storeInBundle` /
  `restoreFromBundle`. If you add fields that must survive save/load, add them there.
- New items usually need: the class, a sprite index in `sprites/ItemSpriteSheet.java`,
  strings in `messages/items/items.properties`, and registration in `Generator.java` if they
  can drop randomly.
- Upstream docs for modders live in `docs/` (`getting-started.md`, `compiling-for-*.md`,
  `recommended-changes.md`).

## Code style

Follow the existing code; consistency beats preference.
- Indent with **tabs**. Braces on the same line. Keep existing alignment style.
- Java 11 language level (`appJavaCompatibility`): no records, text blocks or switch expressions. Avoid `var` (the codebase uses explicit types).
- Keep the GPLv3 license header at the top of every Java file. New files copy the header
  from an existing file (you may add your own copyright line; never remove existing ones).
- Classes `UpperCamelCase`, methods/fields `lowerCamelCase`, constants `UPPER_SNAKE_CASE`.
  Windows are `Wnd*`, sprites `*Sprite`.
- No hard-coded player-visible text: use `Messages.get(...)` and add the English string to the
  matching `.properties` file. Don't edit translation files by hand.
- Small, focused commits with clear messages.

## Working rules

1. **One feature per branch**, named `feature/<short-name>`.
2. **Merge only if the game builds** (`./gradlew desktop:release` succeeds).
3. **No big refactors or package renames** unless a task explicitly asks for it.
4. **At the end of every session**, update `docs/HANDOFF.md` and `docs/DECISIONS.md`, then commit.

Also: don't change gameplay code in a session whose task says not to; record design choices in
`docs/DECISIONS.md` (one dated line each); put open design questions in `docs/DESIGN.md`.
