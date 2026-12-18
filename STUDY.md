# STUDY — How to translate Hokuto no Ken (SEGA AGES 2500 Vol. 11, PS2) without AI

> A cooking recipe. Every step says **what you want**, **what to do, click by click**, **how to know it worked**
> and **what went wrong for us** (so you don't fall into the same hole).
> The numbers are the real ones for this game (SLPM-62432). Everything the kit does automatically is also explained by hand.

---

## Ingredients (what you need)

| Ingredient | What for | Where to get it |
|---|---|---|
| Your own game disc, copied to the PC (Redump `.bin/.cue` or `.iso`) | the "cake" we will decorate | from your own disc (e.g. ImgBurn) |
| **HxD** (hex editor) | look at and change bytes | mh-nexus.de |
| **GIMP** | draw letters on images | gimp.org |
| **PCSX2** (2.x) with its debugger | look at memory and running code | pcsx2.net |
| **Python 3** + `pip install numpy pillow opencv-python-headless capstone` | run the kit scripts | python.org |
| **xdelta3** or **Delta Patcher** | make and apply the patch | github.com/jmacd/xdelta |
| A free font (we used **DejaVu**) | the English letters | dejavu-fonts.github.io |
| Patience and coffee | everything | kitchen |

Kit folders:
```
tools/      all scripts (each screen has its own: memcard.py, story.py, fight.py, ...)
text_en/    ALL the English text, one file per screen (translate here for another language)
tables/     character tables (which letter drawing is which number)
script/     the original Japanese text, already decoded
mk3/        the Mark III IPS patch (by phalanX, Hiei- and Midna)
work/       temporary files (generated)
out/        generated images and patches
```

---

## Step 0 — Words you need to know (the kitchen ABC)

**Byte and hexadecimal.** A byte is a number from 0 to 255. In hexadecimal (base 16) it becomes two "digits": 0–9 and A–F.
`0x41` = 65. `0xFF` = 255. In HxD each pair of characters is one byte.

**Little-endian.** The PS2 stores big numbers "backwards". The number `0x00100000` is stored as `00 00 10 00`.
Whenever you search for a number in HxD, write the bytes in reverse order.

**Address and offset.** *Offset* = position inside a file. *Address* = position in PS2 memory while the game runs.
In this game, the executable `SLPM_624.32` is copied to memory like this:
```
address = file offset - 0x80 + 0x100000
offset  = address - 0x100000 + 0x80
```
Example: the memory card text routine is at address `0x1711D0` → offset `0x711D0 + 0x80 = 0x71250` in the file.

**Pointer.** A number that holds an address. "Message 3 is at 0x1F7744" is a pointer.

**Sector.** The disc is split into 2048-byte data pieces (in a `.bin`, each sector has 2352 bytes: a 24-byte header,
2048 bytes of data and 280 bytes of error correction called EDC/ECC). LBA = sector number.

**Compression.** Some files are "squeezed" to take less space. Before editing, we "unsqueeze" (decompress) them;
afterwards, we squeeze them again.

**Texture, palette and swizzle.** A PS2 image. In 8 bpp each pixel is a number from 0 to 255 that points to a color
in the **palette** (a list of 256 colors). The PS2 stores pixels **shuffled** (swizzled) for speed;
`tools/tex.py` unshuffles (`unswizzle8`) and shuffles back (`swizzle8`).

**MIPS instruction.** The PS2 processor (EE, a MIPS R5900) reads 4-byte instructions. The ones we used most:

| Instruction | What it does | Example |
|---|---|---|
| `lw  r, n(b)` | reads 4 bytes from memory | `lw a2, 0(s5)` = read the next character (4 bytes) |
| `lb  r, n(b)` | reads 1 byte (signed) | we swapped `lw` for `lb` to use 1 byte per letter |
| `addiu r, r, n` | adds a number | `addiu s5, s5, 4` = move forward 4 bytes |
| `lui r, n` | puts `n` in the upper half | together with `addiu` it builds an address |
| `jal x` | calls the function at `x` | we use it to jump to our own code (a "hook") |
| `jr ra` | returns from the function | |

**Delay slot.** On MIPS, the instruction right **after** a jump (`jal`, `j`, `jr`, `beq`...) runs **before** the jump
happens. And `jr ra` reads `ra` **before** the delay slot. This cost us a crash (see the symptom table).

**Hook.** Replace one game instruction with a `jal` to a piece of our own code, which does the extra work and comes back.
Our code lives in a **cave** (free space left over in the executable).

---

## Step 1 — Check that your disc is the right one

**Goal:** make sure your file is identical to ours, byte by byte. If it isn't, the patch won't work.

1. Open HxD → **Tools → Checksums** (or use https://www.romhacking.net/hash/).
2. Pick the `.bin` (or the `.iso`). Tick CRC-32, MD5 and SHA-1. Click **OK**.
3. Compare:

| File | Size | CRC32 | MD5 |
|---|---|---|---|
| `.bin` (MODE2/2352) | 617,280,048 | `45B5AADA` | `0fda45d8503a050fbd6254f25487e323` |
| `.iso` (2048/sector) | 537,495,552 | `00B1BFD4` | `4193f00fa7c82f7a4c979f3bba7f270a` |

**It worked if:** the numbers match. **Golden rule:** never touch the original; always work on a copy.

---

## Step 2 — Open the box: the files on the disc

**Goal:** know where each file starts on the disc.

1. Open the `.iso` in 7-Zip to see the list, or run `python3 tools/isolist.py "<your .iso>"`.
2. You will see:

| LBA (sector) | Size | File | What it is |
|---|---|---|---|
| 23 | 57 | SYSTEM.CNF | says which executable to boot |
| 24 | 1,288,880 | SLPM_624.32 | **the game program** (it holds the text!) |
| 654 | 408,120 | DATA2.BIN | the Mark III emulator + the original game ROM |
| 1226 | 1,766,480 | SE.BIN | sound effects |
| 2089 | 473,937,920 | DATA.BIN | **everything else**: images, models, fonts |
| 233504 | 58,972,160 | BGM.BIN | music (we don't touch it) |

3. To find a file in the `.iso` with HxD: **position = LBA × 2048**. The SLPM starts at 24 × 2048 = `0xC000`.

**What went wrong for us:** in the `.bin` the math is different (each sector is 2352 bytes and the data starts 24 bytes in).
That's why the kit uses `tools/disc.py`, which converts positions and recalculates EDC/ECC when writing.

---

## Step 3 — DATA.BIN: a box with little boxes inside (FBD2)

**Goal:** understand how to find an image inside DATA.BIN.

In HxD, open the `.iso` and go (Ctrl+G) to the start of DATA.BIN: sector 2089 × 2048 = `0x414800`.
Or extract DATA.BIN with 7-Zip and open it directly. You will see:
```
46 42 44 32   40 00 00 00   00 00 00 00 00 00 00 00   ← "FBD2", 64 entries
00 08 00 00   80 74 D2 1A                              ← entry 0: starts at 0x800, size 0x1AD27480 (450 MB!)
...
```
Format (all numbers little-endian):
```
'FBD2' | u32 count | 8 zero bytes | count × (u32 offset, u32 size)
```
Each entry can be another `FBD2` box (a box inside a box), a compressed file (`CMP`), a texture (`GBIX`)
or a palette (`PVPL`). In the kit's names, `37.1_20` means: entry 37 → child 1 → child 20.

**Useful discovery:** the executable itself has the list of entry names, at address `0x1E97F0`
(each item has a 32-byte name + a 4-byte number). For example: 13 = `btlmode.pak`, 35 = `loading.pal`,
36 = `loading.tex`, 37 = `mk3.pak`, 49 = `title.pak`. And entry 0 (`a00.bin`) is just filler, i.e. free space.

Kit command that extracts everything to `work/data/`: `python3 tools/extract.py`.

**What went wrong for us:** in the first version, the extractor read the children from the disc instead of from the
already-decompressed file. It produced garbage. Always check: a child must start with `FBD2`, `GBIX`, `PVPL` or `CMP`.

---

## Step 4 — Unsqueeze: CMP compression

**Goal:** open the compressed files.

Header: `u32 final size | u8 level | 'CMP'`. The level says the type:

| Level | Type | Routine in the game |
|---|---|---|
| 0 | not compressed | — |
| 1–3 | RLE (repeats) | 0x13A670 |
| 4 | Huffman | 0x13A450 |
| 5 | **LZSS** (the most common) | 0x13A170 |

How level-5 LZSS works (so you can rewrite it in any language):
1. There is a 4096-byte "notebook" (ring buffer) full of zeros. Writing starts at position **1**.
2. Read one **flags** byte. Use its 8 bits **from the highest to the lowest**.
3. Bit = 1 → copy the next byte to the output and to the notebook.
4. Bit = 0 → read 2 bytes: 12 bits = position in the notebook, 4 bits = length − 2. Copy that piece from the notebook.
   Position 0 = end.

`tools/cmp.py` decompresses. `tools/lzss5.c` compresses again (compile with `gcc -O2 -o tools/lzss5 tools/lzss5.c`);
it uses "optimal parsing" so the file ends up the same size as the original or smaller.

**Rule:** the recompressed file must fit in the old file's space (the build checks and stops if it doesn't).

---

## Step 5 — Look at the images (textures)

**Goal:** turn textures into PNG to see where the text is.

1. Run `python3 tools/dumptex.py` → images go to `work/tex2/`, one per texture.
2. Open them in an image viewer. Look for Japanese.

Format details, if you want to do it by hand:
- `GBIX` (u32 8, u32 id, u32 palette id) + `PVRT` (u32 size, u8 9, u8 0x64, u16 0, u16 width, u16 height) + pixels.
- The palette (`PVPL`) is sometimes in **another** package (e.g. the 15.20 atlas palette is in 15.19; the loading palette is
  entry 35). Search for the palette id.
- In the palette, alpha goes from 0 to 0x80 (0x80 = opaque) and the color order is shuffled in blocks of 8 (CSM1);
  `tex.unswz_clut` fixes it.

**What went wrong for us:** the "NOW LOADING" texture (64×64) is **not** swizzled. If an image looks like TV static,
try it without `unswizzle`.

---

## Step 6 — Find the text (the hardest part)

**Goal:** find where the sentences are.

1. First we tried the obvious: searching the executable for Japanese (Shift-JIS). We only found `北斗の拳プレイデータ` (the save name).
2. So we thought: if the letters are in images (atlases), the text must be a **list of numbers**, each number = the position
   of a letter in the atlas.
3. We looked at the story atlas (texture `20.1_0`, 24×24 squares, 10 per row) and wrote down the first letters:
   `１ ９ Ｘ 年 　 世 界 は 核 の 炎 ...`. They were in order! Letter 0, 1, 2, 3... = "order of first appearance".
4. We searched the executable for the sequence `0,1,2,3,4,5` as 4-byte numbers:
   `00 00 00 00 01 00 00 00 02 00 00 00 03 00 00 00 ...` → found at offset `0xF16C0`. It's the story!
5. Special codes: `-1` (`FF FF FF FF`) = new line; `-2` = half space; `-3` = end of message.

Kit tools for this: `tools/firstapp.py` (searches for lists in first-appearance order), `tools/seqsearch.py`,
`tools/hnktext.py` (decodes using the tables in `tables/`).

| Where (SLPM offset) | Messages | Atlas | What |
|---|---|---|---|
| 0xF7744–0xF8DC0 | 19 | 15.20_3 (16×32) | memory card, Yes/No, "press Start" |
| 0xF16B8–0xF5790 | 109 | 2x.1.0–4 (24×24) | story |
| 0xFA320–0xFB270 | 53 | 17.1_18 (16×16) | boss lines |
| 0x12FF10 / 0x130CE0 | 18 | 19.1_1 | credits (already English) |

**Tip for when nothing works:** make a PCSX2 savestate with the text on screen, open the debugger
(**Debug → Open Debugger**), **Memory** tab, and search (Ctrl+F) for the numbers of the letters on screen.

---

## Step 7 — Character table

**Goal:** write down which number is which letter.

1. Open the atlas PNG. Number the squares left to right, top to bottom, starting at 0.
2. In a text file (`tables/story.txt`), write the letters in the same order (10 per row in this atlas).
3. Run `python3 tools/dumpscript.py` → readable Japanese text comes out in `script/story_ja.txt`. Check it against the game.

---

## Step 8 — The size problem: 4 bytes per letter → 1 byte per letter

**Goal:** make the English fit. The Japanese uses 4 bytes per letter, and English sentences have more letters. If every letter
takes **1 byte** instead, there is plenty of room.

How to do it (real example: memory card, routine at `0x1711D0`):
1. In the PCSX2 debugger, set a read *breakpoint* on the message (**Breakpoints** tab → **New → Memory**,
   the message address, tick *Read*). Run the game until the message appears. The debugger stops on the instruction
   that reads the letter: `0x171248: lw a2, 0(s5)`.
2. Swap `lw` for `lb`: the instruction goes from `0x8CA60000` to `0x82A60000` (`lw` has opcode 0x23 and `lb` 0x20,
   in the 6 highest bits). In HxD, at offset `0x71248 + 0x80 = 0x712C8`, the bytes `00 00 A6 8E` become `00 00 A6 82`.
   (Always double-check in the debugger: PCSX2 shows the disassembled instruction.)
3. Find where the pointer moves by 4 (`addiu s5, s5, 4`) and change it to 1 (`addiu s5, s5, 1`).
4. With `lb`, the special codes still work: byte `FF` becomes −1, `FE` becomes −2 and `FD` becomes −3.
5. **Letter widths:** the game always moves 16 pixels per letter (`0x1713BC`). Letters like "i" and "l" leave gaps.
   We replaced that instruction with a `jal` to a cave that reads the right width from a table (one width per letter).

We did this for every text routine:

| Text | Routine | Read (lw→lb) | Advance | Max width |
|---|---|---|---|---|
| Memory card | 0x1711D0 | 0x171248 | 0x1713D4 (4→1), width table at 0x1F76D0 | ~496 |
| Attract ("Press START") | 0x166D00 | 6 places 0x166D68…0x166EC4 | 0x166EB0–B8 | — |
| Story | 0x169380 | 0x16943C (+ count at 0x1690BC/0x1690D4) | 0x1695FC | 384 per line |
| Boss lines | 0x173F60 | 0x1740B4, 0x1740D0, 0x1741F4 | 0x1741F0 | 160, 2 lines |

**It worked if:** the text shows completely, with letters spaced nicely.

**What went wrong for us:**
- Replacing the memory card atlas broke the "Press START" screen, which uses the same atlas. **Before changing an atlas,
  find every routine that uses it.**
- In the story, the "typewriter" effect (letter by letter) counts characters in another routine (0x169094); it also had
  to start counting 1 byte.

---

## Step 9 — Draw the English letters into the atlases

**Goal:** put A–Z, a–z, digits and punctuation into the atlas squares.

By hand, in GIMP:
1. Open the atlas PNG (exported in Step 5). **Image → Mode → Indexed** with the game's palette
   (don't let GIMP invent colors: use "Use custom palette").
2. Pick a similar font (we used DejaVu Sans/Serif Condensed). Write each letter in a square.
3. **Leave 2 free pixels left/right and 3 top/bottom in each square.**
4. Export and re-import with the kit (the kit draws the letters by itself: `tools/glyphs.py` + `tools/texedit.py`).

**Why the margins?** The PS2 smooths the image (bilinear filter) and "pulls in" a little of the neighbouring square.
Without margins you get dirt and cut letters. The build refuses letters that touch the edge.

---

## Step 10 — Text that is an image (menus, titles, names)

**Goal:** replace drawn words.

General recipe (`tools/words.py` does this by itself, with the lists in `text_en/*.txt`):
1. Find the Japanese word in the PNG and note the rectangle (x, y, width, height) **of the ink** (where there is drawing).
2. Erase the rectangle (transparent color).
3. Write the English word with an outline, **inside the same rectangle**. If it doesn't fit, squeeze it horizontally
   (down to ~70% is still readable) or use a smaller font.
4. Background with a picture (stone, stage photo)? Use GIMP's **Clone/Heal** tool (or `cv2.inpaint`, like the kit)
   to paint the background over the Japanese before writing.

**The sprite secret:** the game doesn't show the whole texture, it shows **pieces** (sprites). Sometimes a piece is exactly
as wide as the Japanese word: write wider and the end disappears.
To find the pieces, make a **diagnostic build**: fill the texture with labels ("A0, A1, A2..." every 8 or 16 pixels),
run the game and take a screenshot. The labels that show up reveal the pieces. We did this for the Game Select title,
the title-screen copyright and the Mark III copyright screen.

---

## Step 11 — Screen diary

| Screen | Where | Tool / text | Care |
|---|---|---|---|
| Memory card | SLPM 0xF7744 + atlas 15.20_3 | memcard.py / memcard.txt | 18 px font, margins |
| Game Select | DATA 37.1_21/22/30 (palette 37.0) | gameselect.py | titles in 3 strips measured by diagnostic |
| Title (copyright) | DATA 49.1_28/29 | titlescreen.py / title.txt | line 1 = 256 px, line 2 = 512 px |
| Attract mode | SLPM 0xF10D0 / 0xF1110 | memcard.py | "Demo Play" centered at x 556 |
| Options | DATA 39.1_19 | options.py | Rumble squeezed to 67% |
| Load Game | DATA 34.1_22 | loadgame.py | the title piece has the original's width |
| Story | SLPM 0xF16C0 (table 0xF5790) | story.py / story.txt | 384 units per line; `check_story.py` |
| Chapter title | 2x.1.10–13, 26.1_10 | chaptercard.py | "Chap" in the 第 piece, "ter N" in the number piece |
| Pause + cards | DATA 15.20_4 | hud.py | the stripe at x 176–182 is the modal border: don't erase |
| Boss lines | SLPM 0xFA320 + atlas 17.1_18 | fight.py | 160 units, 2 lines |
| Special move names | DATA 17.1_32–35 | specials.py | 512 px lines split across 2 textures |
| Stage clear phrases | DATA 15.20_2 | specials.py | 7 strips of 32 px |
| Credits | SLPM 0x131980 | credits.py / credits.txt | text starts at x 256; ~24 letters per line |
| Battle Mode | DATA 13.1_9–23 | battlemode.py | don't erase the ○/× buttons (x 192–212) |
| Mark III copyright | DATA 37.1_20 | mk3title.py | 224×64 px block: 4 lines of 16 px |
| Mark III game | DATA2.BIN + 0x367A0 | mk3.py + IPS | patch by phalanX/Hiei-/Midna |
| AI notice | DATA.BIN entry 0 + hooks | aviso.py / aviso_ia.txt | see Step 14 |
| Save name | SLPM 0x1F0900 | savetitle.py | full-width Shift-JIS letters |

---

## Step 12 — The end credits (one more screen)

**Goal:** add "2026 / TRANSLATED BY IMPHOSTIL" at the end of the credits.

1. The credits are a table of 20 rows of 24 bytes at `0x131980` (SLPM offset):
   `wait in frames | type (3 = text, 6 = end) | text pointer | color | scale | number of lines`.
2. The text uses 4 bytes per letter: A–Z = 0–25, 0–9 = 26–35, `,."-/&():;` = 36–45, space = 46, −1 = new line, −3 = end.
3. The table has no room for another row. So we copied the whole table to free space, put the new row before the "end" row,
   and changed the two instructions that say where the table is:
   `0x19BE8C: lui a0, 0x23` and `0x19BE94: addiu a0, a0, 0x1900` → they now point to the copy.
4. Text always starts at x = 256 and the screen ends at ~640: about 24 letters fit. To center, the kit puts spaces
   (12 units) and half spaces (8 units) in front.

**What went wrong for us:** "2026 TRANSLATED BY IMPHOSTIL" on one line went past the edge. It became two lines.

---

## Step 13 — The original SEGA MARK III game

**Goal:** put the 1986 Hokuto no Ken included on the disc into English, using the patch made by others.

1. The Master System ROM is **inside** `DATA2.BIN`. How to find it: search for the text `TMR SEGA` (the header of every Master
   System ROM). It sits 0x7FF0 bytes after the start of the ROM. We found it at `0x3E790` → the ROM starts at `0x367A0`,
   is 128 KB (0x20000 bytes) and begins with `F3 ED 56 31` (the first Z80 instructions).
2. Copy those 128 KB to a file (in HxD: **Edit → Select block**, start `367A0`, length `20000`, copy and paste into a new file).
   That is the `.sms`.
3. Apply the IPS by **phalanX, Hiei- and Midna** (romhacking.net/translations/3381) with Lunar IPS or Rom Patcher JS.
4. Paste the 128 KB back at the same place in `DATA2.BIN` (same size, **paste-write over**, not "insert").

**Careful:** the ROM on the disc is **not identical** to the Japanese cartridge the patch was made for (its CRC is `782DA319`,
the cartridge's is `24F5FE8C`). We checked that the parts the patch changes are the same, and the game was tested, but play it
to the end. **Credits:** the patch is theirs and was applied unchanged; they are credited on the copyright screen and in the README.

**Extra (testing only):** infinite HP. Ken's damage is subtracted at ROM `0x1FEE`: `ld hl,DB93 / ld a,(hl) / sub b / ld (hl),a`.
Replacing the `sub b` (byte `90` at `0x1FF2`) with `or a` (`B7`) means HP never goes down.
**What went wrong for us:** we changed the byte at `0x1FF1` (the `ld a,(hl)`), and Ken died in one hit. Count the bytes twice.

---

## Step 14 — The AI notice screen (new code)

**Goal:** show the notice for 10 seconds when the game boots.

What we learned about the "NOW LOADING" screen (by searching for who uses the names `loading.pal` and `loading.tex` in the executable):
- `0x19B1B0` prepares the screen (loads the palette and textures) and already shows the loading screen at boot.
- `0x19B140` shows, `0x19B0E0` hides, `0x19AF00` draws every frame (purple background + stars + "NOW LOADING" + logo).
- Function `0x1443F0` draws a sprite from a record: x, y, z, scale, texture group, image number, mode.
  With mode 0, x/y is the top-left corner.
- The `COMM` scene (`0x13B2F0`) loads the common data and, in state 3, hides the loading screen and moves on to the title.

What we did:
1. **The image:** the notice text in a 512×256 texture (8 bpp, loading palette), inside a `FBD2/TEXD` box,
   written to DATA.BIN entry 0 (`a00.bin`, which was just filler). We changed the size of entry 0 in the DATA.BIN table
   to the size of the box (otherwise the game would try to load 450 MB).
2. **The hooks** (new code in a cave):
   - `0x19B214`: after loading `loading.tex`, also load `a00.bin` (function `0x13AED0` loads a file by name)
     and turn on the "notice flag";
   - `0x19B248` and `0x19B16C`: with the flag on, create the textures from `a00.bin`;
   - `0x19AF74`: with the flag on, draw only the notice image at (64, 96) and count frames;
   - `0x13B3F8`: in the COMM scene, while fewer than 600 frames have passed, return without moving on; then turn the flag
     off and hide the loading screen.
3. The text is in `text_en/aviso_ia.txt`.

**What went wrong for us:**
- `jr ra` with `addiu ra` in its delay slot: `jr` had already read the old `ra` and jumped to the wrong place
  (*R5900 Exception: Jump to unaligned address*). Build `ra` **before** the `jr`.
- We turned the notice on too late: the loading screen had already created the logo textures, and half a logo appeared
  instead of the notice. The flag must be turned on before the textures are created (at `0x19B214`).

---

## Step 15 — The save name on the memory card

1. `北斗の拳プレイデータ` is at `0x1F0900` (24 bytes). The game copies it into `icon.sys` at `0x162FB0`.
2. The new name uses full-width Shift-JIS letters (Ａ = `82 60`, ａ = `82 81`, ０ = `82 4F`, space = `81 40`), because that is what
   the PS2 browser expects. The field holds up to 68 bytes.
3. The new name doesn't fit in 24 bytes: it went to free space, and we changed `0x162F90`/`0x162FB0` (lui/addiu) to point to it.
4. The line break is the byte count of the first line: `0x162E14: addiu v0, zero, 8` → 44.

---

## Step 16 — Write back to the disc

1. Everything must go back to the **same place with the same size** (a bigger file doesn't fit: the next file starts right
   after it).
2. In the `.bin`, every changed sector needs its EDC/ECC recalculated (otherwise the PS2 thinks the disc is scratched).
   `tools/disc.py` does that: `Disc(file).write_bytes(data_position, bytes)`.
3. Read back what you wrote and compare.

---

## Step 17 — Make the patches

1. `python3 tools/build_all.py "<your .bin>" --iso "<your .iso>" --name "Hokuto no Ken English v1.0"`
   does everything from scratch: checks the CRC, applies every screen, writes, creates the `.cue`, the `.iso` and both patches.
2. By hand: `xdelta3 -e -9 -s original.bin translated.bin patch.xdelta`.
3. Always test the patch by applying it again to a clean original and comparing the result
   (`xdelta3 -d -s original.bin patch.xdelta test.bin`; the CRCs must match).
4. The `.iso` for OPL is just the data part (2048 bytes) of each `.bin` sector.

---

## Step 18 — Test

- **PCSX2:** default settings, hardware renderer. After changing the executable, **boot the game from scratch**
  (a savestate keeps the old code in memory).
- **Real PS2 (OPL):** copy the `.iso` again if the music fails (a fragmented file disturbs music streaming).
- Checklist: AI notice → memory card → title → Game Select → Options → Load Game → story → fight → pause →
  specials → stage clear → credits → Battle Mode → Mark III.

---

## Symptom table

| Symptom | Cause | Fix |
|---|---|---|
| Dirt or a piece of a letter next to a text | bilinear filter pulls in the atlas neighbour | 2–3 px margins in each cell |
| End of a word disappears | the sprite has the Japanese word's width | write within the original width or measure with a diagnostic build |
| Pause menu corner cut | we erased a stripe that was the modal border | restore the original pixels |
| "Press START" with garbage | another text uses the same atlas | adjust every routine that uses the atlas |
| Credit cut on the right | text starts at x 256 | lines up to ~24 letters, centered with spaces |
| *Jump to unaligned address* | `jr ra` with `ra` built in the delay slot | build `ra` before `jr` |
| Half a logo instead of the notice | textures created before the notice was turned on | turn it on in the loading init |
| Ken dies in 1 hit (HP test) | byte changed one position too early | change the `sub b` at 0x1FF2 |
| No music on OPL | `.iso` fragmented on the device | copy again / defragment |
| FBD children are garbage | extractor read from the disc, not from the decompressed file | always read from the decompressed buffer |

---

## Quick reference

| What | Address/offset |
|---|---|
| SLPM conversion | offset = address − 0x100000 + 0x80 |
| `$gp` | 0x2423F0 |
| DATA.BIN name table | 0x1E97F0 (36 bytes per name) |
| Load file by name | 0x13AED0 |
| Memory card: routine / width table | 0x1711D0 / 0x1F76D0 |
| Story: messages / table / draw | 0xF16C0 / 0xF5790 / 0x169380 |
| Boss lines: routine / master table | 0x173F60 / 0xFB440 |
| Credits: table / read | 0x131980 / 0x19BE8C–94 |
| Loading: init / show / hide / draw | 0x19B1B0 / 0x19B140 / 0x19B0E0 / 0x19AF00 |
| COMM scene | 0x13B2F0 |
| Save name | 0x1F0900 (copied at 0x162FB0, line break at 0x162E14) |
| Mark III ROM | DATA2.BIN + 0x367A0 (128 KB) |
| Battle Mode (research only) | hero cursor +0x10, opponent +0x18; the player system only has ken/rei/toki/ken_b |

---

## Kit tools

| Script | Does |
|---|---|
| `isolist.py` | lists the files on the disc |
| `extract.py` / `fbd.py` / `cmp.py` | opens the DATA.BIN boxes and decompresses |
| `lzss5.c` | compresses back |
| `tex.py` / `dumptex.py` / `texedit.py` | textures ↔ PNG |
| `mdis.py` | disassembles MIPS code (`python3 tools/mdis.py 1711d0 80`) |
| `firstapp.py` / `seqsearch.py` / `hnktext.py` / `dumpscript.py` | find and decode text |
| `disc.py` | reads/writes sectors with EDC/ECC |
| `ips.py` | applies IPS |
| `build_all.py` | does everything at once |

## Translating into another language

1. Copy `text_en/` to e.g. `text_pt/` and translate each file (don't change the keys on the left of `=`). Today the build reads
   the `text_en/` folder directly inside the scripts: change the folder name there (search for `text_en`) or add a `--text` option.
2. Accents: fonts are drawn by the kit, but each atlas has a limited number of cells: check that there is room.
3. Run the build and check every screen again: other languages are often longer than English, and the limits
   (384 units in the story, 160 in boss lines, ~24 letters in the credits) still apply.
