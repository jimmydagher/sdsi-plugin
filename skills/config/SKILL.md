---
name: config
description: >
  SDSI's configuration standard, language-neutral — one default file plus
  per-environment overrides, rendered at deploy into one config.yaml that is
  the only config shipped (no runtime merging), no defaults in code, schema
  validation before any work starts, a validate-config command, derived vs
  configured values, environment and version labels on every non-production
  surface, the narrow role of environment variables, and placeholder
  conventions. Use when adding a setting, building a config
  loader, or reviewing how a project is configured. Reads sdsi:core first.
  Triggers on "/sdsi:config", "configuration", "add a setting".
argument-hint: "[--review|--apply] [path|branch]"
---

# SDSI: Configuration

Before anything else, read `../core/SKILL.md` and run its steps.

## Rules

- **The sources are `config/default.yaml` and `config/override/<env>.yaml`.** Every tuneable lives in the default; an override states only what differs for its environment.
- **Environment names are three lower-case letters**, and one name is both the override's file name and the rendered `environment`: `dev` (the developer's own machine), `tst`, `sbx` (sandbox), `prd`, and a project's own where it needs more (e.g. `nas`, `dkr` for the image run locally). One committed override per environment; no `.local` copies or second names for the same environment.
- **Config is rendered at deploy time, never merged at runtime.** One render step (`render-config <env>`) deep-merges the environment's override over the default, writes the derived `environment` value, validates the result against the schema, and writes one file: `config.yaml`. An invalid result writes nothing and stops the deploy.
- **Only `config.yaml` reaches a target.** The target's config folder holds that one file and nothing else: no `default.yaml`, no `override/`, no other environment's file. Each deploy replaces the folder's contents rather than adding to them. The artifact carries no config (`sdsi:deploy`).
- **The program reads only `config.yaml`.** It never merges, never looks for an override, and never chooses an environment. A local run renders its own (`render-config dev`) and reads it the same way, so local previews deployed.
- **`config.yaml` is generated, never edited or committed.** It's written outside `config/` (the build-output folder, e.g. `build/config/config.yaml`), so `config/` holds only sources and can't be shipped whole by accident; it's gitignored (`sdsi:versioning`). A change goes into the default or an override, then re-render.
- **No default values live in code.** A setting has exactly one source of truth — the config — and reading a missing key is an error, not a silent fallback.
- **Config is validated against a schema before any work starts** — every key's type, allowed values, and range declared up front. The render step validates the merged result; the program validates the `config.yaml` it loads at start too, which catches a hand-edited file or a program newer than its config. A missing, null, mistyped, or out-of-range value stops the run and reports **every** problem at once.
- **Provide a validate-config command/task** that checks the rendered `config.yaml` and credential access without doing real work — safe to run as a deploy pre-flight.
- **Derived values are not configured values.** A few values come from the run's own context, never from a setting: the **environment** (written into `config.yaml` by the render step from the override it applied — an override can't set it), the **running version** (read from the artifact's `VERSION` at start, since config ships on its own schedule), and how the run was invoked. Never keep two places that could disagree. They still appear in the validated schema, so validate-config reports what they resolved to.
- **Every non-production surface names its environment and version.** A UI shows a persistent, visible label, all lower case (`dev · 1.0.3`); a command line prints it once, at startup or in its output header; logs carry it per `sdsi:logging`. Whether the label shows is its own setting (`environment_label`), stated in every override and `false` for production, which carries no label — never derived from the environment's name.
- **Never derive one independently toggleable setting from another**, even when they usually move together. State each explicitly in every override; a default that's safe in one deployment and breaks another surfaces late.
- **Environment variables are only for wiring that must exist before config can load** — the folder holding `config.yaml`, mount paths the platform controls. **Never which environment this is:** the environment is chosen once, at render, and travels inside `config.yaml`. Keep the list explicit near the loader; every addition deserves a second look, because it bypasses the schema.
- **Business logic never reads the environment directly** as a substitute for config — that's a second, silently competing source of truth.
- **Placeholders:** a key that must be supplied by an override is written as `<not configured>` in the default file (never a plausible fake value), and the render fails if one survives into `config.yaml`; a key filled in by the render step or at start is written as `<set at runtime>`.
- **Config files hold non-secret settings only.** A secret's *name* can live in config; its value never does (`sdsi:security`).

## API connections

Applies to every way a project calls an API — HTTP clients, SDKs, RPC, webhooks, message brokers — in every project type.

- **Endpoints live in `config/default.yaml`**, grouped per API, so the full list of what the project calls is in one place, easy to review in a diff. An endpoint is a path or operation, never a host.
- **Servers live in `config/override/<env>.yaml`.** Each environment states only the base URL (or host) of each API it uses; the default file holds `<not configured>` for them (placeholders above).
- **The render selects the server by selecting the environment.** No code path, flag, or call site hardcodes or picks a host; the client builds its target from `config.yaml` (server + endpoint).
- **Credentials follow the environment**, pulled at runtime from that environment's secrets store (`sdsi:security`). Config holds only the secret's name; switching environment switches server and credentials together, so a dev run can never carry production credentials.
- **Validate-config checks each API:** every endpoint and server is present and well-formed, and the credential is reachable, without calling the API for real.

**Adding a setting is three steps, in this order:** add the config key → add its named constant (`sdsi:standards`) → add its schema entry. Skipping the schema leaves it unvalidated.

## Where a project type differs

A project type may legitimately refine these rules — a CLI allows per-invocation flag overrides; a website maps config into the framework's settings module. That refinement lives in the project-type companion's `## sdsi:config` section (`ref/<type>.md`, core §1 Step 2), not here.

## Review checklist

Default and override merged at runtime · a `default.yaml` or override file in the artifact or on a target · a target's config folder holding anything besides `config.yaml` · the environment chosen by an environment variable or at program start · an environment name that isn't three letters, or that differs from its override's file name · a `.local` or second override for one environment · a committed or hand-edited `config.yaml` · a non-production UI or command line with no environment and version label, a label shown in production, or a label derived from the environment's name · a default value in code · an environment read inside business logic · a setting with no schema entry · validation that stops at the first error · a secret value in a config file · a fake-but-plausible value in the default file · two settings where one silently derives from the other · no validate-config command · an endpoint path or API host hardcoded in code · a server in the default file, or an endpoint in an override · a credential not tied to the selected environment.
