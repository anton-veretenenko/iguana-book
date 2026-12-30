# Iguana Book — Custom Firmware 1.0.0

**English** · [Русский](README.ru.md)

**A complete, independent firmware replacement for Smartlink SL6801-based
MP3 players — one universal 128×160 image for touch and button-only players.**

**Project goal:** simple, convenient listening to audiobooks distributed as
an archive or a folder of audio files.

> **Not affiliated with Smartlink, Shenzhen Shenju (云P3) or Jointbees.**
> Flashing modifies your player. Back up your flash first and flash only the
> documented firmware range — see [Installation](#installation).

<table>
<tr>
<td align="center"><img src="assets/gifs/book-button-en.gif" alt="Iguana Book demo on the button player" width="256"></td>
<td align="center"><img src="assets/gifs/book-touch-en.gif" alt="Iguana Book demo on the touch player" width="256"></td>
</tr>
<tr>
<td align="center"><sub>Button player</sub></td>
<td align="center"><sub>Touch player</sub></td>
</tr>
</table>

*The same book sequence on the button player (left) and touch player (right).
Russian recordings are in [README.ru.md](README.ru.md) or
[`assets/gifs/`](assets/gifs/).*

**Iguana Book PDF guide:** a 6-page instruction with 12 simple steps and
paired screenshots — [English](assets/docs/iguana-book-guide-en.pdf)
· [Русский](assets/docs/iguana-book-guide-ru.pdf).

## What is this?

The SL6801 is an inexpensive ARM Cortex-M4F audio SoC used in a family of
small MP3 players sold under names such as Jointbees, SMTLINK and YP3.
There is no public datasheet, SDK or register reference.

Iguana Book replaces the stock user interface and media applications with
a new FreeRTOS + LVGL firmware written from scratch. It keeps the stock
bootloader, TONE and PSMP partitions untouched and runs directly from the
firmware partition on three hardware variants:

| Model | Controls | Display / touch |
|---|---|---|
| **T90026** | 4 direction keys (2 KADC + 2 GPIO) + power | GC9106 128×160, no touch |
| **T90158** | 4 direction keys (KADC ladder) + power | GC9106 128×160, no touch |
| **T90009** | Touchscreen + Vol+/Vol− keys + power | ST7735S 128×160, CST816D touch |

**One image works on all three players.** At boot it reads the preserved
PSMP `device_id` model string and selects the panel initialization, touch
probe, key layout, D-pad behaviour, PWM/PA quirks and default colour order
at runtime. No per-model build and no manual panel selection is needed.

![One universal image on all three players](assets/images/three-players-en.png)

## Features

### Audio and playback

- **MP3** (the only audio format supported in 1.0.0): real duration,
  sample-accurate seek and 48 kHz stereo output through the internal codec
  and DMA.
- **Book** and **Music** modes: book mode remembers the listening position,
  shows **Continue** in summaries and resumes with a 10-second rewind mark;
  Music mode starts every track from the beginning.
- Per-folder playback speed from **1.0× to 2.5×** (time-stretch engine;
  optional Sonic backend at build time).
- **last.pos** per folder/file, **last.global** on the main screen, folder
  **Continue** and **Reset pos** actions, background playback across screens.
- Player sheet with Files/Tracks shortcut, contextual Back/Browser/Home,
  speed, sleep timer, info and settings.
- Embedded **ID3 APIC cover art** decoded to 128×128 on the summary screen.
- Wired headphone hot-plug and pause/resume audio verified on T90026,
  T90158 and T90009, including the T90026 shared-PA path.

### Library and UI

- Folder browser with natural sorting (A-Z, Z-A, by size), folders first,
  long-name horizontal drag/auto-scroll and support for folders with well
  over 100 files.
- Summary screen for folders, playlists and audio files: name, cover art,
  recursive size, track count, duration, format, last position, last file,
  mode and full path; Play/Continue and Reset pos.
- **Touch:** tap anywhere on a row to open, hold anywhere on a row to open
  the summary, tap/drag the progress bar to seek, prev/next buttons with
  tap-to-seek and hold-to-switch-track.
- **Buttons:** D-pad focus navigation, long-press summary from any row,
  tap/hold seek and track switching on the player screen, long-press power
  for the player sheet.
- **English and Russian** interface, four colour themes, custom pixel font,
  RGB/BGR panel calibration stored in the device PSMP (moving the SD card
  does not change colours).
- **First-run calibration:** button mapping, Red/Green/Blue colour-order
  stage with Yes/No buttons, and 4-point touch calibration on T90009.

![Button summary with cover: initial focus on the artwork](assets/images/summary-focus-en.png)

### System, storage and connectivity

- **Settings:** volume, brightness, idle low brightness, idle power-off,
  sleep timer, clock, default mode, sort order, language, theme, RGB/BGR,
  scroll speed/delay, player background, Tools, shutdown and version.
- **Tools:** RTOS tasks, memory pools/heaps, touch/button calibration and
  firmware update.
- **Power:** battery gauge and charging indication, short power press
  screen-off/wake, idle dim/off, deep sleep and power-off.
- **Storage:** microSD over SDIO with FatFs (FAT32/exFAT, UTF-8 long names,
  playlists M3U/M3U8); settings mirrored to device NV and `settings.ini`.
- **USB:** MUSB mass-storage card reader with USB connection prompt and
  safe card remount.
- **Bluetooth:** built-in radio with Bluetooth Classic audio (A2DP/SBC) and
  AVRCP playback controls, scan/pair/connect, test tone and persistent
  pairing. CPU1/context 2 runs the Bluetooth stack while UI/audio run on
  CPU0.
- **Emulator-friendly:** the firmware is developed and regression-tested in
  a dedicated QEMU SL6801 machine (`smartlink-sl6801-emulator`) with
  touch/key injection, framebuffer capture, audio capture and a virtual
  Bluetooth headset.

## What was achieved

- Reverse engineered an undocumented dual-core audio SoC: boot chain,
  partitioning and CRCs, display controllers, touch controller, SD/MMC,
  USB, PMU/CPLD, keys, audio codec/DMA, Bluetooth transport and memory map.
- Built a standalone firmware that boots from the stock bootloader and
  preserves the stock TONE and PSMP partitions (device serial, model,
  settings and calibration remain intact).
- Unified three hardware variants into a single runtime-selected image.
- Reached feature parity with a modern portable player: library browsing,
  playlists, covers, book resume, speed control, themes, Russian/English
  UI, Bluetooth audio, card reader, power management and on-device update.
- Verified every major path in the QEMU emulator and on physical T90026,
  T90158 and T90009 players.

## Difficulties and lessons learned

- **No documentation.** Every register had to be discovered from the stock
  firmware using Ghidra and verified by targeted hardware/emulator tests.
- **Tight SRAM and separate memory pools.** The SoC has a small SRAM window
  shared with boot/stock structures. FreeRTOS heap, LVGL pool, audio DMA
  buffers and the CPU1 Bluetooth area are kept in separate, statically
  checked regions; mixing pools caused hard-to-find out-of-memory and
  corruption bugs.
- **Audio hardware quirks.** Clock gates and fractional PLL setup are
  required before codec registers respond; the codec power sequencer,
  shared speaker/headphone PA on T90026 and analog power bits had to match
  the stock sequences exactly to avoid silence, clicks or dead headphones
  after hot-plug/pause.
- **Two display controllers.** GC9106 and ST7735S need completely different
  init/gamma streams and window offsets; merging them left dark, shifted or
  inverted screens. Runtime model detection solved this.
- **Multiple input schemes.** Three key wiring variants, long/short press
  timing, an ADC key ladder, GPIO keys and a capacitive touchscreen with
  calibration all share one navigation model.
- **Memory fragmentation in big folders.** Large folders, cover decoding,
  playlists and Bluetooth audio compete for the same heap; list storage,
  streaming folder statistics and cover buffers were redesigned to fit.
- **Stability under real use.** SD stalls, USB card-reader transitions,
  deferred writes and power-off/deep-sleep sequences were hardened with
  automatic regression tests and one-change-at-a-time hardware tests.

## Tools, repositories and reverse engineering

There is no public datasheet or SDK for the SL6801. The firmware was built
through an AI-assisted reverse-engineering workflow (OpenCode coding agent +
Ghidra over MCP) with human review and hardware verification:

1. **Ghidra 12.2** — disassembly, decompilation, cross-references, function
   and data recovery of the stock firmware.
2. **Model Context Protocol (MCP)** — a Ghidra MCP server (forked
   **OGhidraMCP**) exposed decompile/disassemble, `xrefs_to`/`xrefs_from`,
   function/data creation, labels, comments, variable types, call graph,
   byte search, batch edits, undo/redo and `save_program` as HTTP/MCP tools.
   An AI agent drove Ghidra through MCP: hypothesis → decompile/disassemble
   → inspect stock behaviour in the emulator → reproduce in the port →
   verify in QEMU and on physical players.
3. **QEMU 8.2.2** — a custom `smartlink-sl6801` machine (CPU/SRAM, SPI NOR,
   LCDC, touch, SD, audio codec/DMA, PMU/CPLD, keys, USB, Bluetooth HLE)
   and a Python test harness with framebuffer/audio capture, virtual input
   and a virtual Bluetooth headset.
4. **Hardware verification** — one change at a time flashed to T90026,
   T90158 and T90009 with CRC verification, plus a full flash backup/restore
   workflow.

### Author repositories

| Repository | Role |
|---|---|
| **this repository** | Public firmware 1.0.0 release, documentation, demos and update binary |
| [`anton-veretenenko/smartlink-sl6801-emulator`](https://github.com/anton-veretenenko/smartlink-sl6801-emulator) | QEMU-based SL6801 emulator GUI, test harness and reverse-engineering workbench |
| [`anton-veretenenko/qemu`](https://github.com/anton-veretenenko/qemu) | QEMU fork, branch `sl6801-machine` (based on QEMU 8.2.2): custom SL6801 machine, audio and SD models |
| [`anton-veretenenko/smartlink_flash`](https://github.com/anton-veretenenko/smartlink_flash) | Fork of `ilyakurdyukov/smartlink_flash`: chunked dumper, verified range flasher, retry/reset handling |
| [`anton-veretenenko/OGhidra`](https://github.com/anton-veretenenko/OGhidra) | Fork of `llnl/OGhidra`/OGhidraMCP with extra MCP endpoints (branches `feat/create-function-save-program`, `feat/disasm-data-undo-batch`) |

### Third-party repositories and references

| Project | Used for | License |
|---|---|---|
| [`NationalSecurityAgency/ghidra`](https://github.com/NationalSecurityAgency/ghidra) | Ghidra 12.2 reverse-engineering suite | Apache-2.0 |
| [`llnl/OGhidra`](https://github.com/llnl/OGhidra) | Upstream Ghidra MCP plugin (OGhidraMCP) | BSD-3-Clause (LLNL) |
| [`qemu/qemu`](https://www.qemu.org/) | QEMU 8.2.2 emulation core | GPL-2.0 |
| [`ilyakurdyukov/smartlink_flash`](https://github.com/ilyakurdyukov/smartlink_flash) | Original SL6801 USB bootloader dump/flash tool | see upstream headers |
| [`FreeRTOS/FreeRTOS-Kernel`](https://github.com/FreeRTOS/FreeRTOS-Kernel) | RTOS tasks, queues, timers | MIT |
| [`lvgl/lvgl`](https://github.com/lvgl/lvgl) | LVGL 8.3 UI toolkit | MIT |
| [FatFs](http://elm-chan.org/fsw/ff/00index_e.html) | FAT32/exFAT filesystem | FatFs BSD-style |
| [`mackron/dr_libs`](https://github.com/mackron/dr_libs) | dr_mp3 decoder | public domain / MIT-0 |
| [`waywardgeek/sonic`](https://github.com/waywardgeek/sonic) | Optional pitch-preserving speed backend | Apache-2.0 |
| [Xiph SpeexDSP](https://github.com/xiph/speexdsp) | Resampling | BSD-3-Clause |
| [BlueZ SBC (`libsbc`)](https://git.kernel.org/pub/scm/bluetooth/sbc.git) | Earlier A/B SBC benchmark; **not linked** into the 1.0.0 image (the image calls the stock mask-ROM SBC encoder) | LGPL-2.1 |
| [TJpgDec](http://elm-chan.org/fsw/tjpgd/00index.html) | JPEG cover-art decoder | ChaN free-use license (retain copyright notice) |
| [`take-cheeze/sl6806`](https://github.com/take-cheeze/sl6806) | SL6806 `spark2` RE notes and Bluetooth documentation | reference only |
| [`spacedouut/OpenHuilian`](https://github.com/spacedouut/OpenHuilian) | Unpacked Shenju flasher, `.up`/PSMP format and SL6801 dump references | reference only |
| [`re-3v0lv3d/pemetres`](https://github.com/re-3v0lv3d/pemetres) | YP3/SMTLINK flash/FIRM RE notes | reference only |
| [`dbrant/SL6801_player`](https://github.com/dbrant/SL6801_player), [`zeroproj/OpenPod`](https://github.com/zeroproj/OpenPod) | Community hardware/firmware references consulted during research | reference only |

### Development tools

- **OpenCode** — AI coding-agent harness used to drive Ghidra MCP, edit,
  build and test the firmware in the emulator, and maintain the docs; every
  hardware flash and one-change-at-a-time hardware test was reviewed and run
  by a human.
- **ARM GNU Toolchain 13.3** (`arm-none-eabi-gcc`, `objdump`, `size`), GNU
  Make, Python 3.
- **QEMU 8.2.2** custom machine and Python regression scripts; **Pillow**
  for frame/screenshot/GIF composition; **ffmpeg** for synthetic test audio
  and media checks.
- **Ghidra 12.2 + forked OGhidraMCP over MCP**, plus custom Ghidra scripts
  for batch decompilation/search.
- **smartlink_flash** fork (`dump_chunks.py`, `flash_ranges.py`,
  `verify_flash.py`) for backup, flash and CRC verification.

### Codecs and media components

| Format / function | Component | Notes |
|---|---|---|
| MP3 | **dr_mp3** | Portable single-header decoder, seek via frame index/byte skip; only audio format supported in 1.0.0 |
| Cover art | **TJpgDec** | Baseline JPEG ID3 APIC cover decoded to 128×128 |
| Resampling | **SpeexDSP** | 44.1 → 48 kHz output resampler |
| Playback speed | own stock-style correlator/time-stretch engine (`audio_speed_stock.c`); optional **Sonic** backend | 1.0×–2.5× per folder; default 1.0.0 build uses the stock-style engine |
| Bluetooth audio | stock mask-ROM SBC encoder (`bt_sbc_rom.c`) + own A2DP/AVRCP implementation | SBC frames over A2DP; `libsbc` is not linked in the 1.0.0 image |
| Playlists | own parser | M3U/M3U8 files |

## Installation

### Requirements

- Compatible player: **T90026**, **T90158** or **T90009**.
- USB data cable and a Linux PC with Python 3 and `libusb`.
- The [`smartlink_flash`](https://github.com/anton-veretenenko/smartlink_flash)
  fork, which provides chunked dumping and verified flashing.

### Back up your player first

Put the player into bootloader mode (power off, hold the boot key while
plugging USB; it enumerates as `301a:2800`), then save the full 2 MiB flash
from the `smartlink_flash` directory:

```bash
python3 dump_chunks.py --no-sudo --out stock-backup.bin --start 0 --end 0x200000
```

This backup contains your device's bootloader, TONE, PSMP (serial, model,
calibration) and stock firmware. Keep it safe; it is the rollback image.
If your system does not have the udev rule installed, omit `--no-sudo` and
run the command with `sudo`.

### Flash firmware 1.0.0

Download [`firmware/smartlink-sl6801-1.0.0.bin`](firmware/smartlink-sl6801-1.0.0.bin)
and verify its SHA-256:

```bash
cd firmware
sha256sum -c smartlink-sl6801-1.0.0.bin.sha256
```

The file is **1,708,032 bytes (`0x1A1000`)**. Offsets `0x000000..0x00CFFF`
are zero padding and are **not** written; only the firmware range
`0xD000:0x1A1000` is flashed. The bootloader, TONE (`0x1A1000+`) and PSMP
(`0x1FC000+`) stay on your device untouched.

From the `smartlink_flash` directory (with the player in bootloader mode):

```bash
python3 flash_ranges.py --no-sudo \
    --dump /path/to/smartlink-sl6801-1.0.0.bin \
    --chunk 0x4000 --delay 0.2 --verify \
    0xD000:0x1A1000
```

> **Important:** never flash this update file from address `0x0` and never
> write the whole file; use the range command above. The tool verifies every
> block by CRC (`101/101 OK + VERIFY OK`).

Restore the stock firmware at any time from your own backup:

```bash
python3 flash_ranges.py --no-sudo --dump stock-backup.bin \
    --chunk 0x4000 --delay 0.2 --verify 0xD000:0x1A1000
```

### First start

On first boot after flashing (or on a fresh PSMP), the player asks for:

1. **Button calibration** on button-only players — press the requested keys;
2. **Colour stage** — compare the Red/Green/Blue boxes and choose **Yes/No**
   so the RGB/BGR order matches your panel (stored in PSMP);
3. **Touch calibration** on T90009 — tap the four targets and **Done**.

After that the main screen opens. Calibration can be repeated later from
**Settings → Tools → Buttons mapping / Touchscreen**.

The in-player updater (**Tools → Update firmware**) expects a complete
2 MiB image built from your own stock dump; for this release use the USB
bootloader command above.

## Controls

### Button players (T90026 / T90158)

| Screen | Controls |
|---|---|
| Main | Up/Down move between folder, resume, settings; Power/OK opens |
| Browser | Up/Down select rows; Power opens folder/track; Left goes back; Right opens summary |
| Summary | Focus starts on cover (button mode, no outline); Down to Play/Continue; Up/Down scroll; Power activates; Left goes back |
| Player | Up/Down volume; Left/Right tap seeks −10s/+10s; hold Left/Right switches previous/next track; short Power pauses/resumes; hold Power opens the player sheet |
| Player sheet | Up/Down through Screen off, Files/Tracks, Back/Browser/Home, Speed, Sleep, Info, Settings; Power activates; Speed row accepts Left/Right |

### Touch player (T90009)

- Tap anywhere on a folder row to open it; hold anywhere on a row for its summary.
- Drag vertically to scroll; drag a long name horizontally to read it.
- In the player: drag the progress bar to seek, tap prev/next icons to seek
  ±10 s, hold prev/next to switch tracks, tap the centre icon to pause/resume.
- Top row: Back, Speed, Settings/submenu.

## Firmware file details

| Item | Value |
|---|---|
| File | `firmware/smartlink-sl6801-1.0.0.bin` |
| Size | 1,708,032 bytes (`0x1A1000`, update range `0xD000:0x1A1000`) |
| SHA-256 | `b4ae9b9848908584b8a538d75a478cef1e5e568fbe79a81e836f47b43403e950` |
| Supported models | T90026, T90158, T90009 |
| FIRM CRC16 | `0x5e25` |
| XIP image | 547,080 bytes |
| Build | 1.0.0, universal image |

## Known limitations

- Only T90026, T90158 and T90009 are supported and tested; other SL6801
  variants may need a new key/panel/touch profile.
- Audio format: **MP3** only in 1.0.0.
- Bluetooth audio uses SBC over A2DP and AVRCP controls; codec support and
  behaviour depend on the headset.
- The built-in SD updater needs a full 2 MiB image; this release provides a
  bootloader update image for the `0xD000:0x1A1000` range.
- No vendor mask ROM or full stock flash is included in this repository.

## Credits and legal

- Firmware, documentation and demo GIFs by **Anton Veretenenko** and
  contributors. Code: Apache-2.0 ([`LICENSE`](LICENSE)); docs and GIFs:
  CC BY 4.0 ([`LICENSE-docs`](LICENSE-docs)).
- Built on open-source components: FreeRTOS, LVGL, FatFs, dr_mp3,
  Sonic, SpeexDSP — see [`NOTICE.md`](NOTICE.md).
- Flashing tooling:
  [`smartlink_flash`](https://github.com/anton-veretenenko/smartlink_flash)
  (fork of Ilya Kurdyukov's tool).
- Test harness and emulator:
  [`smartlink-sl6801-emulator`](https://github.com/anton-veretenenko/smartlink-sl6801-emulator).
- Smartlink, Jointbees, YP3 and other marks belong to their respective
  owners. This is an independent community project and is not affiliated
  with or endorsed by the device manufacturer.
- **Flashing is at your own risk.** Always keep a full backup of your own
  device flash. See [`NOTICE.md`](NOTICE.md) for details.

## Changelog

See [`CHANGELOG.md`](CHANGELOG.md). Version **1.0.0** is the first stable
public release, based on the hardware-verified 0.66.39 code line.
