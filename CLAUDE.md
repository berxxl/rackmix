# CLAUDE.md

Guidance for Claude Code (and other AI agents and humans) working in this repository.

## What this is

rackmix is a headless companion box for digital mixers that offer OSC control and multichannel USB audio, starting with the Behringer XR18 (X Air series). It runs on a small computer in the rack, without a screen, and is used from a browser on a phone, tablet or laptop. Read [README.md](README.md) for the use cases and principles, and [openspec/config.yaml](openspec/config.yaml) for the condensed project context.

The intended users are musicians without a software background. Installing and running rackmix must not need a terminal: users flash a ready-made image, plug in the mixer and open a browser.

## Status

Concept. There is no code yet. Work starts with the first OpenSpec change.

## How we work

This project is implemented with AI (Claude Code) and follows spec-driven development with [OpenSpec](https://github.com/Fission-AI/OpenSpec). A human maintainer decides what gets built and reviews every change.

- Planning: `/openspec-propose <idea>` creates proposal, specs, design and tasks under `openspec/changes/<name>/`.
- Exploring before planning: `/openspec-explore`.
- Implementation: `/openspec-apply-change <name>` works through `tasks.md` and ticks the boxes.
- Revising a plan: `/openspec-update-change <name>`.
- Finishing: `/openspec-archive-change <name>` merges the spec deltas into `openspec/specs/`.
- Check: run `openspec validate --all --strict` after editing specs.
- Specs describe observable behaviour (SHALL plus WHEN/THEN scenarios). Technology choices belong in `design.md`.
- If the implementation needs to differ from the spec, update the change's artifacts first. Do not let code and spec drift apart.
- No code without a change: every feature starts as an OpenSpec change.

## Technology

- **Programs:** Python 3.12 with `uv` (one workspace, one `uv.lock`).
- **Web UI:** React and TypeScript, built once and served by the box.
- **Mixer adapters:** Python plugins discovered through entry points. The X Air adapter is the first one. A mixer-specific detail never leaks into the core: the core speaks in roles and intents ("lead guitar +4 dB"), the adapter maps them to channels, effects and OSC addresses.
- **Audio:** multichannel USB audio through the system's audio stack (JACK or PipeWire, decided in a change). Playback and recording run in their own processes.
- **Open-source building blocks** (candidates, each to be checked in a change): mtrack (audio engine, GPL-3.0), xair-api (OSC for X Air, MIT).

## Distribution

Users get rackmix as an image, not as a package to install:

- **Images:** a Raspberry Pi image and an x86-64 image (reference: Dell Wyse 5070). Flash, boot, done.
- **Setup scripts:** the images are built by scripts in the repo that install and configure everything rackmix needs: system packages, the audio stack (JACK or PipeWire), systemd services, a read-only root file system and the stage Wi-Fi. The same scripts set up a plain Debian system for advanced users.
- **Updates:** a new image or an update file on a USB stick, never a terminal.

## Conventions

- **Language:** everything in the repo is English: code, comments, docs, specs, commit messages. The UI goes through i18n so that more languages can be added.
- **Users first:** every setting a musician needs is reachable in the browser. Error messages say what to do, not what failed inside.
- **Playback first:** nothing may block or disturb running audio: no module, no mixer command, no network problem.
- **Read-only system:** only imports and recordings write, each to its own place. Imports switch over atomically.
- **Trademarks:** no mixer brand names in package, module or project names. Behringer, X Air, XR18, X32, Midas, M32 and Wing are trademarks of Music Tribe.
- **Licence:** code is GPL-3.0-or-later. The JSON Schema of the stage file will get its own folder under MIT or CC0.
- **Tests:** every task lands its own tests. Tests must run without a mixer: use a fake OSC server and a fake audio device.
- **Simplicity:** build the smallest thing that fully meets the spec. No options or abstractions the specs do not ask for.
- **Git:** do not commit, push or open PRs unless asked.
