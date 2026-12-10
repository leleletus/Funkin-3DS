# Friday Night Funkin' V-Slice for Nintendo 3DS (unofficial demake)

A scaled-down version of Friday Night Funkin' (V-Slice 0.8.7) for the Nintendo 3DS, aimed at the New 3DS / New 2DS XL. It is a fan project, not affiliated with or endorsed by The Funkin' Crew.

**The game files are not included.** This repository and its releases contain only the 3DS program and the tools that convert the official game files. Every player makes their own copy of the data from The Funkin' Crew's official repository (see [Making the game data](#making-the-game-data)).

## What is in it

- Story Mode with every week, Weekend 1 and the LE SSERAFIM collab ("Spaghetti"), Freeplay with every difficulty and variation (Erect, Nightmare, Pico mixes), Character Select (Boyfriend or Pico), options, credits, results, Game Over, week 6 dialogue and the week 7 and Weekend 1 cutscenes.
- V-Slice gameplay rules (scoring, hit windows, health, holds), camera events, note styles, stage effects and Nene's A-Bot speaker.
- Everything is reduced to the 400x240 top screen; Freeplay song capsules and menus use the bottom screen.

Tested on a real New 3DS: the built-in performance test over all 61 song versions gave 59.7 FPS on average, none below 55. It is made for the New 3DS; it has not been tested on an Old 3DS.

## Install

You need a 3DS with custom firmware (Luma3DS) and the game data on the SD card.

| | File | How |
|---|---|---|
| Installable | `funkin3ds.cia` | Copy it to the SD card and install it with FBI. It appears on the HOME Menu. |
| Homebrew Launcher | `funkin3ds.3dsx` | Copy it to `sdmc:/3ds/` and open it from the Homebrew Launcher, started through a game (hold R while opening a game) so it gets all the memory. |

Both read the game data from `sdmc:/3ds/funkin3ds/`. Sound needs `sdmc:/3ds/dspfirm.cdc`, dumped once with the DSP1 homebrew; without it the game runs silently and says so on the title screen.

**Controls:** D-pad or Y/B/X/A for the notes (left, down, up, right), START pauses. In Freeplay, X opens Character Select and Y marks a song as a favourite.

## Making the game data

The data is converted on a computer from the official game files, which this repository only links to as a git submodule ([FunkinCrew/Funkin.assets](https://github.com/FunkinCrew/Funkin.assets), at the V-Slice 0.8.7 commit). The converter reduces the textures to 1/3 for the 3DS screen, bakes the Adobe Animate characters into frames, turns the charts into a compact binary format and re-encodes music and videos.

Requirements (Linux, or WSL on Windows):

- [devkitPro](https://devkitpro.org/wiki/Getting_Started) with `3ds-dev`, `3ds-libvorbisidec` and `3ds-libogg`
- Python 3 with Pillow and NumPy
- ffmpeg

```bash
git clone --recursive https://github.com/leleletus/Funkin-3DS
cd Funkin-3DS
3ds/tools/build_all.sh
```

Copy the folder `3ds/build-data/funkin3ds/` to `sdmc:/3ds/funkin3ds/` on the SD card (about 330 MB). With the FTP server homebrew `ftpd` open on the console, `3ds/tools/deploy_3ds.sh ftp <console IP>` copies it over Wi-Fi. `build_all.sh` also builds `3ds/funkin3ds.3dsx`, and `3ds/tools/build_cia.sh` the `.cia` (needs `makerom`).

### Build everything yourself

`3ds/tools/build_release.sh` converts the game files and builds four files (`--skip-data` reuses the converted data when only the code changed):

- `3ds/release/public/funkin3ds.cia` and `funkin3ds.3dsx`: the program alone, the same as the release downloads.
- `3ds/release/private/funkin3ds-full.cia` and `funkin3ds-full.3dsx`: the program with all the data inside (~330 MB), so nothing else has to be copied to the SD card. They contain The Funkin' Crew's files: keep them for your own console and do not share them.

Technical notes (in Spanish): [docs/3DS_PORT.md](docs/3DS_PORT.md).

## Credits and licences

- **Friday Night Funkin'** by The Funkin' Crew Inc.: ninjamuffin99 (programming), PhantomArcade and evilsk8r (art), Kawai Sprite (music), and everyone credited in the game. "Friday Night Funkin'" and its logo are trademarks of The Funkin' Crew Inc. The game's art, music, sounds and other content are © The Funkin' Crew Inc., all rights reserved, and are not distributed here ([licence](https://github.com/FunkinCrew/Funkin.assets/blob/main/LICENSE.md)).
- The game's source code is Apache 2.0; this 3DS program is released under the same licence ([LICENSE.md](LICENSE.md)).
- [libctru, citro3d and citro2d](https://github.com/devkitPro) (zlib licence), Tremor (BSD licence), [pl_mpeg](https://github.com/phoboslab/pl_mpeg) by Dominic Szablewski (MIT licence).
- From the same author: the [Nintendo Switch port of V-Slice](https://github.com/leleletus/Funkin).
