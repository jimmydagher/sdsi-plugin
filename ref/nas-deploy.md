# The shared NAS deploy (`deploy-nas.ps1`)

How a container project ships to the owner's Synology NAS. Read it from `sdsi:deploy` when a project's deploy target is the NAS. Every NAS app uses one script, `projects/scripts/ps1/deploy-nas.ps1`; a project never writes its own. Its full settings schema, steps and hook API are in `projects/scripts/ps1/deploy-nas.md` beside it, and that file is the authority when the two differ.

## What a project adds

| File | Holds |
|-|-|
| `scripts/deploy-nas.yaml` | the settings: name, compose service, where to build, environments, config render/validate commands, pre-flight, Sentry, owner uid, health check |
| `scripts/ps1/deploy-nas.ps1` | a one-line stub: `& (Join-Path $PSScriptRoot '..\..\..\scripts\ps1\deploy-nas.ps1') -Project (Resolve-Path (Join-Path $PSScriptRoot '..\..')) @args` |
| `scripts/ps1/deploy-nas.hooks.ps1` | optional: the project's own steps (`Invoke-HookPreconditions`, `-Secrets`, `-BeforeStart`, `-AfterStart`, `-Checks`), and `$HookSwitches` declaring its own switches (e.g. `-SkipMigrate`) |
| `docker/docker-compose.nas.yml`, `docker/docker-compose.sbx.yaml` | one compose file per environment; the image is `<app>:${DEPLOY_VERSION:?set by scripts/ps1/deploy-nas.ps1 (meta/VERSION)}` |
| `.gitignore` | `/build/` (the rendered config and the image archive land there) |

The NAS host, folders, ports, container names and uid come from the docker context (`synology`) and the compose file, never from the settings.

## The command

`./scripts/ps1/deploy-nas.ps1 [-Sbx [-TakeOver]] [-Version x.y.z] [-PreflightOnly] [-WhatIf]`, from the project root.

- No switch: the live install (`nas`). `-Sbx` (also `-Sandbox`, `-Scratch`): the shared sandbox slot, port 8777, `https://sandbox.dagher-shared.com`, one app at a time; `-TakeOver` stops the app holding it, and works only with `-Sbx`.
- `-WhatIf` renders and validates the config and changes nothing. `-PreflightOnly` ships folders, config and keys, runs the pre-flight in the real wiring, starts nothing, and puts the previous config back. `-Version` redeploys a tag already on the NAS (rollback), with no build.
- Any other switch is refused unless the hooks declare it, so an old command (`-Env sandbox`) can never deploy live.

## How it keeps SDSI's rules

- **Config rendered per environment** (`sdsi:config`): `config.render` runs on the PC into `build/config/<env>/config.yaml` and `config.validate` checks it, before anything is built. The NAS config folder then holds that one `config.yaml` and nothing else. Environment names are 3 letters (`dev`, `tst`, `sbx`, `nas`, `prd`) and are both the override file name and the rendered `environment`.
- **Version from `meta/VERSION`** (`sdsi:versioning`): it becomes `DEPLOY_VERSION`, the image tag; after the start, the health check confirms that version is the one serving.
- **Secrets from Sentry** (`sdsi:security`): with `sentry.enabled`, the key folder `docker/sentry/<env>/` (`<key id>.pem` + `ca.pem`, gitignored) is checked on the PC and copied to the NAS's `/run/sentry` with the container's owner; the pre-flight fetches the real secrets before the start. An environment can opt out (`sentry: false`, e.g. a scratch install with an env file).
- **Verified, not assumed** (`sdsi:workflow`): health (and version), then the project's `Checks` hook or the standard site check (security headers, a plain 404 for an unknown URL).

## Safety it gives every project

- **No "stopped unexpectedly" emails during a deploy:** while it stops and starts containers it holds `/tmp/shutdown_docker_daemon` on the NAS (Container Manager's own quiet flag) and always removes it, even on failure. A crash outside that window still emails.
- **Nothing changes before the checks pass:** settings typos, a missing mount, a dirty tree (`require_clean_tree`), a held port or a non-numeric owner stop it before the build.
- **A failed deploy leaves the old one intact:** the NAS config and key folders are saved as `<folder>.deploy-prev` and put back if the deploy stops before the start; the port is checked again right before `up`.

## Adopting it in a project

1. Give each NAS environment its own compose file, with the image tag above and the config folder mounted read-only at its own path, holding only `config.yaml` (`sdsi:deploy` › Containers).
2. Write `scripts/deploy-nas.yaml`; copy the closest existing project's (cortex: build on the NAS, Sentry, http health; jedigram: build on the PC, docker health; flammeau.app: hooks for backup and migrations).
3. Replace the old deploy script with the stub; move anything project-specific into hooks, and declare its switches in `$HookSwitches`.
4. Run `-WhatIf`, then `-Sbx` (with `-TakeOver` if another app holds the slot), then live, each on the owner's go.

Tests for the script itself: `pwsh -NoProfile -File tests/deploy-nas/run.ps1` in `projects/scripts` (they never touch the NAS).
