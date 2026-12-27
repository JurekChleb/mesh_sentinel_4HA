# AGENTS.md

Canonical, model-neutral instructions for every coding agent working in this repository
(Claude Code, Codex/ChatGPT, future agents). `CLAUDE.md` is a one-line adapter that loads
this file — do not put project knowledge there, and do not create model-specific copies.

## Project overview

Mesh Sentinel is a Home Assistant app (formerly "add-on"): a local flight recorder and
diagnostician for the device network. It collects device and network health signals,
stores them locally, correlates failures into one readable incident and names a probable
cause with the evidence behind it. The current release supports Zigbee2MQTT only.

This repository is public and is itself the app repository: the Supervisor clones it
without credentials and builds the app from `addon/`. What is on the default branch is
what users install.

## Working rules

Baseline — identical in every repository, so that this file works on its own where the
shared skills are not installed (cloud sessions, a fresh machine):

- Explain the intended change and wait for confirmation before changing application
  behaviour, public interfaces, data formats or schemas, dependencies, infrastructure or
  deployment configuration, unless the user's request already covers that change — a fix or
  feature the user asked for is covered. If the task can be read in ways that lead to
  materially different changes, ask before changing code; otherwise state the assumption and
  proceed.
- No approval is needed for steps that change no tracked file and touch no production system:
  reading code, docs and git history; running the offline tests, linters and type checks;
  creating a local branch; writing scratch files in `/tmp`; showing a plan or a proposed
  diff in the reply. Do these without asking.
- Never push, merge, deploy, restart a service or run anything against production systems
  or data unless the user asked for it in the same conversation.
- Never read, print, copy or commit `.env` files, credentials, tokens or other secrets
  unless the user asked for that specific operation.
- Changes already present in the working tree when you start (modified, staged or
  untracked) are not yours: do not edit, revert, stash, stage or commit them. If the task
  needs such a file, stop and ask.
- End every task with the report described in *Final report*.

General coding behaviour beyond this is not restated here. It lives in two shared skills
(source of truth: `~/.agents/skills/`). Where they are installed, load them before writing,
changing or reviewing code — `python-baseline` only for Python code:

* `karpathy-guidelines` — how to behave while coding: state assumptions, keep it minimal,
  make surgical changes, define verifiable success criteria.
* `python-baseline` — the Python rules: toolchain, ruff, typing, test discipline, error
  handling, secrets, definition of done.

This file records only what is specific to THIS repository, and overrides the shared
skills wherever they disagree.

## Safety and approvals

- The repository is public. Never commit tokens, broker credentials, or device names and
  addresses taken from a real home network, including in fixtures and documentation.
- The product diagnoses and warns; it never changes the network. Do not add a code path
  that resets, re-pairs or reconfigures anything, or that sends data outside Home
  Assistant (no telemetry, no account, no cloud dependency).
- An active network map scan puts real load on the mesh. It stays opt-in
  (`topology_active_scan: false` by default).
- The tests in `docs/testing.md` and `scripts/simulate.py` run against a live broker and a
  live install. They are the human's to run; do not run them unasked.

## Toolchain

- Backend: Python (`requires-python = ">=3.11"`, CI runs 3.12, the image is built on a
  3.13 base), dependencies in `addon/backend/requirements.txt` and
  `requirements-dev.txt`, installed with `pip`.
- Frontend: React + TypeScript + Vite in `addon/frontend`, `npm`, Node 22 in CI.
- No linter or formatter is configured. Do not add one as part of an unrelated change.

## Repository layout

- `addon/` — the app build context (the Supervisor builds from here).
  - `config.yaml` — app manifest, options and schema.
  - `Dockerfile` — two stages: build the frontend, then the runtime image.
  - `backend/` — Python: collectors, detectors, correlation, storage, API.
  - `frontend/` — the UI served through Ingress.
  - `CHANGELOG.md` — release notes shown to users.
- `tests/` — incident scenarios, collector parsing, API contract, manifest validation.
- `scripts/simulate.py` — fault injection against a live broker.
- `docs/` — architecture, incident catalogue, test plan, roadmap, Polish quick start.
- `repository.yaml` — the app repository descriptor.

## Verification

These are the three jobs CI runs on every push:

```bash
pip install -r addon/backend/requirements-dev.txt
python -m pytest -q                                   # from the repository root
cd addon/frontend && npm ci && npm run build          # type-checks, then builds
docker build --build-arg BUILD_FROM=ghcr.io/home-assistant/amd64-base-python:3.13-alpine3.22 -t mesh-sentinel:ci addon/
```

The suite drives the real service against a real SQLite file with a fake clock and
recorded Zigbee2MQTT payloads. It needs no broker and no Home Assistant.

## Project rules and invariants

- **No model decides anything.** The correlation core is deterministic: every rule is a
  small function, and every incident can be replayed from the stored events.
- **Time is injected, never read.** The engine is handed `now` and never calls the clock.
- **Collectors are split from transports.** Message handling is pure message-to-database,
  with no sockets, so it is testable from a recorded payload.
- Collectors emit only the event-type constants in `mesh_sentinel/models.py`; the rules
  match on those names.
- One open incident per root cause. A false alarm is worse than a late one: a device that
  is briefly offline must produce no incident.
- A manifest the Supervisor rejects makes the app vanish from the store without an error.
  `tests/test_addon_manifest.py` encodes the Supervisor's rules — keep it passing, and
  omit a key instead of setting it to `null`.

## Documentation

- A new rule or incident kind updates `docs/incidents.md`; a change to the data model or
  event flow updates `docs/architecture.md`.
- A change users will notice gets an entry in `addon/CHANGELOG.md`.
- A new or changed app option updates `addon/config.yaml` (options and schema) and the
  options table in `README.md`.

## Deployment

- A release is a push to the default branch with a new `version` in `addon/config.yaml`
  (kept equal to the one in `addon/backend/pyproject.toml`); that is what installed apps
  pick up as an update. Never bump the version or push a release unasked.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`JurekChleb/mesh_sentinel_4HA`), managed with the `gh` CLI.
See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles, each mapped to an identically-named label.
See `docs/agents/triage-labels.md`.

### Domain docs

Single-context repo. `CONTEXT.md` and `docs/adr/` do not exist yet and that is fine — the
skills create them lazily when a term or a decision actually gets resolved, and skip them
silently until then. Do not create a second ADR location. See `docs/agents/domain.md`.

## Final report

End every task with:

1. **Changed files** — each one, and why.
2. **Verification** — each command from *Verification* with its result, and explicitly
   what was *not* run and why.
3. **Status** — the furthest step actually reached: `changed` (working tree only) /
   `tested` (verification passed) / `committed` (hash and branch) / `pushed` (branch, PR) /
   `deployed` (only if you verified it running). "Tested" is not "deployed".
4. **Documentation** — what was updated, or why nothing was needed.
5. **Risks and open questions** — including foreign uncommitted changes you left alone.
