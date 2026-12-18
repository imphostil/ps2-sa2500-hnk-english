# Hokuto no Ken — SEGA AGES 2500 Vol. 11 (SLPM-62432) — reverse engineering notes

All addresses are EE memory addresses unless noted. Executable conversion: **file offset = address − 0x100000 + 0x80**.

## Disc image
- `Sega Ages 2500 Series Vol. 11 - Hokuto no Ken.iso` — 537,495,552 bytes (262,449 sectors of 2048)
  CRC32 00B1BFD4 · MD5 4193f00fa7c82f7a4c979f3bba7f270a · SHA-1 321e0da3268b521628d6796bd4d6fa95a2f151a9
- **Patch base:** `Sega Ages 2500 Series Vol. 11 - Hokuto no Ken (Japan).bin` (BIN/CUE, MODE2/2352, 1 track)
  617,280,048 bytes · CRC32 45B5AADA · MD5 0fda45d8503a050fbd6254f25487e323 · SHA-1 76861da7a73dfff54c1d25f52efa75c79d8c458f
  User data identical to the .iso, sector by sector.

## File system (ISO9660)
| LBA | Size | File | What it is |
|---|---|---|---|
| 23 | 57 | SYSTEM.CNF | BOOT2 = SLPM_624.32 |
| 24 | 1,288,880 | SLPM_624.32 | main executable (ELF, segment at file 0x80 → 0x100000) |
| 654 | 408,120 | DATA2.BIN | second ELF: Mark III emulator + embedded SMS ROM |
| 854 | 216,576 | MODULE.CLS | IOP modules |
| 960/1091 | — | IOPRP271/300.IMG | IOP |
| 1226 | 1,766,480 | SE.BIN | sound effects |
| 2089 | 473,937,920 | DATA.BIN | FBD2 archive, 64 entries |
| 233504 | 58,972,160 | BGM.BIN | music (streamed; all sectors are Form 1) |

## DATA.BIN
- FBD2: `'FBD2' u32 n, 8 bytes padding, n × (u32 offset, u32 size)`; nested.
- Name → index table in the executable at 0x1E97F0 (0x24 bytes each: 32-byte name + int index).
  Examples: 13 btlmode.pak, 15 common.pak, 34 ldgame.pak, 35 loading.pal, 36 loading.tex, 37 mk3.pak, 49 title.pak.
- Entry 0 ("a00.bin"): 450,000,000 bytes of filler at offset 0x800 → free space (now holds the AI notice texture).
- Compressed files: `u32 size | u8 level | 'CMP'`. Routines: dispatch 0x13A8E0; level 0 raw; 1–3 RLE (0x13A670);
  4 Huffman (0x13A450); 5 LZSS 4 KB (0x13A170: ring starts at 1, MSB-first flags, 1 = literal,
  copy = 12-bit ring offset + (length − 2) in 4 bits, offset 0 = end). `tools/cmp.py`, compressor `tools/lzss5.c` (optimal parse).
- Textures: `GBIX` + `PVRT` (format 0x09/0x64 = 8 bpp, PSMT8 swizzle; (8,0x60) RGBA5551; (9,0x60/0x61) RGBA32);
  palettes `PVPL` (RGBA, alpha 0–0x80, CSM1 order), often in a sibling package. `tools/tex.py`, `tools/dumptex.py`.
- Lesson: `tools/extract.py` must read nested children from the decompressed buffer, not from the disc.

## Text format
- The only Shift-JIS on the disc is the save title "北斗の拳プレイデータ" (0x1F0900).
- Text is stored in the **executable** as **u32 glyph indices** into per-screen atlases, in first-appearance order;
  `-1` = new line, `-2` = half space, `-3` = end. `tools/hnktext.py`, tables in `tables/`, Japanese script in `script/`.

