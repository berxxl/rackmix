# rackmix

A headless companion box for digital mixers that offer OSC control and multichannel USB audio, such as the Behringer XR18.

> **Status:** concept. There is no code yet.

## What it does

A small fanless computer sits in the rack, wired to the mixer by USB and Ethernet. It starts with the rack's power, needs no screen and no internet, and survives being switched off at any time. Everything is controlled from a browser on a phone, tablet or laptop. No app needs to be installed.

Each use case works on its own. Use only the ones you need.

- **Mixer control in the browser:** set up and control the mixer from any browser, with no app to install. Common tasks take fewer steps than in the mixer's own editor app.
- **Multitrack recording:** record every input channel of the mixer over USB with one tap, for example a whole rehearsal or gig.
- **Backing tracks and cues:** click, spoken cues and stems go to the mixer over USB, one channel each. Mixing stays on the desk.
- **Live view for the whole band:** while tracks play, everyone sees bar, beat, current and next chord, section and the next lyric line in the browser of their own phone or tablet, in time with the click (target: within 20 ms).
- **Mixer automation:** marks in a song trigger changes on the desk over OSC, such as raising the guitar during a solo, turning the vocal delay on for a few lines, or keeping the reverb on only while a song is playing.

## Principles

- **Audio never goes over the network.** If the Wi-Fi drops, the show goes on.
- **Events, not a position stream.** The box sends "song 7 starts at time T"; each browser on a phone or tablet syncs its clock with the box and computes the position itself.
- **Read-only system.** Only imports and recordings write, each to its own place. Shows are imported from a USB stick into a new folder and switched over atomically.
- **The desk has the last word.** Automation never blocks playback, and anyone at the mixer can override it.
- **Intents, not mixer commands.** A show says "lead guitar +4 dB", not an OSC address. A mixer adapter maps roles to channels and effects.

## Mixers

Mixer support is a plugin behind a narrow interface: OSC for control, USB for multichannel audio.

- **First target:** Behringer X Air series (XR18).
- **Planned:** X32 / M32 family (OSC very close to X Air), then others such as Wing through their own adapters.

## Stage files

A show is one self-contained file in an open format, described by a JSON Schema. Any tool can produce one.

## Hardware

rackmix targets two kinds of box: a Raspberry Pi and small fanless x86-64 PCs. The x86 reference is a used Dell Wyse 5070 with an M.2 SATA SSD, running Debian. An optional ESP32 status display on the rack front shows QR codes for the Wi-Fi and the web UI, plus status and warnings.

## Installation

rackmix is meant for musicians, not for system administrators. The plan:

- **Ready-made images** for the Raspberry Pi and for x86-64 boxes such as the Wyse 5070: flash the image, plug in the mixer, open the browser.
- **Setup scripts** in this repo build those images. They install and configure the audio stack (JACK or PipeWire), the services, the read-only system and the stage Wi-Fi. Advanced users can run them on a plain Debian system.

## How this project is built

rackmix is implemented with AI. The code is written with [Claude Code](https://claude.com/claude-code), and a human maintainer decides what gets built and reviews every change.

Development is spec-driven with [OpenSpec](https://github.com/Fission-AI/OpenSpec):

1. Every feature starts as a change proposal in [`openspec/changes/`](openspec/changes/): proposal, specs, design and tasks.
2. The implementation follows the tasks and keeps code and specs in sync.
3. When a change is done, its specs move to [`openspec/specs/`](openspec/specs/), which describe how rackmix behaves today.

[CLAUDE.md](CLAUDE.md) holds the conventions for AI agents and humans alike. To contribute, start with a change proposal rather than code, with or without an AI assistant.

## Related projects

[mtrack](https://github.com/mdwn/mtrack) (candidate audio engine), [xair-api](https://github.com/onyx-and-iris/xair-api-python) (OSC for X Air), [XRack](https://github.com/chrisse1/XRack), [BandPilot](https://github.com/herve8940/BandPilot), [LibreTracks](https://libretracks.com/docs/).

## License

rackmix is free software under the [GNU General Public License v3.0 or later](LICENSE) (`GPL-3.0-or-later`).

---

Behringer, X Air, XR18, X32, Midas, M32 and Wing are trademarks of Music Tribe. rackmix is not affiliated with Music Tribe.
