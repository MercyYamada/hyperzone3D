# HyperZone 3D

**Stereoscopic play of [HyperZone](https://en.wikipedia.org/wiki/HyperZone)'s hidden 3D mode for RetroArch.**

A fork of [libretro/snes9x](https://github.com/libretro/snes9x).
HyperZone has a hidden 3D mode that alternates left/right eye frames for shutter glasses
and drives the glasses through the controller port's I/O pin (`$4201`).
This core follows that signal and shows both eyes at once.

## Install

Get `snes9x3d_libretro.dll` from [Releases](../../releases) and copy it to `RetroArch-Win64\cores`.
Copy `dist/snes9x3d_libretro.info` to `RetroArch-Win64\info` (core name and license in the core list).

Set the aspect ratio to *Core provided*: 8:3 for side-by-side, 4:3 for anaglyph.

## Core options (Quick Menu > Core Options > 3D (Side-by-Side))

| Option | Values | Default |
|---|---|---|
| Stereo 3D Output | ON / OFF | ON |
| Output Format | Side-by-Side / Anaglyph (Dubois red-cyan) | Side-by-Side |
| 60fps per Eye (HyperZone) | ON / OFF (30fps) | ON |
| Stereo Shift (Convergence) | -40 … +40 px (+ = deeper) | 0 |
| Parallax Strength (HyperZone) | 0 … 300 % | 100 % |
| Default REVERSE Controls (HyperZone) | ON / OFF | ON |
| Swap Eyes on Title (HyperZone) | ON / OFF | ON |
| Swap Eyes | OFF / ON | OFF |
| Stereo Mode Always On (HyperZone) | ON / OFF | ON |

With *Stereo Mode Always On* the title-screen code
(Select, Select, A, B, Select, Select, X, Y, Select, Select, L, R, Up) is not needed.
Select toggles 3D in game, as in the original.

## Build

```
cd libretro
make platform=win
```

## Notes from the code author

All code in this fork was written by Claude Opus 5.5.

Written for the Japanese version of *HyperZone*; the HyperZone-specific features check the ROM's code first
and stay off for any other ROM. RAM and ROM addresses this version uses:

- `$7E13B7` stereo flag (the hidden code toggles it), `$7E13B9` bit 1 eye phase, bit 2 in-game 3D on/off
- the NMI writes `$00` (left eye) / `$C0` (right eye) to `$4201`
- per-eye offset tables: `00:8644` BG1, `00:8E52` Mode 7 centre X, `00:8EE0` BG2,
  `06:963F` / `06:9E3F` sprite centre X by depth. *Parallax Strength* scales all of them.

60fps per eye is done by saving state, going back one frame, flipping the eye phase and
rendering two frames again, so it costs about three times the CPU of the stock core.
The far background (BG2) is scrolled from a mid-frame IRQ that expects the phase to have flipped;
while paused the game stops flipping it, so paused frames are dropped and the last good pair stays on screen.
All of this lives in the `Stereo 3D` block of `libretro/libretro.cpp`.

ROM patches are applied to the loaded image in memory only; the ROM file is never changed.

## License

Same as Snes9x: free for non-commercial use only. See [LICENSE](LICENSE).
