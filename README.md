# rackmix

A headless stage box for bands that play to backing tracks with a digital mixer.

> **Status:** concept. There is no code yet.

## What it does

A small fanless computer sits in the rack, wired to the mixer by USB and Ethernet. It starts with the rack's power, needs no screen and no internet, and survives being switched off at any time.

- **Playback:** click, spoken cues and stems go to the mixer over USB, one channel each. Mixing stays on the desk.
- **Live view for the whole band:** everyone opens a browser on their own phone or tablet and sees bar, beat, current and next chord, section and the next lyric line, in time with the click (target: within 20 ms).
- **Mixer automation:** marks in the song trigger changes on the desk over OSC, such as raising the guitar during a solo, turning the vocal delay on for a few lines, or keeping the reverb on only while a song is playing.
- **Simpler mixer setup:** common configuration tasks on the mixer, without clicking through the mixer's own editor.

## Principles

- **Audio never goes over the network.** If the Wi-Fi drops, the show goes on.
- **Events, not a position stream.** The box sends "song 7 starts at time T"; each device syncs its clock and computes the position itself.
- **Read-only system.** Shows are imported from a USB stick into a new folder and switched over atomically.
- **The desk has the last word.** Automation never blocks playback, and anyone at the mixer can override it.
- **Intents, not mixer commands.** A show says "lead guitar +4 dB", not an OSC address. A mixer adapter maps roles to channels and effects.

## Mixers

Mixer support is a plugin behind a narrow interface: OSC for control, USB for multichannel audio.

- **First target:** Behringer X Air series (XR18).
- **Planned:** X32 / M32 family (OSC very close to X Air), then others such as Wing through their own adapters.

## Stage files

A show is one self-contained file in an open format, described by a JSON Schema. Any tool can produce one.

## Hardware

The reference box is a used Dell Wyse 5070 (fanless, x86-64) with an M.2 SATA SSD, running Debian. An optional ESP32 status display on the rack front shows QR codes for the Wi-Fi and the web UI, plus status and warnings.

## Related projects

[mtrack](https://github.com/mdwn/mtrack) (candidate audio engine), [xair-api](https://github.com/onyx-and-iris/xair-api-python) (OSC for X Air), [XRack](https://github.com/chrisse1/XRack), [BandPilot](https://github.com/herve8940/BandPilot), [LibreTracks](https://libretracks.com/docs/).

## License

rackmix is free software under the [GNU General Public License v3.0 or later](LICENSE) (`GPL-3.0-or-later`).

---

Behringer, X Air, XR18, X32, Midas, M32 and Wing are trademarks of Music Tribe. rackmix is not affiliated with Music Tribe.
