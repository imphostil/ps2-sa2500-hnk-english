# SEGA AGES 2500 Series Vol. 11 Hokuto no Ken (PS2) — English Translation v1.0
 
| | |
|---|---|
| Patch version | 1.0 (December 2026) |
| Base game | SEGA AGES 2500 Series Vol. 11 Hokuto no Ken (Japan), SLPM-62432 |
| Format | xdelta (VCDIFF) |
| Language | English |
| Author | IMPHOSTIL — https://www.youtube.com/@imphostil |
 
## AI notice
This translation was made with the help of artificial intelligence (AI). Please support the teams and romhackers
who translate games through their own effort, knowledge and dedication, without needing this kind of tool.
 
## This patch is free and always will be
Do not sell this patch or the patched game. Made by fans, for fans.
Only the patch is distributed: you need your own copy of the game.
 
## Which patch to use
| Your file | Patch | Original requirements |
|---|---|---|
| `.bin` + `.cue` (Redump, MODE2/2352) | `Hokuto no Ken English v1.0 (BIN).xdelta` | 617,280,048 bytes · CRC32 `45B5AADA` · MD5 `0fda45d8503a050fbd6254f25487e323` · SHA-1 `76861da7a73dfff54c1d25f52efa75c79d8c458f` |
| `.iso` (2048 bytes per sector, for OPL) | `Hokuto no Ken English v1.0 (ISO).xdelta` | 537,495,552 bytes · CRC32 `00B1BFD4` · MD5 `4193f00fa7c82f7a4c979f3bba7f270a` · SHA-1 `321e0da3268b521628d6796bd4d6fa95a2f151a9` |
 
Check your file at https://www.romhacking.net/hash/ (or with any hash tool) before patching.
 
## How to apply
**Delta Patcher (Windows)**
1. Open Delta Patcher.
2. **Original file**: pick your `.bin` (or `.iso`).
3. **XDelta patch**: pick the matching patch from the table above.
4. Click the gear icon and keep **Backup original file** ticked if you want to keep the original.
5. Click **Apply patch** and wait for the success message.
 
**Rom Patcher JS (browser):** open https://www.marcrobledo.com/RomPatcher.js/, choose the original in **ROM file**,
the patch in **Patch file**, and click **Apply patch**. The browser downloads the new file.
 
**xdelta3 (command line)**
```
xdelta3 -d -s "original.bin" "Hokuto no Ken English v1.0 (BIN).xdelta" "Hokuto no Ken English.bin"
```
 
For the `.bin`, create a `.cue` with the same name as the new `.bin`:
```
FILE "Hokuto no Ken English.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```
 
## Expected result
| File | CRC32 | MD5 | SHA-1 |
|---|---|---|---|
| Patched `.bin` | `D2C360FE` | `de30aa962cb2669607dd595780b9018f` | `09ed54e2816cfa78c314e65ff92dd29a1d79ca14` |
| Patched `.iso` | `7771360B` | `78e091576149fe90d813e815e455e101` | `c07ff74edaa26b2ce41e9649b0f8448e029abac2` |
 
## Where to play
- **PCSX2:** open the `.cue` or the `.iso`. Default settings (hardware renderer).
- **PS2 with OPL:** use the `.iso`. If the background music fails, copy the `.iso` to the device again
  (fragmented files disturb music streaming) or defragment the drive.
 
## What is translated
- AI notice screen at boot.
- Memory card messages and save name ("FIST OF THE NORTH STAR / Play Data").
- Game Select, title screen copyright, attract mode ("Demo Play").
- Options, Load Game, story text, chapter titles.
- Pause menu and move cards, boss speech balloons, special move names, stage clear phrases.
- Battle Mode (commands, characters, stages) and an extra screen in the end credits.
- **The original SEGA MARK III game** included on the disc: its PS2 copyright screen is translated, and the game uses the
  English translation by **phalanX** (hacking), **Hiei-** and **Midna** (translation), v1.0 released 2017-01-04 —
  https://www.romhacking.net/translations/3381/ . All credit for that part goes to them; their patch was applied unchanged.
 
## Not translated / known issues
- Voices remain in Japanese.
- The PCSX2 window title comes from the emulator's database and is not changed by the patch.
- Saves created before patching keep the Japanese save name.
- The Mark III ROM embedded on the disc differs slightly from the known Japanese cartridge dump; the English patch was
  tested in play, but not in every situation.
 
## Credits
| Contributor | Contribution |
|---|---|
| IMPHOSTIL | Translation, hacking, graphics — https://www.youtube.com/@imphostil |
| phalanX | Hacking (SEGA Mark III translation) |
| Hiei- | Translation (SEGA Mark III) |
| Midna | Translation (SEGA Mark III) |
| Claude (Anthropic) | AI assistance |
| Tools | Python, xdelta3, Capstone, Pillow, OpenCV; DejaVu fonts (free license) |
 
Thanks to every group and romhacker who translates without AI.
 
## Legal
Unofficial, non-profit fan project. Hokuto no Ken © Buronson & Tetsuo Hara / Coamix, © Toei Animation; game © SEGA.
Please support official releases.
 
