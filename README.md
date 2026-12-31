# Krumb

A beat studio in one small file: patterns, piano roll, playlist, mixer and your VST3 plugins. Less than 1 MB, no installer, made to run on old and slow computers.

**[Download for Windows](https://github.com/keterbeats/Krumb/raw/HEAD/Krumb.zip)** · [32-bit, for very old computers](https://github.com/keterbeats/Krumb/raw/HEAD/Krumb32.zip) · [Source](https://github.com/keterbeats/Krumb/raw/HEAD/Krumb-src.zip)

Unzip it anywhere, a USB stick too, and start `Krumb.exe`. Everything it keeps lies next to it: `Projects`, `Samples`, `Presets`, `Plugins`, `Recorded`. The only thing it puts elsewhere is a shortcut on the desktop, once.

## What is in it

- **Channel rack**: steps, volume, panning, mute, cut groups, swing. *Graph* edits velocity, panning, pitch and rolls of every step. Samples: WAV, MP3, FLAC, OGG and what else Windows can read.
- **Piano roll**: draw, paint, slice, slide notes for samples (808s), ghost notes, and a lane for velocity, panning, pitch and rolls.
- **Sampler**: volume and pitch envelopes with a picture and an LFO, a filter on Mod X and Mod Y, Trim, reverse, loop.
- **Playlist**: patterns, audio and automation clips on 100 tracks.
- **Mixer**: 64 tracks and the master, 8 effects on each, sends from any track to any other. Plugins that are late are evened out.
- **Automation**: right click a knob, or press *Learn* and move any control. *Point* sets corners, *Curve* draws by hand.
- **Recording**: arm a mixer track, hear yourself dry or through its plugins, press R.
- **Mixer presets**: right click a track to save it with all its plugins, or drag it on another track to copy it (Shift moves it).
- **Peaks**: a number on every track, one click starts them anew.
- **Mono** in the menu of a slot can save up to half on a voice.
- **Freeze**: turns a mixer track into sound, and its plugins stop using the processor.
- There are no built-in effects or synths. It uses your VST3 plugins: *Find VST3*, and stars for favourites. VST2 is not supported.
- A project is one file with its samples inside. *Export* writes WAV.

## Keys

| Key | |
|---|---|
| Space | play, stop |
| L | pattern or song |
| R | record |
| F5 F6 F7 F8 F9 | playlist, rack, piano roll, plugins, mixer |
| F2, F4 | rename, next empty pattern |
| P B D T C E S | draw, paint, delete, mute, slice, select, slip (in the piano roll: slide) |
| Ctrl+B, Ctrl+Q, Ctrl+L | duplicate, quantize, legato (in the rack: to a free mixer track) |
| Ctrl+T, Ctrl+M | play with the computer keys (right click *Keys* for scales), metronome |
| Ctrl+H, F11 | stop every sound, whole screen |
| Ctrl+S, Ctrl+N, Ctrl+R | save, save new version, export |
| Ctrl+Z, Ctrl+Alt+Z | undo, redo |
| Right button | removes notes and clips |
| Up, Down, Enter in the browser | listen, replace the sound of the chosen channel |
| Ctrl, Shift, Alt while dragging | select, copy, ignore the grid |

## Licence

GPL v3. VST is a trademark of Steinberg Media Technologies GmbH.