| Block (file offset in SLPM) | Msgs | Glyphs | Atlas | Content |
|---|---|---|---|---|
| 0x0F7744–0x0F8DC0 | 19 | 119 | 15.20_3 (16×32, 16/row) | memory card, Yes/No, "press Start" |
| 0x0F16B8–0x0F5758 | 109 | 452 | 2x.1.0–4 / 26.1_0–4 (24×24, 10/row) | story |
| 0x0FA320–0x0FB240 | 53 | 187 | 17.1_18 (16×16) | boss speech balloons |
| 0x12FF10, 0x130CE0 | 18 | 47 | 19.1_1 (A–Z 0–9 ,."-/&():;) | credits (already English) |

- Pointers: memory card tables 0xF87A0, 0xF87D0, 0xF8800 (9 each), 0xF8D60 (4); Yes/No 0xF8D70, Start 0xF8D90.
  Story: 109 pointers at 0xF5790. Fights: (pointer, character flags) pairs at 0xFB280–0xFB440.

## Build
- `tools/build_all.py <original .bin> --iso <original .iso> --name "<name>"`: checks CRC32 45B5AADA, applies every screen,
  rewrites sectors with EDC/ECC (`tools/disc.py`), writes .bin/.cue, .iso, and both .xdelta patches (xdelta3 3.1.0, verified by decoding).

## Text routines (all changed to 1 byte per character + proportional widths)
- **Memory card** 0x1711D0 (a0 = message, f12/f13 = x/y): `lw a2,0(s5)` at 0x171248 → `lb`; step 4→1 (0x1713D4);
  fixed 16.0 advance at 0x1713BC replaced by a `jal` to a cave reading the width table at 0x1F76D0 (cave 0x1F78D0).
  Latin atlas drawn into 15.20_3 (caps 18 px, 2 px horizontal / 3 px vertical margins: bilinear filtering bleeds between cells).
- **Attract** 0x166D00 (same atlas): six `lw`→`lb` at 0x166D68…0x166EC4, advance 0x166EB0–B8.
  "Press the START button" (0xF10D0) centered at x 320 (0x166F84); "Demo Play" (0xF1110) centered at x 556 (0x166F2C).
  Lesson: replacing an atlas affects every routine that uses it.
- **Story** 0x169380 (24×24 cells, page = index/100): `lw`→`lb` at 0x16943C, step at 0x1695FC, width `jal` at 0x1695D0;
  typewriter count at 0x16909C/0x1690C8 (sll 2→0) and 0x1690BC/0x1690D4 (`lw`→`lb`). Width table 0x1F1640, code 0x1F17D0.
  English uses 9,150 of 16,592 bytes. Limits: 384 units per line, no more lines than the original.
- **Boss balloons** 0x173F60 (side 0 x 72, side 1 x 408, y 56): `lw`→`lb` at 0x1740B4/0x1740D0/0x1741F4, step 0x1741F0,
  width `jal` 0x1741DC. Messages picked by 0x1742C0 from master table 0xFB440 (flags kept). Limits: 160 units, 2 lines.

## Screens
- **GAME SELECT** (DATA 37.1, palettes 37.0) — `tools/gameselect.py`: descriptions 37.1_21/22 (3 lines of 256 px split into halves);
  titles in 37.1_30 measured with a diagnostic build: SEGA AGES = strips (144–255,y0)+(144–255,y32)+(160–191,y64) = 256 px;
  MARK III = (160–255, y96/y128/y160) = 288 px. "決定" → "OK" (x 182–255, y 226–253).
- **Mark III copyright screen** 37.1_20 — `tools/mk3title.py`: title = strip x0–255 y0–31 + continuation x0–31 y32–63;
  copyright block = x0–223 y64–127 (4 lines of 16 px; the 4th credits phalanX, Hiei- and Midna).
- **Title screen** (DATA 49.1_28/29) — `tools/titlescreen.py`: line 1 = 28 y0 + 28 y32 (256 px); line 2 = 28 y64/y96 + 29 y0/y32 (512 px).
- **OPTIONS** 39.1_19 — `tools/options.py` + generic `tools/words.py` (new word inside the original ink box + 8 px, squeezed if needed).
- **LOAD GAME** 34.1_22 — `tools/loadgame.py`: "第N章" (x 0–72) and title (from x 88; the title sprite has the ORIGINAL title width).
- **Pause + move cards** 15.20_4 — `tools/hud.py`: stone background rebuilt with cv2.inpaint. The stripe at x 176–182 is a slice
  of the pause modal border (stretched by the game): do not erase. On at x ~186, Off in x 224–250.
- **Special move names** 17.1_32–35 (lines of 512 px split across texture pairs) and **stage clear phrases** 15.20_2 — `tools/specials.py`.
- **Chapter title cards** 2x.1.10–13 / 26.1_10 — `tools/chaptercard.py`: the game glues 第 + number + 章 →
  "Chap" ends at x 30 of the 第 cell, "ter N" starts at x 1 of the number cell, 章 left empty.
- **Credits** — `tools/credits.py`: table of 20 × 24-byte entries at 0x131980 (delay, type 3 text / 6 end, pointer, color, scale, lines),
  read at 0x19BE8C/0x19BE94. Copied to free space with an extra screen "2026 / TRANSLATED BY IMPHOSTIL".
  Text starts at x 256; widths 16, space 12, half space 8; lines centered in x 256–640.
- **BATTLE MODE** (DATA 13.1, palettes 13.0) — `tools/battlemode.py`: commands 13.1_9 (keep ○/× icons at x 192–212),
  names 13.1_10/11, stage previews 13.1_12–23 (name area inpainted and rewritten).

## Battle Mode character select (research only, no patch)
- `$gp` = 0x2423F0 (crt0, 0x100170). Select screen ~0x199F00–0x19AEFC, struct in `$s4`: +0x10 hero cursor (0..2),
  +0x18 opponent cursor (0..4), +0x1C stage. On exit (0x19A818): 0x24F02C hero, 0x24F030 opponent, 0x24F038 stage.
- Hero → table 0x1F0C00 [2,1,0x64] → PLAYER system 0x161870 (ken.pak, rei.pak, toki.pak, ken_b.pak only).
  Opponent → 0x1F0C10 → ENEMY system 0x192970 (AI; shin/jyagi/yuda/souzar/raou.pak + motion paks).
- Conclusion: bosses have no player data; making them playable or adding 2P would require new engine code.

## Mark III (DATA2.BIN, LBA 654)
- 128 KB SMS ROM at DATA2.BIN + 0x367A0 ("TMR SEGA" at +0x3E790). MD5 6c60481dfced83b4fff906eff727b78a, CRC32 782DA319.
  Not identical to the known Japanese cart dump (CRC32 24F5FE8C).
- English translation applied unchanged: IPS by phalanX (hacking), Hiei- and Midna (translation), v1.0 2017-01-04,
  https://www.romhacking.net/translations/3381/ — `tools/mk3.py`, `tools/ips.py`.
- Test-only infinite HP (env `MK3_INFHP=1`): damage at ROM 0x1FEE (`ld hl,DB93 / ld a,(hl) / sub b`), `sub b` at 0x1FF2 → `or a`.

## AI notice screen — `tools/aviso.py`, `text_en/aviso_ia.txt`
- Loading module 'ldng': init 0x19B1B0 (loads loading.pal = entry 35 and loading.tex = entry 36, and shows the loading screen),
  show 0x19B140, hide 0x19B0E0, draw 0x19AF00. Sprite call 0x1443F0 (struct: x, y, z, sx, sy, …, texture group, index, flags);
  flags 0 = top-left origin, 0x4005 = centered/additive.
- COMM scene 0x13B2F0 (state at 0x24EFF2): state 3 hides the loading screen and moves on.
- Notice texture 512×256 (gid 0x1486, palette 0x1482) in a `FBD2/TEXD` written to DATA.BIN entry 0; table size patched.
- Hooks: 0x19B214 (init: also load a00.bin via 0x13AED0, set flag), 0x19B248 and 0x19B16C (create textures from a00.bin),
  0x19AF74 (draw the notice at (64,96) and count frames), 0x13B3F8 (hold COMM until 600 frames, then clear flag and hide).
- Lessons: `jr ra` reads `ra` before its delay slot; the flag must be set before textures are created.

## Memory card save name — `tools/savetitle.py`, `text_en/savetitle.txt`
- Original title at 0x1F0900 (24 bytes), copied into icon.sys+0xC0 by 0x162FB0 (lui 0x162F90 / addiu 0x162FB0);
  line break offset written by 0x162E14 (`addiu v0,zero,8`). New title in full-width Shift-JIS (max 68 bytes) in free space.
- The PCSX2 window title comes from the emulator's GameIndex database (by serial) and cannot be changed by the patch.
