# Contributing

Issues and pull requests are welcome on GitHub: https://github.com/rimhunter/while-youre-up

- Report a bug or a mod conflict as an issue. Say which RimWorld version (1.6 or 1.7) and which other mods you run, and attach `Player.log` if the game logged an error.
- Pull requests are welcome. Development happens in a separate repository where the build and the in-game test suite run; an accepted pull request is copied there with you kept as the commit author, and it reaches GitHub with the next release.
- A scenario in `TestRunner/` follows `TestRunner/shared/docs/scenario-standards.md` (five rules: check what a player sees, write expected values out, assert names and cells, make every check able to fail, and put player-facing text through translation keys). Read it before you write or review one.
- Each change is listed with its date in `CHANGELOG.md`, as the AGPL requires for a modified version. A pull request adds its own line there.
- By contributing you agree that your change is licensed under the GNU AGPL v3 or later, the same as the rest of the mod (see `LICENSE`, `NOTICE` and `MODIFICATIONS`).

## Tools the scripts call

A CI job that runs a script must install what the script calls, and `scripts/test-ci-tools` fails the run, naming the job, the script and the tool, when a job runs a script that needs python3 and installs none. A new mod skeleton starts from this list. It is read from the scripts themselves; a script that calls another script needs that script's tools too.

| Script | Tools it calls |
| --- | --- |
| `scripts/package` | bash, the .NET SDK (`dotnet`, unless `--no-build`), cat, cp, dirname, find, mkdir, rm, sed, sort, xargs |
| `scripts/run-all`, `scripts/run-scenarios`, `scripts/test-crash-report`, `scripts/test-map-determinism`, `scripts/test-runner-lifetime` | bash and the shared runner in `TestRunner/shared` (`git submodule update --init`); each also calls dirname |
| `scripts/test-identity` | bash, python3 (standard library only), git (the `v4.0.4` tag), grep, find, ls, cmp, dirname, mktemp, rm, the built load folders, and the original mod's Workshop folder (`RIMWORLD_WORKSHOP_DIR`); it runs `scripts/package --no-build` |
| `scripts/test-language` | bash, dirname; it runs `scripts/run-scenarios`, so it needs the shared runner |
| `scripts/test-settings-import` | bash, dirname, mktemp, rm; it runs `scripts/run-scenarios` once per case, so it needs the shared runner |
| `scripts/test-ci-tools` | POSIX sh, awk, cat, cut, dirname, find, grep, iconv, mktemp, mv, readlink, rm, sed, sort, tr, wc; no python3 |
| `scripts/test-ci-tools-fixtures` | bash, basename, cat, cp, date, dirname, grep, head, mkdir, mktemp, rm, tr, and `scripts/test-ci-tools`; no python3 |

No unit test under `Tests/WhileYoureUp.Tests` runs a script, so the job that runs `dotnet test` needs no python3. In `ci.yml`, no job other than `tools` runs a script, so no job needs python3 today. A job that starts running `scripts/test-identity` needs a python3 install step first; `scripts/test-ci-tools` fails by name the day that happens. `scripts/test-ci-tools` follows a `dotnet test` step into the C# sources of that test project and sees a script named as `"scripts/NAME"` or `"scripts", "NAME"`; a name passed to a helper is not seen, so list in this table every script a test runs.

What `scripts/test-ci-tools` does not see, with the count found in this repository at origin/main. Read these before trusting a pass:

- False negative, `python3.12 x` or any versioned name: 0 found.
- False negative, `xargs python3` or python3 anywhere but the start of a command: 0 found (a `#!/usr/bin/env python3` first line is read as a script that needs python3).
- False negative, a tool held in a variable (`"$PY" x`): 0 found.
- False negative, a script name a C# test builds at run time (`"scripts/" + name`): 0 found.
- False negative, install order inside a job (an install after the step that needs it): not checked, 0 known.
- False negative, workflows other than `ci.yml` (the release callers, `release-gate.yml`, `release.yml`, `review-suite.yml`): not read.
- False negative, an install written any way but `apt-get`, `apt`, `apk`, `dnf` or `yum` with an `install` or `add` verb, or the `setup-python` action: 0 found.
- False positive, a job whose container image already ships python3: a `python:` image (block or one-line `container:` form) is handled, 0 found; any other image that ships it is reported as missing, 0 found.
- False positive, a C# test that writes a fake script with the name of a real one: 0 found.
- False positive, python3 at command position inside a heredoc body of another language: 0 found.
