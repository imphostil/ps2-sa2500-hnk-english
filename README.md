# SEGA AGES 2500 Vol. 11 Hokuto no Ken (PS2, SLPM-62432) — English translation kit

This folder rebuilds the English translation from your own copy of the game and produces the `.xdelta` patches.
For the ready-made patch and how to apply it, see `release/Hokuto no Ken English v1.0/README_EN.txt`.
For a step-by-step guide to everything that was done, see `STUDY.md`. Technical notes: `NOTES.md`.

## AI notice
This translation was made with the help of artificial intelligence (AI). Please support the teams and romhackers
who translate games through their own effort, knowledge and dedication, without needing this kind of tool.

**This patch is free and always will be.** Do not sell this patch or the patched game. Made by fans, for fans.
Only the patch is distributed: you need your own copy of the game. Never share game files.

## 1. Requirements
| Input | Size | CRC32 | MD5 |
|---|---|---|---|
| Redump `.bin` (MODE2/2352, 1 track) | 617,280,048 | `45B5AADA` | `0fda45d8503a050fbd6254f25487e323` |
| 2048-byte `.iso` (optional, for the OPL patch) | 537,495,552 | `00B1BFD4` | `4193f00fa7c82f7a4c979f3bba7f270a` |

Software: Python 3 with `numpy pillow opencv-python-headless capstone`, a C compiler for `tools/lzss5.c`
(`gcc -O2 -o tools/lzss5 tools/lzss5.c`) and xdelta3 at `tools/xdelta3` (if missing, the build uses its own VCDIFF encoder).
Fonts: DejaVu (free license), read from `/usr/share/fonts/truetype/dejavu/` (change `D` in `tools/imgtext.py` if needed).

## 2. Build
```
python3 tools/build_all.py "<original .bin>" --iso "<original .iso>" --name "Hokuto no Ken English v1.0"
```
Output in `out/`: `.bin`, `.cue`, `.iso`, `<name>.xdelta` (for the .bin) and `<name> (ISO).xdelta`.
Expected results for v1.0: `.bin` CRC32 `D2C360FE`, `.iso` CRC32 `7771360B`.
Test-only option: `MK3_INFHP=1` (infinite HP in the Mark III game; never use it for a release).

## 3. Applying a patch
Delta Patcher (Original file + XDelta patch + Apply patch), Rom Patcher JS (https://www.marcrobledo.com/RomPatcher.js/)
or `xdelta3 -d -s original.bin patch.xdelta patched.bin`. For a `.bin`, create a `.cue`:
```
FILE "patched.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

## 4. Folder structure
```
tools/      scripts (one per screen: memcard.py, story.py, fight.py, ... ; build_all.py runs them all)
text_en/    ALL English text, one file per screen (translate these for another language)
tables/     character tables for the Japanese atlases
script/     original Japanese text, decoded
mk3/        phalanX / Hiei- / Midna's IPS for the Mark III game
release/    release packages
docs_pt/    Portuguese versions of the documentation
work/ out/  generated (not part of the kit)
```

## 5. Where each text lives
| Screen | Source | Script / text file |
|---|---|---|
| AI notice at boot | DATA.BIN entry 0 + code hooks | aviso.py / aviso_ia.txt |
| Memory card + attract | SLPM 0xF7744, atlas 15.20_3 | memcard.py / memcard.txt |
| Save name | SLPM (icon.sys title) | savetitle.py / savetitle.txt |
| Game Select | DATA 37.1_21/22/30 | gameselect.py / gameselect.txt |
| Title copyright | DATA 49.1_28/29 | titlescreen.py / title.txt |
| Options | DATA 39.1_19 | options.py / options.txt |
| Load Game | DATA 34.1_22 | loadgame.py / loadgame.txt |
| Story | SLPM 0xF16C0, atlases 2x.1.0 | story.py / story.txt |
| Chapter cards | DATA 2x.1.10–13, 26.1_10 | chaptercard.py / chaptercard.txt |
| Pause + move cards | DATA 15.20_4 | hud.py / hud.txt |
| Boss balloons | SLPM 0xFA320, atlas 17.1_18 | fight.py / fight.txt |
| Special moves, stage clear | DATA 17.1_32–35, 15.20_2 | specials.py / specials.txt |
| Battle Mode | DATA 13.1_9–23 | battlemode.py / battlemode.txt |
| Credits | SLPM 0x131980 | credits.py / credits.txt |
| Mark III copyright screen | DATA 37.1_20 | mk3title.py / mk3title.txt |
| Mark III game | DATA2.BIN + 0x367A0 | mk3.py + mk3/ips_original |

## 6. Characters
Fonts are drawn by the scripts from DejaVu. Text routines read 1 byte per character with proportional widths.
Credits font: A–Z, 0–9 and `,."-/&():;` only. Save name: letters, digits and spaces (full-width Shift-JIS).

## 7. Testing
PCSX2 (default settings, hardware renderer; boot from scratch after changing the executable — savestates keep old code)
and a real PS2 with OPL (`.iso`; if music stutters or is missing, copy the `.iso` again so it is not fragmented).

## 8. Not translated / known issues
Voices (Japanese audio); PCSX2 window title (emulator database); saves created before patching keep the Japanese name;
the embedded Mark III ROM differs slightly from the known Japanese cartridge dump.

## 9. Credits
IMPHOSTIL — translation and hacking — https://www.youtube.com/@imphostil ·
phalanX (hacking), Hiei- and Midna (translation) — SEGA Mark III English translation, https://www.romhacking.net/translations/3381/ ·
AI assistance: Claude (Anthropic) · Tools: Python, xdelta3, Capstone, Pillow, OpenCV · DejaVu fonts.
Thanks to every group and romhacker who translates without AI.

Unofficial fan project, non-profit. Hokuto no Ken © Buronson & Tetsuo Hara / Coamix, © Toei Animation; game © SEGA.
Please support official releases.
