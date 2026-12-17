# Testing

Tests run the real game (RimWorld 1.6 or 1.7 on Linux, whichever the host has installed) through the shared rimhunter scenario runner, and plain unit tests in `Tests/`.

## The shared runner

The runner (companion test mod, `run-scenarios`, `run-all`, game lock, map seeding, screenshots, crash reading) is not in this repo. It is the `orum/rimhunter-testrunner` repo, checked out as the git submodule `TestRunner/shared`. After a clone, fetch it:

    git submodule update --init

This repo supplies only `rimhunter-runner.json` (the mod's packageId, projects, mod aliases and extra launches), `TestRunner/` (the companion mod's `About`, `LoadFolders.xml`, a csproj of a few lines, its scenarios in `TestRunner/Source/Scenarios/`, fixtures and the Pick Up And Haul stub) and thin `scripts/` wrappers that call the shared scripts. How the runner works, every option, the scenario API and how a new mod adds scenarios are in `TestRunner/shared/docs/testing.md`.

To change the runner, change `orum/rimhunter-testrunner` by pull request, then move this repo's submodule pointer to the new commit in a pull request here. A scenario run is always against the runner commit the submodule names.

The runner is never shipped: the staged mod folder leaves `TestRunner/` out, and `scripts/test-identity` ("package folder contents") fails if the package holds it.

## Run everything

    scripts/run-all

One command that runs every game launch the suite needs, one after another, and exits non-zero if any launch fails. It prints a per-launch summary (result, exit code, seconds, scenario counts). Launches, in order:

1. the default scenario list, with no extra mods (`scripts/run-scenarios`)
2. one launch per set of mods a scenario requires (see below), with the Pick Up And Haul scenarios run once per fork (Mehni's original, Continued, Reworked) and the stub-fork scenario against `TestRunner/Fixtures/puah-stub`
3. each settings-import case (`scripts/test-settings-import`, one launch per case)
4. the language check (`scripts/test-language`)

`scripts/run-all --with-screenshots` also runs the screenshot checks (below), which open a game window. `scripts/run-all --with-runner-proofs` also runs the proofs of the runner itself (the game and the lock go away when the runner is signaled, the same scenario gets the same map in two launches, and on 1.7 a native crash is named from its core dump). `--stop-on-failure` stops at the first failed launch. Other options (for example `--timeout`) go to every scenario launch.

A full run takes several minutes, longer than one tool call allows in some environments. `scripts/run-all --list-launches` numbers the launches and `scripts/run-all --launches 0-4` runs only those, so it can be split into commands of about 3 minutes.

## Run part of it

    scripts/run-scenarios                       # the default list, no extra mods
    scripts/run-scenarios -s NAME[,NAME...]     # chosen scenarios
    scripts/run-scenarios --list                # names, and which need mods
    scripts/run-scenarios --mod puah-continued -s puah-unloads-once-per-storage-destination-closest-first
    dotnet test --project Tests/WhileYoureUp.Tests

## Scenarios that need mods

A scenario declares the mods it needs in its attribute, as aliases, Workshop ids or folders under the repo, separated by spaces:

    [Scenario("my-scenario", Mods = "2023507013 3033901359")]

It is left out of the default list (so the default list passes with no extra mods), and `run-all` groups scenarios with the same set into one launch. The token `puah-fork` means "each Pick Up And Haul fork in turn". The aliases (`puah-mehni`, `puah-continued`, `puah-reworked`, and `puah-memegoddess` for the Pick Up And Haul - Continued by Meme Goddess, which is not in the `puah-fork` group because this mod leaves it alone) and the token are in `rimhunter-runner.json`. Scenarios marked `SelfTest = true` prove the runner itself (or, for the settings-import and language ones, are run by their own script) and run only by name.

## Environment

- `RIMWORLD_GAME_LOCK`: the file the runner takes an exclusive lock on for the whole launch, so two games never run at once on a host. Default `~/.cache/rimhunter-runner/game.lock`. Hosts that share one game between several checkouts, and between mods, point every checkout at the same file.
- `RIMWORLD_DIR`, `RIMWORLD_WORKSHOP_DIR`, `RIMHUNTER_RUNNER_WORK`, `DOTNET`: see the shared doc.

## Game-line specifics

A scenario can be limited to one game line with `OnlyOn = "1.6"`: `run-all` leaves it out on other lines, and running it by name there fails with a message. `hugslib-opens-the-mod-settings-with-the-mod-patches-applied-and-no-error` is one: HugsLib (Workshop 818773962) has no 1.7 build. It loads HugsLib, checks the startup log has no error, and opens the mod's settings through HugsLib's `OptionsDialogExtensions.GetModSettingsWindow`, which HugsLib's transpiler puts in place of the game's `new Dialog_ModSettings(mod)` in the options dialog. HugsLib 12 no longer has `Dialog_VanillaModSettings`, the type the original's HugsLib patch targeted, so the mod's settings-dialog patches apply to the game's `Dialog_ModSettings`, which is what HugsLib opens.

## Screenshot checks (windowed)

Some scenarios check what a player sees on screen: they open a real game window, set up the moment, and save a screenshot rendered by the game itself (the engine's `ScreenCapture.CaptureScreenshot`, which RimWorld 1.6's Unity also has). Each one asserts its outcome from the frame: the text the game drew while the screenshot was taken (with its position on screen) and the pixels of the saved PNG. A person, or an agent, then looks at every screenshot.

    scripts/run-scenarios --windowed -s screenshot-pawn-picks-up-an-item-on-the-way-to-its-job --save-screenshots /tmp/shots
    scripts/run-scenarios --windowed --stage-mod 2034960453 -s screenshot-mod-list-warns-when-the-original-while-youre-up-is-also-enabled
    scripts/run-scenarios --windowed --mod puah-continued -s screenshot-puah-inventory-fills-with-items-on-the-way,screenshot-puah-unloads-closest-storage-first
    scripts/run-all --with-screenshots     # every screenshot scenario, grouped by mods, copies saved under the logs folder

- A screenshot scenario is marked `Windowed = true` and returns `IEnumerator`: it `yield return`s to let the game render frames, and `yield return s.Screenshot("name")` to capture one. It is left out of the default list, and the runner refuses to run it without `--windowed`.
- The window opens on the host's desktop session (on Wayland, only `XDG_RUNTIME_DIR` is needed), so these need a logged-in desktop and are not part of the default `run-all`.
- `ScenarioContext` helpers: `SelectOnly(thing)`, `LookAt(cell, cellsAcross)`, `ScreenPixelOf(cell)`, `Screenshot(name)`. A `Shot` gives `Texts` (each drawn label with its screen box, ink box, whether it was inside a scroll view and whether it overflowed its box), `Image` (the decoded PNG), `ShowsText`, `FractionAlong` and `CountIn` for pixel checks. The game is paused while a screenshot scenario renders frames; it ticks only through `Tick` and `RunUntil`.
- `--stage-mod SPEC` puts a mod in the launch's Mods folder without activating it, so a scenario can enable it on the game's own mod page (`StageMods = "..."` in the attribute documents what the scenario needs).
- Full-size PNGs are in the run folder's `screenshots/`; `--save-screenshots DIR` also writes copies scaled to 1152 pixels wide with a 128 color palette (a few hundred KB each), small enough to attach to an issue. It needs Pillow with libimagequant, which keeps small colored lines and icons true to color.
