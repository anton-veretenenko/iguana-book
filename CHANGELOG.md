# Changelog

All notable changes to **Iguana Book** (Smartlink SL6801 custom firmware).

## 1.0.0 — 2026-12-30

First stable public release. Built from the hardware-verified 0.66.39 code line;
all functional code is shared with 0.66.39, only the version number was bumped.

### Highlights

- **One universal firmware image** for all three supported players:
  **T90026** (button, GC9106, KADC + GPIO keys), **T90158** (button, GC9106,
  4-key KADC) and **T90009** (touch, ST7735S, CST816D + volume keys).
  Model selection is automatic from the preserved PSMP `device_id` string.
- **Audio:** MP3 playback (the only audio format supported in 1.0.0); real
  duration and seek; 48 kHz stereo output through the internal codec/DMA;
  per-folder speed from 1.0× to 2.5×; Book/Music modes; `last.pos`/`last.global`
  resume; Continue/Reset pos; background playback; ID3 APIC cover art.
- **UI:** 128×160 LVGL interface with English/Russian localization, four
  themes, pixel font, browser with natural sorting and long-name scrolling,
  folder/playlist/file summaries, player screen and player sheet.
- **Input:** button D-pad navigation with runtime board layout selection;
  touch tap/drag/long-press; touch player seek/hold buttons; first-run button
  mapping and touch calibration; first-run RGB/BGR colour stage.
- **System:** NV + SD settings, brightness/volume, idle low brightness and
  idle power-off, sleep timer, battery gauge, clock, deep sleep, shutdown,
  RTOS tasks/memory tools.
- **Storage and USB:** microSD over SDIO with FatFs (FAT32/exFAT, UTF-8 long
  names), M3U/M3U8 playlists, MUSB mass-storage card reader.
- **Bluetooth:** built-in radio with Bluetooth Classic A2DP/SBC audio and
  AVRCP playback controls, scan/pair/connect and persistent pairing.
- **Hardening:** hot-plug/pause-resume headphone audio on all three models,
  T90026 codec analog power sequence matched to stock, huge-folder memory
  fixes, deferred SD writes, deep-sleep and power-off stability.
- **Documentation:** Iguana Book PDF guides (RU/EN): 6 pages with 12 simple
  steps and paired screenshots (`assets/docs/iguana-book-guide-{ru,en}.pdf`).

### Hardware verification

- 0.66.39 universal image flashed with verified CRC to **T90026**, **T90158**
  and **T90009** (`0xD000:0x1A1000`, 101/101 `OK + VERIFY OK`, PSMP unchanged).
- **1.0.0 universal image flashed to T90009, T90158 and T90026** (30.12.2026):
  `0xD000:0x1A1000`, 101/101 `OK + VERIFY OK`, PSMP identical before/after.
- Physical T90026 check: headphone insertion before playback, during playback
  and after pause/resume works as expected.
- Extensive QEMU regression suite passes for all three board profiles:
  universal boot/panel/touch/keys, audio capture, browser/summary/player,
  playlists/large folders, settings/persistence, Bluetooth UI/audio/AVRCP,
  jack routing/hot-plug, player hold/seek, deep sleep and firmware updater.

### Release binary

- File: `firmware/smartlink-sl6801-1.0.0.bin`
- Size: 1,708,032 bytes (`0x1A1000`; update range `0xD000:0x1A1000`)
- SHA-256: `b4ae9b9848908584b8a538d75a478cef1e5e568fbe79a81e836f47b43403e950`
- FIRM CRC16: `0x5e25`, XIP image: 547,080 bytes

## 0.66.39 — 2026-12-30

- **Button summary with cover: initial focus on the cover (invisible), first
  Down reaches Play/Continue** (`src/summary.c`, `src/focus.c`): when a
  summary has cover art the cover is now the first focus stop in button
  mode, drawn without an outline or background highlight (`USER_1` marker
  handled by `focus.c`).  The Play/Continue button sits below the fold
  without stealing the initial focus, so the first Down scrolls it into
  view; previously Down skipped straight to RESET POS and Play required
  Up again.  Coverless summaries keep Play as the first focus stop; touch
  behaviour is unchanged.  `summary_cover_apply()` re-focuses the cover
  when it arrives asynchronously.
- New regression `tools/test_summary_cover_focus.py` (cover focus has no
  visible outline; one Down + Play starts the book, RESET POS is not
  activated); `test_summary_extra` updated for the new focus order.
- **Book-flow interface GIFs recorded** (0.66.39): four 256×376 animated
  GIFs, 12 steps × 2 s = 24 s, localized RU/EN for both input modes:
  `public/assets/gifs/book-button-ru.gif`,
  `book-button-en.gif`, `book-touch-ru.gif`, `book-touch-en.gif`.
  Each frame carries the action caption and pressed-key symbol (button)
  or touch/tap/hold/swipe marker (touch); hold frames animate a 2 s
  progress ring.  Storyboard: browser → `books` → book summary with
  cover → scroll to buttons → Play → player → seek → next track (hold) →
  speed 1.25x → pause → submenu back → Continue → LAST position.
- Tests PASS: `test_summary_cover_focus`, `test_summary_extra`,
  `test_universal`, `test_player_nav`.
- Builds (0.66.39, `make firmwares`): all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  identical: sha256
  `36c67fb085e01355a717c339bc35380a1b695b8278ebaa988e919a7e17f2e538`,
  FIRM crc16 `0x0c22`, XIP 547 080 B, ELF text 984 364 B.
  **Flashed to T90026** in `301a:2800` (30.12.2026): PSMP model `T90026`,
  `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06639-t90026.stdout` / `.log`; PSMP before/after
  identical; device left in bootloader until power-cycle.
  **Flashed to T90158** in `301a:2800` (30.12.2026): PSMP model `T90158`,
  `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06639-t90158.stdout` / `.log`; PSMP before/after
  identical; device left in bootloader until power-cycle.
  **Flashed to T90009 (touch)** in `301a:2800` (30.12.2026): PSMP model
  `T90009`, `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06639-t90009.stdout` / `.log`; PSMP before/after
  identical; device left in bootloader until power-cycle.
- Previews: `assets/previews/stages/summary-cover-focus-06639.png`,
  `assets/previews/stages/book-gifs-06639.png`.

## 0.66.38 — 2026-12-29

- **T90026 codec analog power configuration matched to stock**
  (`src/codec.c`): our port left `C_POWER_RST` at `0x00130500` (bits 8/10
  set, channel power bits 4/5 clear) during playback, while stock T90026
  `FUN_00d798b4` sets bits `0x10`/`0x20` for CH0/CH1, pulses reset bits
  `0`/`1` low, and ends at `0x00130030` (channel clocks get low `0xFFF`
  while the reset pulse is active).  On T90026 the playback path now
  follows that sequence (`board_is_t90026()` guarded; other boards keep
  their existing path), fixing the analog output/power setup that made
  hot-plugging wired headphones during playback or after pause fail while
  pre-play insertion worked.  No jack-detect change: T90026 routes the
  headphone jack in hardware (mechanical switch), so no software OSD/route
  event is expected there.
- Tests PASS on the rebuilt universal image: `test_universal` (all three
  boards), `test_jack_route` (T90026 shared PA), `test_jack_hotplug`
  (T90158/touch pause/hot-plug state machine), `test_bt_ui`.  Emulator
  register check with the audio device attached shows T90026 playback
  `C_POWER_RST = 0x00130030` (was `0x00130500`), matching stock.
- Builds (0.66.38, `make firmwares`): all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  identical: sha256
  `25034abe1e7ef27123eaa24b60c84c6b7a19ba0cd35ee7698660e332c840207e`,
  FIRM crc16 `0x599d`, XIP 547 080 B, ELF text 984 316 B.
  **Flashed to T90026** in `301a:2800` (29.12.2026): PSMP model `T90026`,
  `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06638-t90026.stdout` / `.log`; PSMP before/after
  identical.  Hardware check on the button player (T90026): headphone
  insertion before playback, during playback and after pause/resume now
  behaves as expected.

## 0.66.37 — 2026-12-29

- **Touch browser row: whole row responds to tap and long press**
  (`src/browser.c`): taps and long presses on the name viewport bubble to
  the row callback, but `browser_row_entry()` was called with the original
  event target (the inner viewport) instead of the current target (the
  row), so only the leading icon worked.  Tapping anywhere on a folder row
  now opens the folder, and holding anywhere on the row opens the folder
  summary; the release after a long press is still swallowed by the
  summary screen.  New regression `tools/test_touch_browser_row.py` covers
  tap on row text, far-right tap, long press on row text and summary back.
- **Wired headphone hot-plug / pause-resume audio fixed**
  (`src/codec.c`): `pa_apply()` used to clear the codec `C_PA_POWER`
  channel bits whenever the route was headphones (and on paused jack
  events), then resume with headphones left them cleared, causing silence
  or crackle after hot-plugging while playing or paused.  Like stock
  `FUN_00d7bd40`, `C_PA_POWER` now follows active playback (open/unpause)
  regardless of the jack route; a jack route change only switches the
  external speaker PA pin GPIO1.30 (`0x1F00B` / `0x1F000`).  Redundant
  codec writes are skipped with a cached last value.  Pause still turns
  both off, and resume restores the channel bits with the jack route
  applied to GPIO1.30.  New regression `tools/test_jack_hotplug.py`
  checks hot-plug during playback, jack insert/remove while paused,
  resume on headphones and speaker on T90158 and T90009 touch; T90026
  shared-PA routing remains covered by `test_jack_route.py`.
- Tests PASS: `test_touch_browser_row`, `test_jack_hotplug`,
  `test_jack_route`, `test_universal` (T90026/T90158/T90009),
  `test_touch_player_seek`, `test_browser_scroll`,
  `test_browser_focus_restore`, `test_summary_extra`, `test_player_nav`,
  `test_persistence`, `test_bt_ui` (with `build/dump.bin`).
- Builds (0.66.37, `make firmwares`): all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  identical: sha256
  `dbca67263af9499c9c8afb6f2086154dfc2bd4048e9b1504968acb3d63b41d56`,
  FIRM crc16 `0x45a5`, XIP 546 568 B, ELF text 984 228 B.
  **Flashed to T90026** in `301a:2800` (29.12.2026): `0xD000:0x1A1000`,
  101/101 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06637-t90026.stdout` / `.log`; PSMP model
  `T90026` at `0x1FC044` verified before/after and PSMP unchanged;
  device left in bootloader until power-cycle.
- Preview: `assets/previews/stages/touch-browser-row-06637.png` (touch
  browser row, folder opened by row tap, folder summary by row hold).

## 0.66.36 — 2026-12-29

- **RGB/BGR now stored in device PSMP, not on the SD card:** `keycal`'s
  BCAL record at flash `0x1FF000` (last PSMP sector) stores the colour
  order in flags bit1 (BGR) + bit2 (valid); old records without bit2 keep
  the board default.  `settings_set_bgr()` calls `keycal_bgr_set()` and
  writes PSMP; `settings_global_init()` loads it from PSMP (with a one-time
  migration from the old device-local NV `bgr` key if PSMP has no valid
  flag).  SD `settings.ini` `bgr=`/`rgb_bgr=` lines are ignored on load and
  scrubbed on the next INI rewrite, and new default INIs no longer write
  them, so moving the SD card to another player cannot produce swapped
  colours.  `keycal_init()` now runs before `settings_global_init()` so
  the PSMP BGR is available before `panel_set_bgr()`.
- Tests: new coverage in `test_universal` (PSMP BGR flags per board) and
  `test_persistence` (stale SD `bgr=1` ignored; PSMP RGB kept).  PASS:
  `test_universal`, `test_persistence`, `test_bt_ui`,
  `test_touch_player_seek`.
- Builds (0.66.36, `make firmwares`): all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  identical: sha256
  `66458bf8a43f5909d71068fa10e77b70220b8284ae3dfcde7ae18f1e3fa08549`,
  FIRM crc16 `0x646d`, XIP 546 568 B, ELF text 984 116 B.  Not flashed yet.

## 0.66.35 — 2026-12-29

- **Touch player rewind/next buttons fixed:** the bottom prev/next icons
  on the touch player screen had placeholder callbacks that only logged
  `[PLAYER] prev`/`next`.  They now use the same seek/hold state machine as
  the button-only hardware Left/Right keys:
  - short tap seeks -10 s / +10 s through `player_seek_plan()` (rapid taps
    coalesce/accelerate as on the hardware keys);
  - holding >= 0.8 s switches to the next track on next (and to the
    previous track on prev when within the first 10 s, otherwise rewinds
    to 0:00);
  - the release after a fired hold does not also seek; `PRESS_LOST` cancels;
    touch hit area extended 5 px around the icons.
  Shared `player_seek_hold_action()` keeps hardware key and touch behavior
  identical; button-only layout (icons hidden) is unchanged.
- New regression `tools/test_touch_player_seek.py` (T90009 touch image):
  tap next/prev seek plan+commit, hold next switches to `02 Tone.mp3`,
  hold prev switches back, no errors.  PASS also: `test_seek`,
  `test_track_switch`, `test_player_transitions`, `test_universal`,
  `test_bt_ui`.
- Builds (0.66.35, `make firmwares`): all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  identical: sha256
  `38dff2e21a4bb9c724cf062cc3cf3f629e23efc16cce5330c5c764ad622ab4cc`,
  FIRM crc16 `0xfb37`, XIP 546 568 B, ELF text 984 060 B.  Not flashed yet.
- Preview: `assets/previews/stages/touch-player-seek-06635.png` (touch
  player initial, +10 s tap, hold next -> 02 Tone).

## 0.66.34 — 2026-12-29

- **One universal firmware for all three players (no per-player rebuild):**
  - New `src/board_id.c` / `include/board_id.h` read the preserved stock
    PSMP `device_id` model string at boot (`0x1FC000`, untouched by the
    `0xD000:0x1A1000` flash range): `T90009` = touch player, `T90026` /
    `T90158` = button-only players.  The same image selects at runtime:
    ST7735S vs GC9106 panel init stream/offsets/CPLD 0x90 clock, BGR default,
    touch probe + LVGL indev only on T90009, KADC ladder + GPIO3.12 keys,
    button-vs-touch player layout, T90026 PWM3 constants and T90026 PA
    routing (`CODEC_PA_POWER_ZERO`/shared headphone PA).
  - `Makefile` default/`firmware`/`universal` builds the single universal
    image (`build/dump.bin`); `firmwares` and the legacy `t90026`/`t90158`/
    `touch` targets now produce/copy that same image (identical bytes).
  - New `tools/test_universal.py` boots the same dump with PSMP model
    patched to `T90026`, `T90158`, `T90009` and verifies panel, touch, key
    ladder, PWM/PA, button-vs-touch UI and player controls on all three.
- **Button-only D-pad navigation:** `focus_move_dpad()` keeps Up/Down
  vertical when a vertical neighbour exists and falls back to horizontal
  movement when not (the main screen icon row now moves horizontally with
  Up/Down).  On the player screen Up/Down still adjust volume and
  Left/Right still seek/prev/next.  Touch player is unchanged.
- **RGB/BGR stage in button calibration:** after the four keys the
  calibration screen shows Red / Green / Blue boxes with colour-name labels
  underneath (`Red/Green/Blue`; RU short labels `Крас./Зел./Син.`) and two
  menu-style `Yes` / `No` buttons (`Да` / `Нет`).  Button players move
  focus with Up/Down and activate with Power; touch taps directly.  `Yes`
  keeps the current MADCTL order, `No` flips the BGR bit; the choice is
  stored via `settings_set_bgr()` (`[KEYCAL] color stage` / `colors -> RGB|BGR`
  logs).  Added RU strings for colours/Yes/No.
  - Updated all emulator test scripts' first-run calibration helper to
    confirm the colour stage with Power.
- **Builds (0.66.34, `make firmwares`):** all of `build/dump.bin`,
  `build/t90026/dump.bin`, `build/t90158/dump.bin`, `build/touch/dump.bin`
  are the same universal image: sha256
  `232dc9e2373a640117ce814cbb33923c0dd7cd4fb8e8d2260a3c9dae2793fec7`,
  FIRM crc16 `0x0808`, XIP 546 056 B, ELF text 983 728 B.
  - **Touch player (T90009) flashed** to `301a:2800` (29.12.2026) with the
    universal 0.66.34 image: range `0xD000:0x1A1000`, 101/101 `OK` +
    `VERIFY OK`, 100.0%; logs `logs/flash-06634-touch.stdout` /
    `.log`; device left in bootloader until power-cycle.
  - **T90158 flashed** to `301a:2800` (29.12.2026) with the same universal
    0.66.34 image: range `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`,
    100.0%; logs `logs/flash-06634-t90158.stdout` / `.log`;
    device left in bootloader until power-cycle.
  - **T90026 flashed** to `301a:2800` (29.12.2026) with the same universal
    0.66.34 image: range `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`,
    100.0%; logs `logs/flash-06634-t90026.stdout` / `.log`;
    device left in bootloader until power-cycle.
- PASS on 0.66.34: `test_universal` (T90026 + T90158 + T90009), `test_bt_ui`,
  `test_key_repeat`, `test_persistence`, `test_player_nav`,
  `test_settings_bottom`.  Preview:
  `assets/previews/stages/universal-0.66.34.png` (color stage + T90026/
  T90158 button player + T90009 touch player).

## 0.66.33 — 2026-12-29

- **Battery gauge on touch hardware (00%):** `panel_power_init()` now calls
  the stock boot-stage PMU charger/ADC handshake
  (`board_pmu_charger_sequence()`) after `board_power_prepare_shutdown()`,
  configuring PMU charger registers and setting `PMU[0x47]` bit0 before
  `battery_init()`.  Without it the hardware battery ADC (`PMU[0x2E]`) read
  0 -> 2800 mV -> 00% (the emulator always returns its default `0x55` code).
- Builds (0.66.33, `make firmwares`):
  - T90026: sha256 `d9e67e57a156a79cf43bbcf8d13ae44ade6fbe2e454229b9ae1bf04e7a67f1b7`,
    FIRM crc16 `0x1f5c`, XIP 534 252 B, ELF text 972 036 B.
  - T90158: sha256 `293cb789448eea3c4475574f7fc08f6213ca0d87c95cb4e946331cbf11025d2a`,
    FIRM crc16 `0xeac5`, XIP 534 764 B, ELF text 971 612 B.  **Flashed**
    to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
    + `VERIFY OK`, 100.0%; logs `logs/flash-06633-t90158.stdout`
    / `.log`; device left in bootloader until power-cycle.
  - Touch: sha256 `da95962c98c313e181013935fac6eb718da5a2bb2a32d8344d20cc5b26cb0529`,
    FIRM crc16 `0x3cf7`, XIP 539 916 B, ELF text 977 304 B (not flashed
    yet; touch player was disconnected/replaced by T90158).

## 0.66.32 — 2026-12-29

- **T90158 button-only profile fixed:**
  - `include/player_button.h` enables `PLAYER_HAS_DPAD_VOLUME` and a
    profile-local `KEYCAL_VERSION 3`: first-run calibration now asks
    `Up / Down / Left / Right` (old VOL+/VOL-/UP/DOWN records are ignored),
    the player sheet uses Power to activate the focused row instead of
    toggling pause, and the touchscreen-only top/bottom player buttons are
    hidden like on T90026.
  - All three builds now use the T90026 stock base dump
    (`dumps/no_touchscreen_stock2/flash.bin`), so the preserved stock RAM
    block, vendor tail and data-table relocation match the vendor BT/RF
    addresses compiled into `bt_driver.c`.  The previous T90158-base image
    mixed T90158 early FIRM bytes with T90026 vendor code and locked up
    CPU1 on Bluetooth Turn On (no BT response).
- **Three-firmware build system:** `Makefile` adds `make t90026`,
  `make t90158`, `make touch` and `make firmwares` (all three), writing
  `build/t90026/dump.bin`, `build/t90158/dump.bin` and
  `build/touch/dump.bin`; touch uses ST7735S/CST816D + BT stock layout on
  the same base.  All artifacts are 0.66.32; BT UI/init test passes on
  `build/t90026/dump.bin`, touch/GC9106 profiles boot in the emulator.
- Builds (0.66.32):
  - T90026: sha256 `576ba81da84f75aaa5cfe8bcd441eeefd16a5a320bc3b75e60f3d541bf4b9dad`,
    FIRM crc16 `0x0bb2`, XIP 534 252 B, ELF text 971 852 B.
  - T90158 (button, with BT): sha256
    `8410937091c2b15b375b37b050fd831950483219722c6a9979e95002cc134f81`,
    FIRM crc16 `0x22f2`, XIP 533 740 B, ELF text 971 436 B; not flashed yet.
  - Touch (with BT): sha256
    `ed1b739011ab8caad13fef31197963e9e0e284b3f624cd397e319717290863aa`,
    FIRM crc16 `0xd266`, XIP 539 916 B, ELF text 977 120 B.  **Flashed**
    to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
    + `VERIFY OK`, 100.0%; logs `logs/flash-06632-touch.stdout`
    / `.log`; device left in bootloader until power-cycle.

## 0.66.31 — 2026-12-29

- **Headphone jack on T90026 (shared PA path):** the external PA /
  headphone-jack path uses GPIO1.30 while playback is open.  `codec.c` now
  keeps the PA drive active on the `headphones` route for the T90026 profile
  (`CODEC_PA_SHARED_HEADPHONES` in `include/player_t90026.h`) instead of
  switching GPIO1.30 to Hi-Z, which muted the speaker and left wired
  headphones silent.  Pause/stop still mute the PA.  New
  `tools/test_jack_route.py` verifies the route switch and raw GPIO1.30
  drive registers during playback.
- **Summary screen UI:**
  - Removed the PLAY overlay from the cover (and the old 30x30 flow play
    icon); the cover opens clean at the top of the summary.
  - Added a normal full-width **Play/Continue** button (centred label) above **RESET POS**
    with the player-sheet `LV_SYMBOL_PLAY` icon.  Label is
    `Continue`/`Продолжить` when the folder/playlist has a saved non-zero
    position, otherwise `Play`/`Начать`; playlists resume via
    `player_resume_global()` when continuing.
  - `RESET POS` uses the button text colour (`btn_text`) instead of muted.
  - Added a **Speed** info row above **Size** showing the saved folder
    playback speed (`1.0x`, `1.25x`, `1.5x`, `2.0x`, `2.25x`, `2.5x`;
    default `1.0x`).
  - Added RU translations `Начать` / `Продолжить`.
- Preview: `assets/previews/stages/audio-ui-06631.png` (clean cover,
  Continue + Reset pos + Speed 1.25x, Speed above Size, coverless Play).
- PASS on 0.66.31: `test_summary_extra`, `test_reset_sleep`, `test_info`,
  `test_player_nav`, `test_large_folder`, `test_jack_route`, `test_mp3`,
  `test_memory_ui`, `test_speed_playback --backend stock` (192 MHz and
  96 MHz).
- Build `build-06631-stock/dump.bin` sha256
  `f5ecdf6a69b806e3b433bcba6ad1feb3d101b4c855f8e2f13ce829f5fafd288a`,
  FIRM crc16 `0xb710`, XIP 534 252 B, ELF text 971 852 B.  **Flashed**
  to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06631-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.
- **T90158 button-only variant (with Bluetooth):** the second connected
  no-touch player (side keys, T90158-MP20-V2 stock dump) needs its own build
  profile (`PLAYER=button`, `KEYS=button`, `PANEL=gc9106`,
  `BASE_DUMP=smartlink_flash/dump-no-touchscreen.bin`): the four side keys
  are all on the KADC ladder, whereas the T90026 profile reads two KADC bands
  plus missing GPIO3.12 keys, so startup calibration alone cannot map them.
  `build_dump_bt.py` now accepts the T90158 stock reset BSS end `0x86B670`;
  the Makefile takes `VENDOR_DUMP` (default `BASE_DUMP`) for the vendor data
  table and `build_dump_bt.py --vendor-base` copies the T90026 stock RAM
  block and vendor tail (BT/RF/transport code at fixed T90026 addresses)
  into the T90158-base image, relocating the table references.  The base
  T90158 partition table/TONE/PSMP are kept, and Settings keeps the
  Bluetooth entry (normal BT driver init).
  Build `build-06631-button/dump.bin` sha256
  `3d3c59faf21d667a86eef8a76907058f779833c18528f9c420f4cb741ed17272`,
  FIRM crc16 `0x17f1`, XIP 531 692 B, ELF text 969 288 B.  Booted in the
  emulator through the T90158 profile (calibration prompts VOL+/VOL-/UP/DOWN).
  **Flashed** to `301a:2800` (29.12.2026): range `0xD000:0x1A3000`,
  102/102 `OK` + `VERIFY OK`, 100.0%; logs
  `logs/flash-06631-button-bt.stdout` / `.log`; device left in
  bootloader until power-cycle.

## 0.66.30 — 2026-12-29

- **Opaque player background in the player submenu:** the sheet now uses
  the active player background image (selected `player_apply_bg()`, stored
  in `s_bg_current`) as its own opaque `bg_img` (`LV_OPA_COVER`, not tiled,
  no alpha blending and no live player/cassette behind it).  Choosing the
  plain black background clears the image and keeps the opaque black fill.
  `settings_overlay_apply_theme()` refreshes the image whenever the theme or
  track background changes.
- Preview: `assets/previews/stages/audio-ui-06630.png` (player screen and
  sheet with static background, summary, Tools).
- PASS on 0.66.30: `test_speed_playback --backend stock`,
  `test_info`, `test_player_nav`, `test_summary_extra`.
- Build `build-06630-stock/dump.bin` sha256
  `d7c3e7f2916c26c7f64b0d2e13a3d6ab851ad50a8f44a4b9017b80bb01131020`,
  FIRM crc16 `0xd62a`, XIP 534 252 B, ELF text 971 720 B.  **Flashed**
  to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06630-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.29 — 2026-12-29

- **Large-folder memory fixes (works with Bluetooth off), navigation wrap,
  summary/tools layout and speed UI ordering:**
  - **Root cause of the 175-folder failures:** 0.66.28 kept a full
    `sd_entry_t[175]` browser list (~18 KiB), a second full list for the
    folder-summary stats scan (~18 KiB) and a temporary full list while
    building the folder playlist; with 2.0x SOLA (~22 KiB) + dr_mp3
    (~45 KiB) already allocated, and extra `last.pos` / `settings.ini`
    entries changing the raw count (175 -> 177), a later allocation could
    fail or fragment **even with Bluetooth off** (BT made it much worse).
    - `include/sd_fs.h`, `src/sd_fs.c`: `sd_entry_t` now stores a name
      pointer + size/type; `sd_fs_list_alloc()` packs entries and names in
      one small block (~3.5 KiB for 175 short names); added `sd_scan_t`
      streaming directory iterator (`sd_scan_open/next/close`) used by the
      folder summary stats timer, so totals need no heap array at all.
    - `src/browser.c`: frees the folder list and recycled LVGL row trees
      while the player/summary is up and rebuilds with the saved
      row/window/scroll on return.
    - `src/playlist.c`, `src/player.c`, `include/playlist.h`: folder
      playback is now **stateless** — only folder, total count, current
      index/name/path are kept.  NEXT/PREV select the adjacent audio file
      by scanning the directory in the active sort order (natural/desc/size).
      M3U still uses the compact dynamic table.
    - Fixes: folder summary showing 0 files/0 length after playback,
      "Cannot read folder" on re-entry, missing `folder 1/175` badge and
      no next/prev on single-file start from a 175-file folder.
  - `src/browser.c`: Back-header Up/Down wrap now goes to the absolute
    first/last entry (001/175), not to the edge of the recycled 16-row
    window (016 / 160).
  - `src/summary.c`: RESET POS button moved above SIZE.
  - `src/tools_ui.c`: Tools title width now spans the 102 px zone from the
    back arrow to the right edge, so the text is centered there instead of
    touching the arrow.
  - `src/player.c`, `include/player.h`, `src/app_main.c`: Speed row
    updates/labels/invalidates immediately; `display_flush_cb` calls
    `player_note_frame()` and `player_tick()` applies `audio_set_speed()`
    only after the new speed frame reached the panel.  Removes the redraw
    stall while the decoder mutex was busy.
  - `src/player.c`: player sheet scrollbar disabled (`LV_SCROLLBAR_MODE_OFF`);
    opaque square-corner sheet from 0.66.28 kept.
  - Tests: `tools/test_large_folder.py` now also verifies Back wrap
    001 -> Back -> 175 and 175 -> Back -> 001; `tools/test_reset_sleep.py`
    follows RESET POS's new position.
- PASS on 0.66.29: `test_mp3`,
  `test_speed_playback --backend stock` (192 and 96 MHz), `test_tasks_ui`,
  `test_summary_extra`, `test_reset_sleep`, `test_info`,
  `test_player_nav`, `test_browser_focus_restore`, `test_browser_scroll`,
  `test_browser_title`, `test_large_folder`, `test_track_switch`,
  `test_seek`, `test_file_log`, `test_fast_keys`, `test_key_repeat`,
  `test_screen_sleep --skip-deep`, `test_deep_sleep`, `test_memory_ui`,
  `test_bt_ui`, `test_bt_audio`, `test_bt_avrcp`; plus 175-folder +
  connected BT headset + 2.0x SOLA stress run (streaming, summary 175,
  re-entry, no OOM/route errors).
- Build `build-06629-stock/dump.bin` sha256
  `ff51f9f7eaab7c49577dcf164ef8167bd3683b7825237730b16f442f48dfc7f7`,
  FIRM crc16 `0x2aeb`, XIP 534 248 B, ELF text 971 560 B.  Not flashed
  separately; superseded by 0.66.30 which contains the same changes.

## 0.66.28 — 2026-12-29

- **UI responsiveness, player overlay and large book folders:**
  - `src/audio_out.c`: `AudioDec` now runs below `MainTask` (`+1`) so UI
    redraws are not time-sliced 50/50 against decoding; the DMA fill
    watchdog boosts it to `+3` when the audio queue drops below 1600 frames
    and drops it back at full 2048.  Raising the thresholds from
    `1024/1792` fixed block underruns during long Tasks/menu redraws at
    96 MHz / 2.0x (zero runs back to the baseline 22-sample speed-switch
    gap only).
  - `Makefile`: audio hot paths (`audio_mp3`, `audio_speed_stock`,
    `audio_out`, resampler) compile with `-O3` instead of `-O2`.  On the
    96 MHz / 2.0x emulator profile `AudioDec` drops ~55% -> ~44%, CPU0
    ~69% -> ~57%; `test_mp3`, `test_speed_playback --backend stock` PASS
    at 192 and 96 MHz with no dropout gaps.
  - `src/panel.c`: replaced `vTaskDelay(1)` in the LCDC poll loops (it
    added up to 1 ms to every DCS command/param and each 4 KiB band) with
    `taskYIELD()` every 128 polls.  On hardware this removes the ~20%
    constant `MainTask` load from panel flushes while keeping higher-
    priority audio/key workers preemptible.
  - `src/player.c`: player sheet overlay is now opaque
    (`LV_OPA_COVER`) with square corners (`radius=0`) in both creation
    and `settings_overlay_apply_theme()`.  Fixes bright player background
    leaking through the rounded corner pixels and removes full-screen
    alpha blending during submenu scrolling (the cassette title/reels were
    already paused while the sheet is open).  Preview:
    `assets/previews/stages/audio-ui-06628.png` (175-file browser top and
    scrolled window, folder summary 175 files / totals, opaque sheet).
  - **Large folders (175+ files):**
    - `src/sd_fs.c/.h`: added `sd_fs_foreach()`, `sd_fs_count()`,
      `sd_fs_list_alloc()` and `sd_fs_name_cmp()`, all without an entry
      cap.
    - `src/browser.c/.h`, `src/app_main.c`: browser keeps the full
      filtered folder list in a heap array and recycles a 16-row LVGL
      window as focus moves past the top/bottom; includes compacted
      entries count all 175 files in natural order (003 is no longer lost
      when FAT order differs).  `browser_key_move()` shifts the window on
      Up/Down.
    - `src/summary.c`: folder PLAY scan streams all entries with
      `sd_fs_foreach()` (natural first file, total count, saved-track
      lookup); stats timer uses `sd_fs_list_alloc()` so FILES count, total
      size and total length cover the whole folder (175, not 32).
    - `src/playlist.c/.h`, `src/player.c`, `src/summary.c`: replaced the
      fixed 32-entry playlist table and 4 KiB M3U buffer with a dynamic
      compact string-arena table (offset refs + growable strings); M3U is
      streamed in 256-byte chunks and skips URLs/comments/CRLF/BOM.
      Folder playback keeps all 175 tracks (next/prev past 32 works).
    - New `tools/test_large_folder.py` PASS: 175 MP3s (003 written out of
      FAT order), summary `175 files / 5 712 700 B / 700 s`, browser
      window scroll through 034/035, playlist 175 tracks and
      `next 35/175`; M3U 40-track manual test also PASS.
  - Also stabilized `tools/test_browser_title.py` initial frame wait
    (render before the 200 ms scroll delay).
- PASS on 0.66.28: `test_mp3`,
  `test_speed_playback --backend stock` (192 and 96 MHz), `test_tasks_ui`,
  `test_summary_extra`, `test_info`, `test_player_nav`,
  `test_browser_focus_restore`, `test_browser_scroll`,
  `test_browser_title` (2 runs), `test_large_folder`, `test_track_switch`,
  `test_seek`, `test_file_log`, `test_fast_keys`, `test_key_repeat`,
  `test_screen_sleep --skip-deep`, `test_deep_sleep`, `test_memory_ui`,
  `test_bt_audio`, `test_bt_avrcp`, `test_bt_ui`.
- Build `build-06628-stock/dump.bin` sha256
  `0932e797f4a788353c60373efae5862105d4e5d38aeef1e5643c307ebc7b0ec8`,
  FIRM crc16 `0x7cdd`, XIP 532 712 B, ELF text 970 044 B.  **Flashed**
  to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06628-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.27 — 2026-12-29

- **Busy-wait/busy-poll review fixes:**
  - `src/audio_out.c`: the high-priority DMA fill worker polled
    `vTaskDelay(1)` every millisecond waiting for a freed block.  The DMA2
    completion IRQ now wakes it immediately with
    `vTaskNotifyGiveFromISR()`; the 50 ms loop timeout is only a safety net.
  - `src/pmu.c`: `pmu_wait()` spun unbounded at Keys/MainTask priority for
    each CPLD bridge transaction (Keys ~2% at 2x even after the mutex fix).
    After 1024 poll iterations it now sleeps one tick while the scheduler
    runs (boot / scheduler-suspended paths still spin without timeout,
    preserving the stock no-timeout contract).  Measured Keys load at
    96 MHz dropped 2% -> 0%.
  - `src/sd_card.c`: `sd_delay_ms()` used a 48 000-NOP/ms busy loop for card
    init and the up-to-200-attempt `sd_wait_card_ready()` while holding the
    FatFs mutex.  When the scheduler is running it now uses `vTaskDelay()`
    (bare-metal/updater builds still use the busy loop), freeing CPU during
    SD writes.
- Remaining deliberate/flagged busy-polls documented in the review (not
  changed): SD per-sector `sd_idmac_wait`/`sd_wait_cd`/`sd_cmd` and double
  `sd_ctrl_reset_pulse`; flash NOR erase/program WIP polling with interrupts
  masked (must run from RAM while XIP is unavailable); short bounded polls
  in backlight/codec/rcc; CPU1/updater/USB-MSC transfer loops.
- PASS on 0.66.27: `test_mp3`, `test_speed_playback --backend stock`
  (192 and 96 MHz), `test_tasks_ui`, `test_file_log`, `test_fast_keys`,
  `test_key_repeat`, `test_screen_sleep --skip-deep`, `test_deep_sleep`.
- Build `build-06627-stock/dump.bin` sha256
  `5b8bccf0eb30235faffc0cea2c3e6d67a5fdb6138166874191f7387c87070c2e`,
  FIRM crc16 `0x8b93`, XIP 522 984 B, ELF text 960 420 B.  **Flashed**
  to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06627-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.26 — 2026-12-29

- **Restore UI responsiveness at 2.0x, cut Tasks-screen scheduler stalls,
  and show Loading... while Info opens:**
  - `src/tasks_ui.c`, `third_party/FreeRTOS-Kernel/tasks.c`,
    `third_party/FreeRTOS-Kernel/include/task.h`: the 500 ms Tasks sample
    called `uxTaskGetSystemState()`, which scans every task stack for its
    high-water mark inside `vTaskSuspendAll()`.  With MainTask's 16 KiB
    stack this suspended scheduling for tens of ms every sample — it both
    inflated MainTask to 15-20% and delayed the audio fill/decode workers.
    Added `uxTaskGetSystemStateNoStack()` (no stack scan) and cache the
    stack high-water marks in `tasks_ui.c`, refreshing one task per sample
    via the preemptible `uxTaskGetStackHighWaterMark()`.
  - `src/panel.c`: LCDC wait loops now sleep one tick after a short poll
    burst instead of spinning at MainTask priority, removing the constant
    MainTask CPU load during panel transfers.
  - `src/audio_out.c`, `include/audio_out.h`, `src/audio.c`:
    - DMA fill worker raised to +4 (still tiny); AudioDec normally runs at
      +2 equal to MainTask so UI gets 1 ms time slices instead of long
      high-priority decode bursts.  A watchdog in the fill worker boosts
      AudioDec to +3 only when the audio queue drops below 1024 frames and
      lets it drop back once refilled above 1792 frames.
    - Prefetch chunk is back to up to 1024 frames (fewer partial SOLA
      calls at 2.25x/2.5x); speed/seek call `audio_out_boost_decode()`.
    - `audio_out_drained()`/`audio_at_end()` delay track advance until the
      queued audio and DMA blocks have played out (no truncated tail).
  - `src/summary.c`, `include/summary.h`, `src/app_main.c`, `src/cover.c`:
    - Audio-file Info shows the existing `Loading...` overlay while the
      cover is pending; decoding waits until the overlay frame has really
      been flushed (`summary_note_frame()` from both display flush
      callbacks) so the loading screen is visible instead of freezing the
      player sheet.  Cover deadline capped at 1.5 s.
- Verification at 96 MHz emulator (2.0x load profile): audio has no
  dropouts on Tasks / menus / pause-resume / file logging, `test_speed_playback`
  passes at 96 MHz and 192 MHz, UI key latency remains ~21 ms at 96 MHz.
  Preview: `assets/previews/stages/audio-ui-06626.png` (player sheet Info
  focused, Loading overlay, decoded cover).
- PASS on 0.66.26: `test_mp3`,
  `test_speed_playback --backend stock` (192 and 96 MHz), `test_tasks_ui`,
  `test_summary_extra`, `test_info`, `test_file_log`, `test_fast_keys`,
  `test_key_repeat`, `test_scroll_speed`, `test_memory_ui`,
  `test_bt_audio`, `test_bt_avrcp`, `test_screen_sleep --skip-deep`,
  `test_deep_sleep`, `test_seek`.
- Build `build-06626-stock/dump.bin` sha256
  `8a05b6013b14eea1fe36d7938749e0b99a34fb6adcd5f653a9aa5a2195ec7d9b`,
  FIRM crc16 `0x9667`, XIP 522 472 B, ELF text 960 004 B.  **Flashed**
  to `301a:2800` (29.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06626-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.25 — 2026-12-28

- **Separate audio decode/prefetch from the DMA real-time path (crackles
  while navigating menus / on Tasks at 2.0x, and clean-then-crackle after
  pause/resume):**
  - `src/audio_out.c`: split the single AudioOut task into an "AudioOut"
    DMA fill worker (+3, only resamples queued audio into the 21 ms block)
    and an "AudioDec" decoder/speed-prefetch worker (+3, decodes at most
    512 frames per slice and calls `vTaskDelay(1)` between slices so UI
    still renders).  The audio queue is now lock-free SPSC with top-up by
    available space instead of the old 1024-frame sawtooth that fell to
    ~3 ms; `audio_out_reset_queue()` drops stale queued audio on seek.
  - `src/audio_out.c`: fixed pause/resume double-start: the paused branch
    no longer fills/kicks block 0 and then falls into a second prefill
    that overwrote the block mid-DMA and restarted it.
  - `src/panel.c`: LCDC busy-wait loops yield every 128 polls
    (`taskYIELD`) instead of spinning at MainTask priority; panel DMA
    transfers no longer starve the audio workers during menu redraws.
  - `src/player.c`, `include/player.h`, `src/power.c`: position/folder
    speed saves (`last.pos`/`last.global`/settings.ini) are deferred while
    audio is actively playing and flushed on pause/stop/track switch,
    before resume while paused, and on power-off.  SD writes take tens to
    hundreds of ms and hold the FatFs mutex; they were the remaining
    ~10 ms gaps per block when leaving the player or during Tasks.
  - `src/file_log.c`: log writes go out in 512-byte pieces with a yield
    between them (each FatFs call releases the card mutex), and periodic
    `f_sync()` is deferred while playback is active; explicit flushes
    still sync.  This removes the ~2 s metadata-sync dropouts when file
    logging is enabled on the Tasks screen.
- Verification at 96 MHz emulator (matches the 2.0x hardware load profile,
  AudioDec ~59%, MainTask ~9%, IDLE ~32%):
  - before: underruns/starvation and zero gaps on Tasks/menu navigation;
  - after: `und=0`, `starv=0`, no zero runs >=16 over 10 s on Tasks, with
    local audio, pause/resume cycles, and with file logging enabled; UI
    key-to-focus latency median ~23 ms.
- PASS on 0.66.25: `test_mp3`, `test_speed_playback --backend stock`
  (192 MHz and 96 MHz), `test_seek`, `test_resume_pos`,
  `test_track_switch`, `test_player_transitions`, `test_tasks_ui`,
  `test_fast_keys`, `test_key_repeat`, `test_screen_sleep --skip-deep`,
  `test_deep_sleep`, `test_main_first_frame`, `test_scroll_speed`,
  `test_memory_ui`, `test_summary_extra`, `test_cassette_anim`,
  `test_file_log`, `test_bt_audio`, `test_bt_avrcp`, `test_bt_ui`,
  `test_bt_persist`.
- Build `build-06625-stock/dump.bin` sha256
  `7409bebf7eaaf68a8779eed826bed3828d0a17fe5ecdeaecf8fc47c9940da24a`,
  FIRM crc16 `0xbd63`, XIP 521 448 B, ELF text 959 044 B.  **Flashed**
  to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06625-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.24 — 2026-12-28

- **Stop masking interrupts during PMU bridge transactions (audio
  crackles/dropouts while navigating menus / on the Tasks screen):**
  - `src/pmu.c`: `pmu_read()`/`pmu_write()` used `cpsid i` for the whole
    CPLD busy-wait.  The Keys task polls `PMU[0x31]` every 50 ms and
    `battery_tick()` polls `PMU[0x30]` every 200 ms; each slow PMU
    transaction delayed the audio DMA completion IRQ (NVIC 62) and SysTick
    by ~1 ms, creating periodic audio gaps/crackles even though CPU load
    showed idle headroom (AudioOut 55%, Keys 2%, MainTask 20%, IDLE 20% at
    2.0x).  Runtime PMU accesses now serialise with a FreeRTOS mutex while
    interrupts stay enabled; boot / scheduler-suspended Deep-sleep polling
    keeps the IRQ-mask path.
  - PASS on 0.66.24: `test_fast_keys`, `test_key_repeat`, `test_seek`,
    `test_deep_sleep`, `test_screen_sleep --skip-deep`,
    `test_main_first_frame`, `test_tasks_ui`, `test_mp3`,
    `test_speed_playback --backend stock`, `test_bt_audio`.
- Build `build-06624-stock/dump.bin` sha256
  `4da0c59005b8fa9a5c54313dd0ccf33b2651dda1f8859a3eb1a7d6b435531470`,
  FIRM crc16 `0x9352`, XIP 520 932 B, ELF text 958 356 B.  **Flashed**
  to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06624-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.23 — 2026-12-28

- **Fix cover loading when the RTOS heap is tight (BT audio + SOLA):**
  - With BT audio active, the 16 KiB CPU1 stack, the 22.8 KiB BT context,
    dr_mp3 (~45 KiB) and SOLA (~23 KiB) leave only ~6 KiB of RTOS heap; the
    128×128 cover buffer (32 KiB) then failed `pvPortMalloc` (`[COVER] out of
    heap`), so summaries showed no cover for several versions in that use.
  - `summary.c`: cover buffer allocation is now adaptive across pools: try
    the RTOS heap for 128×128 (with room for TJpgDec's 3.5 KiB workspace),
    then LVGL's own pool for this LVGL image buffer (leaving 4 KiB headroom),
    then smaller heap sizes.  Buffer ownership is tracked so it is freed with
    the matching allocator.  The image descriptor/box/PLAY alignment are
    resized to the actually allocated size; `summary_release` still frees it
    while leaving the summary.
  - `cover.c`: if a source image is smaller than the requested thumbnail and
    the upscale temp buffer cannot be allocated, emit the native square crop
    instead of failing (the reported size is updated and the summary uses it).
  - Verified with BT headset + 2.5x SOLA active and an 80×60 APIC cover:
    heap free 6 080 B, cover allocated from LVGL pool at 64×64, decoded
    `80x60 jpeg -> 60x60` successfully; normal summary still allocates
    128×128 from heap and `test_summary_extra` PASS.  `test_memory_ui` PASS.
- Build `build-06623-stock/dump.bin` sha256
  `31603442475077bae551b5a5696dacb063a1280a489b78d63b1003067687b586`,
  FIRM crc16 `0x4215`, XIP 520 932 B, ELF text 958 152 B.  **Flashed**
  to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06623-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.22 — 2026-12-28

- **Revert PMU IRQ3 to polling (fix dead power/play key, screen-off and USB
  cable detection on hardware):**
  - Hardware feedback on 0.66.21: the Play/Power button stopped working for
    UI selection/actions, screen-off did nothing and inserted USB cables
    were not detected.  PMU IRQ3 does not deliver events on this hardware
    even with the stock masks (the same reason Deep sleep already used
    polling).  Reverted `pmu.c`/`pmu.h`, `keys.c`, `battery.c`/`battery.h`
    and `ram_startup.c` to the proven polling path.
  - Keep Keys polling cheaper: `keys.c` reads `PMU[0x31]` every 50 ms
    instead of 10 ms (event bits are latched until W1C, so short taps and
    releases are still caught); timed LONG/HOLD stages still run on every
    10 ms scan.  `battery_tick()` restores the 200 ms poll of `PMU[0x30]`
    so VBUS/charger events are detected again.
  - Retained from 0.66.20/0.66.21: `q_prefetch` audio decode-ahead, BT audio
    ring 32 slots, 500 ms A2DP Suspend grace on track/chapter changes, and
    the full-length cassette folder title.
- PASS on 0.66.22: `test_fast_keys`, `test_key_repeat`, `test_seek`,
  `test_screen_sleep --skip-deep`, `test_deep_sleep`,
  `test_main_first_frame`, `test_tasks_ui`, `test_bt_audio`,
  `test_bt_avrcp`, `test_speed_playback --backend stock` (192/24 MHz),
  `test_mp3`, `test_track_switch`, `test_resume_pos`, `test_memory_ui`,
  `test_scroll_speed`.
- Build `build-06622-stock/dump.bin` sha256
  `100d9afa3c3595e2b1afe8ddbc2238ddf30b6c9a611b80c39ae988e7030da930`,
  FIRM crc16 `0x5953`, XIP 520 416 B, ELF text 957 844 B.  **Flashed**
  to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06622-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.21 — 2026-12-28

- **PMU IRQ3 event-driven keys/battery (Keys 10% -> 0%, no PMU bridge
  polling during audio):**
  - `src/pmu.c`/`include/pmu.h`: install the CPLD PMU interrupt on NVIC
    IRQ3; the ISR only masks IRQ3, clears its pending bit and sets a flag.
    The Keys task reads/clears PMU event latches (0x31 power key, 0x30
    vbus/battery, 0x4A other) in task context and re-arms IRQ3.  The
    10 ms `PMU[0x31]` poll is gone; `battery_tick()` no longer polls 0x30
    every 200 ms, it returns the charger-change flag set by the IRQ path
    (`battery_pmu_event()`).
  - Each CPLD/PMU bridge transaction masks interrupts for its duration;
    removing the 100 Hz + 5 Hz polls eliminates the periodic ~1 ms CPU0
    stall that could delay the audio DMA IRQ and CPU1 tick timing (audible
    gaps/clicks and jitter, especially in quiet passages).
  - `src/ram_startup.c`: `PMU_IRQHandler` vector (IRQ3) with weak fallback.
- **BT audio stutter/gap hardening:**
  - `include/bt_audio.h`: audio ring doubled 16 -> 32 slots (~93 ms, +8 KiB
    heap; the BT+SOLA+dr_mp3 heap still fits).  Startup prefill no longer
    drops a block (`[BTA] audio ring full` drops=0 in the 2.5x diagnostic)
    and producer/consumer bursts have 2x more slack.
  - `src/bt_driver.c`: A2DP Suspend is deferred 500 ms after `media_want`
    drops, so a track/chapter transition (brief close/open) keeps the
    stream active instead of doing Suspend -> Start (headset amp pop/click,
    ~1 s gap).  Real pauses still send Suspend after the grace period.
  - Includes the 0.66.20 `audio_out.c` `q_prefetch` decode-ahead change.
- **Cassette title shows the full folder name:**
  - `src/player.c`: `folder_display_name` base buffer 64 -> 192 and the
    title buffer 160 -> 320, so long folder names are no longer truncated
    in the scrolling cassette line (verified with an 80-char folder name
    and generic `01.mp3`: scroll max 508 px reaches the full title).
- PASS on 0.66.21: `test_fast_keys`, `test_key_repeat`, `test_seek`,
  `test_tasks_ui`, `test_deep_sleep`, `test_screen_sleep --skip-deep`,
  `test_main_first_frame`, `test_mp3`, `test_bt_audio`, `test_bt_avrcp`,
  `test_bt_tone_gate`, `test_speed_playback --backend stock` (192 and
  24 MHz), `test_track_switch`, `test_resume_pos`, `test_memory_ui`,
  `test_scroll_speed`; BT 2.5x diagnostic through the virtual headset has
  no `audio ring full` drops.
- Build `build-06621-stock/dump.bin` sha256
  `913e5fe9f32389becfd0ceb85973ae79311d89a4943bdc2d862326be64ee2286`,
  FIRM crc16 `0x5a3a`, XIP 520 416 B, ELF text 957 964 B.  **Flashed**
  to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
  + `VERIFY OK`, 100.0%; logs `logs/flash-06621-stock.stdout`
  / `.log`; device left in bootloader until power-cycle.

## 0.66.20 — 2026-12-28

- **Decouple the MP3+SOLA decode burst from the 21 ms DMA refill deadline
  (BT accelerated stutter mitigation):**
  - `src/audio_out.c`: after publishing a DMA buffer READY/ACTIVE, the
    AudioOut worker now prefetches one decode chunk into its stereo queue
    (`q_prefetch`, when the queue has room for `IN_FRAMES`).  Previously the
    queue was only refilled when it was nearly empty inside `fill_block()`,
    so every block started with ~2 ms of queued audio and a 6-10 ms
    MP3+SOLA decode burst had to complete inside the 21 ms DMA deadline;
    with equal-priority time slicing and BT feed bursts this could miss the
    deadline and stutter.  The queue now stays one chunk (~23 ms) ahead:
    `fill_block()` normally only resamples and returns quickly, while the
    long decode burst runs after both DMA buffers are ready, with the full
    21 ms window and UI/BT bursts isolated from the hand-off.
  - Prefetch is gated off while paused/EOF and before the first DMA block
    (`s_blocks > 0`) to avoid extra startup audio ring drops.
  - Emulator PASS on 0.66.20: `test_speed_playback --backend stock` (192 and
    24 MHz), `test_mp3`, `test_bt_audio` (BT route, pause/resume, speed),
    `test_seek`, `test_resume_pos`, `test_track_switch`, `test_deep_sleep`,
    `test_memory_ui`; BT 2.5x diagnostic through the virtual headset has no
    `audio ring full` drops during playback (only the two existing startup
    drops).  Hardware verification pending.
  - Build `build-06620-stock/dump.bin` sha256
    `2490272de409682d04f3d15d4ed46ee0fe9f74d6096ae47d94f09ac040473bee`,
    FIRM crc16 `0x2d03`, XIP 520 340 B, ELF text 957 760 B.  Not flashed;
    device has 0.66.19 flashed (Keys fix) and is in bootloader `301a:2800`.

## 0.66.19 — 2026-12-28

- **Fix the Keys task CPU load (20% at the 24 MHz emulator clock):**
  - `src/keys.c`: the shared GPIO3.12 Left/Right settle was a 2000-iteration
    `volatile` nop loop (~14k XIP instructions) executed twice per 10 ms
    scan.  At 24 MHz virtual time that took ~1.75 ms per scan and appeared
    as a 20% `Keys` row in the Tasks viewer.  Replaced with a tight
    two-instruction countdown (`GPIO_SETTLE_LOOPS 800`, ~17 us at 192 MHz)
    that still gives the pin pull time to settle.
  - Verified at `SL6801_CPU_FREQ_HZ=24000000` with the Tasks screen open
    during playback: `Keys` load is 0% (was 20%).
  - PASS on 0.66.19: `test_fast_keys`, `test_key_repeat`, `test_seek`,
    `test_tasks_ui`, `test_speed_playback --backend stock` (default and
    24 MHz), `test_bt_audio`, `test_mp3`.  `test_player_hold` has an
    unrelated pre-existing failure (same on 0.66.17/0.66.18: reopened
    player sheet focus check).
  - Build `build-06619-stock/dump.bin` sha256
    `dc1fa5d93489f04b4790ade09e1f8b997ec63c6c39b175ec58d1a6158b2d5731`,
    FIRM crc16 `0xfe8c`, XIP 520 340 B, ELF text 957 708 B.  **Flashed**
    to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
    + `VERIFY OK`, 100.0%; logs `logs/flash-06619-stock.stdout`
    / `.log`; device left in bootloader until power-cycle.
  - Hardware feedback on 0.66.18: accelerated playback over Bluetooth was
    still stuttering; CPU0 was near 95% in Tasks with the 20% Keys load
    (fixed here) plus the decode burst.  Follow-up 0.66.20 moves the
    MP3+SOLA decode chunk ahead of the DMA refill deadline (see 0.66.20).

## 0.66.18 — 2026-12-28

- **Optimise the stock SOLA speed stage (CPU/memory path):**
  - `src/audio_speed_stock.c`:
    - Stereo correlation pre-decimates the sparse stride-4 reference and
      candidate samples into two contiguous sequences and runs packed
      `smlald` dot products with two independent accumulators.  The search
      is hierarchical: 60 coarse lags (stride L) + step-2 within +/-L +
      step-1 around the winner (79 candidates instead of the stock 120);
      the 440 Hz test tone and speed ratios are unchanged.
    - Crossfade uses packed 32-bit stereo loads/stores, a Q15 incremental
      ramp (no per-frame division) and `ssat` saturation.
    - With pitch fixed at 1.0 and resampler step 1024/phase 0, the Q10
      resampler is a frame copy: 48-frame chunks are returned directly from
      the int16 B buffer, removing the Q16.16 C buffer and packing pass.
      B is int16 now; a stereo decimation scratch (3 360 B) is added, net
      heap for the active stage grows by ~1 KiB (mono does not allocate
      the scratch).
  - `AUDIO_BENCH` measurements (DWT cycles per 1024-frame block,
    192 MHz model; 1x baseline 20 787): 1.25x 111 814 -> 51 395 cycles
    (-54%, stage-only 91 027 -> 30 608, -66%); 2.50x 120 028 -> 59 602
    (-50%, stage-only 99 241 -> 38 815, -61%); fill burst 0.58 -> 0.27 ms
    and 0.63 -> 0.31 ms.
  - `tools/test_speed_playback.py` now waits for boot readiness/calibration
    completion and polls the 2.5x focus check for up to 2 s, so the test is
    usable at lowered emulator CPU rates.  PASS at 192 MHz (max zero run 30),
    96 MHz (24), 48 MHz (22) and 24 MHz (27), pitch 440 Hz.
  - Regression PASS on 0.66.18: `test_mp3` (also `--bt-on`), `test_bt_audio`,
    `test_bt_avrcp`, `test_bt_tone_gate`, `test_bt_ui`, `test_bt_persist`,
    `test_track_switch`, `test_seek`, `test_resume_pos`, `test_deep_sleep`,
    `test_tools_cpu_sleep`, `test_memory_ui`, `test_file_log`.
  - Build `build-06618-stock/dump.bin` sha256
    `4ecffb0128c48c537bfb55f9b6b49e361b1ab9c2d9db70e259e21a94225be5a8`,
    FIRM crc16 `0xc58f`, XIP 520 340 B, ELF text 957 728 B.  **Flashed**
    to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
    + `VERIFY OK`, 100.0%; logs `logs/flash-06618-stock.stdout`
    / `.log`; device left in bootloader until power-cycle.
  - Hardware feedback on 0.66.17: screen-off headset AVRCP pause and
    resume both work (the 0.66.16 screen-off no-sound/AVRCP issue did not
    reproduce with dr_mp3).

## 0.66.17 — 2026-12-28

- **Return the default MP3 decoder to dr_mp3:**
  - `Makefile`: `MP3_CODEC ?= drmp3` again (`src/audio_mp3.c`); the stock
    mask-ROM decoder stays available as opt-in `MP3_CODEC=stock` with the
    Xing/LAME gapless-start fix from 0.66.16.
  - Reason: hardware feedback on 0.66.16 (stock MP3 + AudioOut priority
    fix): one hang at playback start with Bluetooth (played after reset),
    then screen-off on the player + AVRCP pause worked but resume appeared
    unresponsive; after waking the screen playback had resumed with progress
    ticking but no sound, Test Tone stayed silent, and Disconnect hung the
    UI.  The stock mask-ROM decoder had a prior hardware 0:00 stall history.
  - Emulator PASS on 0.66.17: `test_mp3` (dr_mp3), `test_speed_playback
    --backend stock` (max zero run 14), `test_bt_audio`, `test_bt_avrcp`
    (including screen-off AVRCP pause/play).  The screen-off/no-sound/
    disconnect hang did not reproduce in the emulator and needs hardware
    retest on 0.66.17; if it persists, inspect the BT/AVDTP state and
    CPU1 recovery path.
  - Build `build-06617-stock/dump.bin` sha256
    `278173fa361bb75348f3e32beea30901c97144ae1e186b4f0d575c8996264cb7`,
    FIRM crc16 `0xe2b9`, XIP 519 828 B, ELF text 957 460 B.  **Flashed**
    to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK`
    + `VERIFY OK`, 100.0%; logs `logs/flash-06617-stock.stdout`
    / `.log`; device left in bootloader until power-cycle.

## 0.66.16 — 2026-12-28

- **Enable the stock mask-ROM MP3 decoder by default:**
  - `Makefile`: `MP3_CODEC ?= stock` now selects `src/audio_mp3_stock.c`
    (mask-ROM Layer I/II/III decoder + parser glue); `MP3_CODEC=drmp3`
    remains as the portable fallback.
  - `audio_mp3_stock.c`: match dr_mp3's Xing/Info and LAME gapless handling —
    skip the metadata frame (advance `audio_start` past it), parse the LAME
    header delay/padding after all Xing fields including SCALE, and drop
    `delay_frames` initial decoded frames in the audio callback.  Without this
    the stock path emitted ~1499 leading zero samples plus a low-level ramp
    (~50 ms), so `test_speed_playback.py` failed with max zero run 1499;
    after the fix max zero run is 26 at 192 MHz (29 at 96 MHz).
  - Emulator PASS: `test_mp3` (stock decoder Layer III Xing/Info + TOC),
    `test_speed_playback --backend stock` (192 MHz and 96 MHz),
    `test_bt_audio` (BT + SOLA 1.25x), `test_seek`, `test_track_switch`,
    `test_resume_pos`, `test_bt_ui`, `test_bt_persist`, `test_deep_sleep`,
    `test_tools_cpu_sleep`, `test_memory_ui`, `test_file_log`.
  - Build `build-06616-stock/dump.bin` sha256
    `963f3ced4eb38134745ad63b730893fc4ac5011e42b5989774f8a1a704d155ea`,
    FIRM crc16 `0x38fd`, XIP 500 372 B, ELF text 937 932 B (XIP -19 456 B
    vs dr_mp3).  **Flashed** to `301a:2800` (28.12.2026): range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-06616-stock.stdout` / `.log`; device stays in
    bootloader until reset.  Hardware note: the earlier stock decoder
    experiment (0.66.2/0.66.3) was never flashed because it had stalled at
    0:00 on hardware; this image also carries the 0.66.15 AudioOut priority
    fix, so verify playback and UI responsiveness on hardware.

## 0.66.15 — 2026-12-28

- **Fix UI lag growing with playback speed (AudioOut priority +3 -> +2):**
  - Root cause: the earlier CPU check measured only the stock SOLA stage
    (flat ~17-23% CPU0 on a test tone).  In the full MP3 path the decoder must
    decode `speed_factor` times more source frames per output second:
    `AUDIO_BENCH` on 0.66.14 (192 MHz model) shows test-tone speed stage flat
    (21.8% CPU0 at 1.25x -> 23.4% at 2.5x), while total MP3 fill rises
    33.7% -> 47.7% (`dr_mp3` delta 11.9% -> 24.3%, ~linear with speed).
    One 1024-frame fill burst grows 7.2 ms -> 10.2 ms every 21.3 ms block.
  - AudioOut ran at `tskIDLE_PRIORITY + 3` above MainTask (`+2`), so at
    high speed that 7-10 ms decode+SOLA burst preempted the UI completely
    in every 21 ms block; UI lag increased with speed even though the
    SOLA alone was constant.  At 48 MHz stress emulation, 2.5x key-to-UI
    latency was median 767 ms (prio +3); after lowering to +2 it is 58 ms
    (1x: 79 -> 43 ms).  At normal 192 MHz emulation both were ~42 ms.
  - AudioOut now uses `tskIDLE_PRIORITY + 2` (same as MainTask): 1 ms
    time-slicing lets MainTask render in small slices during decode, while
    MainTask's 10 ms loop sleep still gives AudioOut long contiguous DMA
    refill windows.  Keys scan stays at +3.
  - Emulator PASS: `test_mp3`, `test_speed_playback --backend stock` (max
    zero run 19; also PASS with `SL6801_CPU_FREQ_HZ=96000000`, max zero
    run 30), `test_bt_audio` (1.25x over BT), `test_bt_ui`, `test_bt_persist`,
    `test_deep_sleep`, `test_tools_cpu_sleep`, `test_memory_ui`,
    `test_file_log`.
  - Build `build-06615-stock/dump.bin` sha256
    `4f9ce44c2d32d0a5b7a80cf74bcc86ac6b6766c317e2b0ec633551198eae7d4d`,
    FIRM crc16 `0x72cc`, XIP 519 828 B, ELF text 957 464 B.  Not flashed
    yet (device currently has 0.66.14 in bootloader `301a:2800`).

## 0.66.14 — 2026-12-28

- **Reclaim the former reserved stock newlib heap for the FreeRTOS heap:**
  - Verified in the emulator: 0.66.13 with an SRAM guard on
    `0x0086AAA0..0x0086DFFF` during `test_bt_audio` (active BT route +
    stock SOLA 1.25x) shows `writes=0`, `conflicts=0` — stock/vendor code
    never touches this window.
  - `configTOTAL_HEAP_SIZE` 0x23AA0 -> 0x27000 (146 080 -> 159 744 B,
    +13 664 B); the port heap now spans `0x847000..0x86DFFF` up to the
    8 KiB MSP stack base `0x86E000`.
  - Linker drops `STOCK_NEWLIB_HEAP` and extends `SRAM_HEAP`; static
    asserts and `memory_ui` fixed-SRAM accounting updated (512 KiB total
    unchanged: fixed SRAM -13 664 B, heap total +13 664 B).
  - Emulator PASS: `test_mp3`, `test_speed_playback --backend stock`
    (max zero run 23), `test_bt_ui`, `test_bt_audio` (incl. Speed 1.25x),
    `test_bt_persist`, `test_bt_scan`, `test_bt_pair`,
    `test_bt_reconnect`, `test_bt_tone_gate`, `test_deep_sleep`,
    `test_tools_cpu_sleep`, `test_memory_ui` (heap 22528/159744),
    `test_file_log`.  A temporary 8 KiB heap hold also confirmed BT+SOLA
    reaches the reclaimed window at `0x86AAA0`.
  - Build `build-06614-stock/dump.bin` sha256
    `7970457975d966da569d3d014cc4ba9348cd709233cfb5354b7963e680cef4cd`,
    FIRM crc16 `0x5f5d`, XIP 519 828 B, ELF text 957 464 B.  **Flashed**
    to `301a:2800` (28.12.2026): range `0xD000:0x1A1000`, 101/101 `OK` +
    `VERIFY OK`, 100.0%; logs `logs/flash-06614-stock.stdout` /
    `.log`; device stays in bootloader until reset.
  - Preview: `assets/previews/stages/memory-heap-reclaim-06614.png`.

## 0.66.13 — 2026-12-27

- **Fix speed-playback stutter (BT and speaker), especially with cassette
  text scroll:**
  - Root cause of the repeated audio dropouts: 0.66.12 reduced the stock
    SOLA input buffer `ST_IN_FRAMES` 1024 -> 256 to save heap; the stock
    state machine then periodically produced zero-filled output chunks
    (audible gaps in both BT and local speaker at speed >1x).  Restored
    `ST_IN_FRAMES=1024`.
  - Restored BT audio frame ring 64 slots / target 32 frames (the 0.66.12
    64 -> 32 reduction removed the slack needed for UI stalls).
  - To fit SOLA + full BT audio in the FreeRTOS heap, the CPU1 BT stack is
    16 KiB (was 20 KiB) and the 32x64 CPU1 log ring is allocated lazily
    only when the file logger is enabled (~2 KiB saved by default).
  - AudioOut task priority raised from `idle+2` (same as MainTask) to
    `idle+3`, so cassette title scrolling/LVGL redraws cannot delay the
    21 ms DMA block refill.
  - `tools/test_speed_playback.py` now fails on any internal zero run >=64
    samples in the 2.5x capture; `test_bt_audio.py` continues to verify
    Speed 1.25x during active BT playback and RTP continuity.
  - Build `build-06613-stock/dump.bin` sha256
    `96091f02438c2aac118675680b4694402581a1b7dfa0777f2687e21e3bcbab34`,
    FIRM crc16 `0x2462`, XIP 519 828 B, ELF text 957 488 B.  **Flashed**
    to `301a:2800` (27.12.2026): range `0xD000:0x1A1000`, 101/101 `OK` +
    `VERIFY OK`, 100.0%; logs `logs/flash-06613-stock.stdout` /
    `.log`.  Emulator PASS: `test_speed_playback --backend stock` (max
    zero run 23), `test_bt_audio` (speed 1.25x over BT), `test_deep_sleep`.

## 0.66.12 — 2026-12-27

- **Fix playback speed in Bluetooth headphones (heap pressure):**
  - BT audio and the stock SOLA speed stage both live in the CPU0
    FreeRTOS heap; with the 0.66.8 CPU1 SBC context the first speed
    selection at >1.0x failed `alloc_engine()` (21.8 KiB) and silently
    stayed at 1.0x (`[SPEED] stock out of heap`).  The encoded frame ring
    is reduced 64 -> 32 slots (capacity 31 frames / ~90 ms, target 24
    frames) and the stock speed-stage input buffer 1024 -> 256 frames
    (save 3 KiB), freeing ~5.6 KiB so SOLA allocates while BT audio is
    active.  The heap-failure log now prints the free bytes.
  - `tools/test_bt_audio.py` checks that Speed 1.25x enters the stock
    stage during active BT playback with no heap error; local
    `test_speed_playback.py --backend stock` still PASS.
- Includes 0.66.11 Bluetooth on/off persistence (`bt_en` NV) and the
  0.66.10 manual Deep sleep polling-wake fix.
- Build `build-06612-stock/dump.bin` sha256
  `d36e6b668791a303968731eec7a80682d9f667fba9e1eacba9c43eaa8dd6fa3c`,
  FIRM crc16 `0xc274`, XIP 519 776 B.  **Flashed** to `301a:2800`
  (27.12.2026): range `0xD000:0x1A1000`, 101/101 `OK` +
  `VERIFY OK`, 100.0%; logs `logs/flash-06612-stock.stdout` /
  `.log`.  Tests PASS: `test_bt_audio.py` (incl. Speed 1.25x during BT),
  `test_bt_persist.py`, `test_speed_playback.py --backend stock`,
  `test_deep_sleep.py`, `test_tools_cpu_sleep.py`, `test_bt_ui.py`.

## 0.66.11 — 2026-12-27

- **Persist Bluetooth on/off state across boots:**
  - The toggle in Settings -> Bluetooth stores `bt_en` (1 on / 0 off) in
    NV and schedules a commit (`nv_commit_soon`), alongside the existing
    paired-device keys.
  - At boot `bt_boot_restore()` reads `bt_en` after settings/NV load:
    saved on initializes the BT driver/CPU1 and enables the controller
    (no automatic Inquiry/scan); saved off or absent leaves Bluetooth
    lazy/off as before.  The main-screen BT icon therefore appears at
    boot when Bluetooth was left on.
  - Includes the 0.66.10 Deep sleep polling-wake fix (unflashed in
    0.66.10): manual Tools -> Deep sleep no longer relies on PMU IRQ3/WFE
    and wakes by polling `PMU[0x31]`.
  - Emulator regressions PASS: `test_deep_sleep.py`,
    `test_tools_cpu_sleep.py`, `test_bt_audio.py`, `test_bt_avrcp.py`,
    and BT-state boot restore checks.

## 0.66.10 — 2026-12-27

- **Fix Deep sleep wake on hardware (polling wake path):** 0.66.9 unmasked
  the PMU interrupt masks, but real hardware still stayed in WFE after
  Tools -> Deep sleep.  The manual deep-sleep path now keeps normal
  CPU/peripheral clocks alive (panel sleep-in, backlight off, codec clock
  gated, CPU1 paused), suspends the scheduler and polls the PMU power-key
  register (`0x31`) every 5 ms until a press/long event arrives, then
  restores panel/codec/backlight/CPU1/UI.  This removes the dependency on
  PMU IRQ3 and on the unverified RAM clock-down/WFE vector path that never
  woke on hardware.  The old RAM path remains in the source for a future
  hardware-verified re-enable.
  - Emulator PASS: `test_deep_sleep.py` (playback stop -> deep sleep ->
    short POWER wake -> UI restored) and `test_tools_cpu_sleep.py` (CPU
    divider, deep sleep/wake, bootloader).

## 0.66.9 — 2026-12-27

- **Fix Deep sleep wake on hardware (only reset recovered):**
  - The production boot path skipped `board_pmu_pre_init()`, so the stock
    PMU interrupt-mask registers (`0x19=0xE5`, `0x1A=0x83`, `0x4B=0xFF`)
    were never programmed.  Normal key polling still worked, but Tools ->
    Deep sleep waits in WFE for PMU IRQ3; with masked power-key interrupts
    the CPU never woke.  Added `board_pmu_irq_masks_init()` and call it from
    `board_power_prepare_shutdown()`.
  - `power_sleep_pmu_clear_ram()` now clears all PMU event latches
    (`0x30`, `0x31`, `0x4A`), not just `0x31`, so a stale VBUS/key event
    cannot immediately wake or hold IRQ3 asserted across sleep entry.
  - Emulator regressions PASS: `test_deep_sleep.py` (stop playback ->
    manual deep sleep -> short POWER wake -> UI restored) and
    `test_tools_cpu_sleep.py` (CPU divider, deep sleep/wake, bootloader).
  - Build `build-0669-stock/dump.bin` sha256
    `481abb0839ddaa878845a9a88fcbcde5202eacb34ea485b2350fa69512a9957c`,
    FIRM crc16 `0x41e8`, XIP 519 540 B.  **Flashed** to `301a:2800`
    (27.12.2026): range `0xD000:0x1A1000`, 101/101 `OK` +
    `VERIFY OK`, 100.0%; logs `logs/flash-0669-stock.stdout` /
    `.log`.

## 0.66.8 — 2026-12-27

- **BT audio stutter fix — move the A2DP SBC encoder to CPU1 and the stock
  mask-ROM codec core:**
  - `bt_audio.c`/`bt_audio.h` no longer encode SBC on CPU0.  CPU0 only
    applies gain/resampling, packs 128-frame stereo audio blocks into a
    shared 16-slot audio ring, and stays free for MP3 decode + SOLA speed +
    UI.  The vendored libsbc objects (`tools/sbc`) are no longer linked
    into the image; XIP shrinks by ~12 KiB and the 5.5 KiB `sbc_priv`
    heap allocation disappears.
  - `bt_driver.c` (CPU1) consumes audio blocks in 16-frame slices between
    BT baseband/vendor polls, encodes 83-byte SBC frames with the stock
    mask-ROM encoder (`0x1DBFC`/`0x1E358`/`0x1DBDA`, via new
    `bt_sbc_rom.c/.h`) and assembles 5-frame 428-byte RTP packets from a
    64-frame encoded ring.  The encoded ring has ~93 ms of target ahead
    plus emergency headroom for decoder bursts; 32-frame/64-slot ring
    keeps CPU0/CPU1 decoupled.
  - ROM encoder stream state is reset in place on track start/seek via
    the media epoch (`bt_sbc_rom_reset`), with no heap use during encode.
    `rom_heap_install()` is now called unconditionally in
    `bt_driver_init()` and `rom_heap.c` is built for all layouts.
  - `[BTA] packets=... rate=... blocks=... drops=...` reports the CPU1
    RTP packet counter; `[BTA] audio ring full` reports producer drops.
  - `tools/test_bt_audio.py` PASS: continuous RTP seq/ts, 5 valid SBC
    frames per packet, ffmpeg decodes the stream to ~441.4 Hz, pause/resume
    = AVDTP Suspend/Start, no HardFault/HANG; `test_bt_avrcp.py`,
    `test_speed_playback.py --backend stock` PASS.
  - Build `build-0668-stock/dump.bin` sha256
    `e29308a6b329d5a6dd09e196b4f074424660d2c767dc4a354f80827b2df319b4`,
    FIRM crc16 `0xaf4a`, XIP 519 540 B.  **Flashed** to `301a:2800`
    (27.12.2026): range `0xD000:0x1A1000`, 101/101 `OK` +
    `VERIFY OK`, 100.0%; logs `logs/flash-0668-stock.stdout` /
    `.log`.

## 0.66.7 — 2026-12-27

- **Fix hardware feedback on 0.66.6 (BT audio silent / headset volume keys):**
  - AVRCP now handles **Vendor Dependent SetAbsoluteVolume** (PDU `0x50`,
    `00 48 00 00 19 58 50 00 00 01 vv` after AVCTP header): maps
    `0..127 -> 0..100%`, updates NV/SD volume, shows the volume OSD when
    the screen is on, does not wake a dark screen, and answers AV/C
    `ACCEPTED` (ctype `0x09`).  Also answers `GetCapabilities` PDU `0x10`
    (Company ID `0x001958` and supported events incl. Volume Changed
    `0x0D`).  PassThrough parsing is aligned with the hardware-proven
    bare-metal check (`d[3]==0 && d[4]==0x48 && d[5]==0x7C`, op
    `d[6]&0x7F`); Volume Up/Down `0x41/0x42` remain handled too.
  - BT audio heap footprint reduced: ring 16 -> 8 slots and SBC frames are
    encoded directly into the hidden ring slot (no `cur_pkt[415]` or
    `sbc_out[128]` copy buffers), saving ~4 KiB of FreeRTOS heap; the exact
    `sbc_priv` (5552 B) remains heap-allocated.  `bt_audio_ready()` lets
    `audio_out.c` keep the local speaker alive (fallback, no mute) and logs
    `[BTA] route unavailable (encoder init failed)` if the encoder/context
    cannot be allocated, and logs `[BTA] route on <rate> Hz <ch> ch`.
  - `tools/test_bt_avrcp.py` extended: absolute volume `64 -> 50%`,
    `25 -> 20%`, AV/C ACCEPTED response check; existing PassThrough
    volume/OSD/background/screen-off cases and `test_bt_audio.py`,
    `test_speed_playback.py --backend stock`, `test_tone_gate.py` PASS.
  - Build (not flashed): `build-0667-stock/dump.bin` sha256
    `fcbacfa1b448f0971a2f9f0954a83f9ab8428ef42f66f14742c0727cae3afc67`,
    FIRM crc16 `0x323f`, XIP 531 368 B, ELF text 970 096 B.

## 0.66.6 — 2026-12-27

- **Stock SOLA speed backend is now the default:**
  - `Makefile SPEED_BACKEND ?= stock`; Sonic remains available with
    `SPEED_BACKEND=sonic` for A/B benchmarking.  `tools/test_speed_playback.py`
    defaults to stock too.
  - BT A2DP output works with the stock speed backend:
    `tools/test_bt_audio.py` PASS on the stock build (RTP/SBC stream,
    ffmpeg decode, speaker mute, pause/resume Suspend/Start).

- **AVRCP remote control for background playback and global volume:**
  - `bt_driver.c` now parses AV/C PASS THROUGH press events from the
    connected AVRCP controller (same frame validation as the working
    bare-metal test: `d[3]=0, d[4]=0x48, d[5]=0x7C, op=d[6]&0x7F`) and
    queues them CPU1 -> CPU0 in the shared block (`avrcp_ev[8]`,
    `bt_avrcp_pop`), while still echoing AVCTP responses.
  - CPU0 MainTask processes the queue every loop (`avrcp_tick`) before the
    screen check, so controls work while the player is closed/background,
    on any screen, and with the display off.  Operation IDs: Play `0x44`,
    Pause `0x46`, Stop `0x45` (pause), Next `0x4B`, Prev `0x4C`,
    Volume Up `0x41`, Volume Down `0x42`.  Player calls use the existing
    background-safe `player_resume/pause/key_next/key_prev`; volume uses
    `volume_step` (NV/SD settings, OSD only when the screen is on; does
    not wake a dark screen).
  - New `tools/test_bt_avrcp.py` PASS: AVRCP Pause/Play from the browser
    screen while the player runs in background (Suspend/Start and RTP
    stop/resume), Volume Up/Down on browser menu, main screen and with
    the screen off (backlight stays 0, no `[POWER] screen on`), AVRCP
    Play/Pause with the screen off, AVCTP responses, no errors.  Also
    PASS: `test_bt_audio.py` (stock build), `test_speed_playback.py`
    (`--backend stock`), `test_bt_tone_gate.py`, `test_mp3.py`,
    `test_screen_sleep.py --skip-deep`, `test_fast_keys.py`,
    `test_bt_ui.py`.
  - Build (not flashed): `build-0666-stock/dump.bin` sha256
    `c1d9271ac539d6413cc04df782355c88056e43fa5e6c19ccfc801795c2325f31`,
    FIRM crc16 `0xacd0`, XIP 531 108 B, ELF text 969 516 B.

## 0.66.5 — 2026-12-27

- **Speed row Left/Right stepping + stock SOLA click fix:**
  - While the player sheet Speed row is focused, physical Left/Right
    (`KEY_ID_VOL_UP`/`KEY_ID_VOL_DOWN`) now step the speed index down/up
    one state at a time, clamped at 1.0x/2.5x without cycling through the
    whole list; Power on the row still cycles forward.  Changes update the
    icon/label, speed stage, deferred SD folder save and `[PLAYER] speed
    left|right` log.  `tools/test_speed_playback.py` verifies both
    directions, both clamps, Power cycling, final 2.5x pitch/persistence on
    Sonic and stock builds.
  - Fixed the stock SOLA backend's partial-output hold state
    (`s_hold_pos`/`s_hold_len` in `src/audio_speed_stock.c`): when a
    1024-frame request left a tail of the 48-frame chunk, the remainder
    was replayed from the wrong offset (audible clicks even at 1.25x).
    The remainder is now stored from offset 0 with length `on - copy`.
    Host click test over 1.0..2.5x: `maxjump` 753-754, `jumps>1500` 0
    (was `maxjump` 12196 / 1047 jumps); emulator 2.5x capture stays
    non-silent/440 Hz.
- **Bluetooth A2DP audio output (SBC codec on CPU0 -> RTP on CPU1):**
  - Vendored libsbc 2.0 encoder (`tools/sbc/`, LGPL-2.1, copied
    `COPYING`/`COPYING.LIB`) with `pvPortMalloc`/`vPortFree` hooks and
    `-O2`; new `src/bt_audio.c` / `include/bt_audio.h` encodes stereo
    44.1 kHz joint-stereo 16-block/8-subband/loudness bitpool-35 SBC
    frames (83 B, header `9C BD 23`) and packs five frames into 415 B
    payload slots.
  - All encoder working state (16-slot packet ring + audio/SBC scratch)
    lives in one CPU0 heap context (~7.8 KiB); shared `.bss` grew only
    40 B.  `bt_driver.c` receives the ring address in the shared block
    and CPU1 sends A2DP RTP (428 B, PT96, seq +1, ts +640) paced off the
    ring, with Start/Suspend on play/pause/stop/EOF and epoch resets on
    track open/seek.  CPU0 audio worker detects `bt_is_sink_connected()`,
    feeds the encoder after the speed stage, and mutes local speaker DMA
    while the BT route is active; pause/resume map to AVDTP
    Suspend/Start.
  - New `tools/test_bt_audio.py`: virtual A2DP headset receives a valid
    stream (428 B RTP, PT96, seq/ts stepping, 5×`83` B SBC frames,
    geometry 44.1k/16/8/joint/loudness/bp35), ffmpeg decodes the captured
    SBC stream to a 441.4 Hz 440 Hz source tone, local capture is silent
    during BT playback (after the emulator's legacy boot test-sine),
    pause sends Suspend and stops RTP, resume sends Start and resumes.
    PASS; `test_bt_tone_gate.py`, `test_mp3.py`, and
    `test_speed_playback.py --backend sonic|stock` also PASS.
  - **Load at lowered emulated CPU frequencies:** isolated CPU0 SBC
    benchmark (`SBC_BENCH`, 176 384 frames = 4 s audio, CPU1 parked)
    measured 9.04% CPU0 at 192 MHz, 18.08% at 96 MHz, 36.16% at 48 MHz,
    72.38% at 24 MHz (linear scaling).  End-to-end Tasks benchmark
    (`tools/bench_bt_audio.py`) at 192 MHz: local route CPU0 15% /
    AudioOut 11%, BT route AudioOut 37% / RTP 67.5 packets/s; lower
    frequencies slow the end-to-end stream (62.5/s at 144 MHz, 54.7/s at
    128 MHz, 34.2/s at 96 MHz) because QEMU's icount budget is shared
    between CPU0 and the CPU1 BT stack plus the CPU0 `BTHLE` proxy spin
    (real hardware CPU1 has its own core).  Guarded `AUDIO_BENCH` /
    `SBC_BENCH` hooks remain available for repeatable measurements.
  - Code: XIP 534 488 B (Sonic) / 530 392 B (stock speed), +15 744 B vs
    0.66.4; ELF text 972 848 / 968 864 B; `sbc.o` 10 932 B +
    `sbc_primitives.o` 5 142 B text, `bt_audio.o` 1 561 B text + 8 B bss.
  - Builds (not flashed): Sonic `build-0665-sonic/dump.bin` sha256
    `281669c2a69a0a01b4557f5e17c2bb919c84c8dc535831e560f76c845a53c70e`
    FIRM crc16 `0x573e`, XIP 534 488 B; stock-speed
    `build-0665-stock/dump.bin` sha256
    `fd1692ce0715c3b52ef468a7019ff963c8c5270008bca29bab3092404eaac8d7`
    FIRM crc16 `0xd5dd`, XIP 530 392 B.

## 0.66.4 — 2026-12-27

- **Experimental stock-style variable-speed backend (`SPEED_BACKEND=stock`)
  and comparison with Sonic:**
  - Restored the T90026 stock post-decode SOLA algorithm described in
    `bt/stock-playback-speed.md` as `src/audio_speed_stock.c`
    (`Makefile SPEED_BACKEND ?= sonic` default; `SPEED_BACKEND=stock`
    selects the new backend, compiled with the same `audio_speed_*` API).
    It uses the stock N=480-frame window, 7*N history A, (N+1) Q16.16 B,
    T=48-frame C, linear correlation search with coarse L stride + +/-N/L
    refinement using packed `smlald`, linear crossfade, Q10/Q15 linear
    resampler and 2*N priming.  Sonic remains the production default.
  - `tools/test_speed_playback.py` accepts `--backend sonic|stock`;
    host ratio test and emulator test PASS on both builds (1.0..2.5x,
    pitch preserved, no fault/HANG, speed persistence).
  - **Benchmark** (60 s 44.1 kHz stereo 440 Hz test tone, `SL6801_CPU_FREQ_HZ=
    48000000`, DWT/CYCCNT per output frame converted to the 192 MHz model;
    baseline test-tone-only 27.7 counts = 1.27% CPU; values are total
    decode+speed and speed-stage-only load):
    - 1.25x: Sonic 5.91% (stage 4.64%) vs stock 18.41% (17.14%) — Sonic
      ~3.1x cheaper;
    - 1.50x: Sonic 9.77% (8.50%) vs stock 18.83% (17.56%) — Sonic
      ~1.9x cheaper;
    - 2.00x: Sonic 17.23% (15.96%) vs stock 19.45% (18.18%) — Sonic
      ~1.13x cheaper;
    - 2.25x: Sonic 20.76% (19.49%) vs stock 19.71% (18.44%) — stock
      ~5% cheaper;
    - 2.50x: Sonic 24.38% (23.11%) vs stock 20.03% (18.76%) — stock
      ~19% cheaper (stock cost is flat because block/correlation count is
      fixed per output frame; Sonic scales with consumed input).
  - **Code:** stock backend object `audio_speed_stock.o` 3 061 B `.text`
    + 4 B data + 300 B bss; Sonic `audio_speed.o` + `sonic.o` 7 912 B
    `.text` + 4 B data + 44 B bss.  Firmware XIP 514 648 B vs 518 744 B
    (-4 096 B with stock backend); full ELF text 953 276 vs 957 260 B.
  - **RAM:** measured speed-stage heap delta (heap at 1x vs active speed)
    = 21 800 B for stock port (A 13,440 + B 3,848 + C 384 + 4 KiB input
    staging) vs 51 240 B for Sonic (wrapper ring/input + Sonic stream
    buffers) — stock saves 29 440 B (~28.75 KiB, -57%).  Static RAM is
    300 vs 44 B `.bss`, so total speed-stage RAM is ~22.1 KiB vs
    ~51.3 KiB (-28.5 KiB).
  - Builds (not flashed): Sonic `build-0664-sonic/dump.bin` sha256
    `3d3a0311947e3c06528666c5e0ea20cf86985127c1909b0d9c2c80f8aca0541b`
    FIRM crc16 `0xb6b1`, XIP 518 744 B; stock-speed
    `build-speed-stock/dump.bin` sha256
    `a8a3678f10801bd99f9e7b2f284f47d4f8211cc1ac5c43a37e17f08d8c560b86`
    FIRM crc16 `0x1b0b`, XIP 514 648 B.

## 0.66.3 — 2026-12-27

- **Test Tone unlock gated on the A2DP sink connection (hardware hang
  after incoming page):**
  - `bt_is_sink_connected()` is true only when the link is encrypted,
    AVDTP signaling and media L2CAP channels are open and AVDTP Open was
    accepted (step 5) or the stream started (step 6) with a remote media
    CID.  The Bluetooth UI keeps the Test Tone button disabled and
    `tone_cb()` refuses clicks until then; `bt_core_tone_set()` also rejects
    `on=1` before that state, so an early press cannot be queued and start
    by itself during the incoming page / Auth / SDP / AVDTP setup race.
  - PASS: new `tools/test_bt_tone_gate.py` (headset holds the first AVDTP
    Open response: button locked, early press ignored and not queued,
    unlocks after Open + media channel, RTP tone starts and stops, no
    errors); `test_bt_reconnect`, `test_bt_pair`, `test_bt_ui`,
    `test_file_log`, `test_cassette_anim`, `test_mp3 --bt-on` on the
    default and stock-codec builds.
- **MP3 codec comparison (dr_mp3 vs stock mask-ROM, T90026 emulator):**
  - **CPU:** at 48 MHz with a 30 s 128 kbps 44.1 kHz MP3, decoder +
    file-read cost measured by DWT/CYCCNT (icount instruction basis) was
    239.6 vs 238.6 DWT counts/source frame for dr_mp3 vs stock (+0.4% for
    dr_mp3, noise level).  Converted to the 192 MHz profile that is
    ~479 vs ~477 cycles per source frame, ~21.1 vs ~21.0 Mcycles/s, both
    ~11.0% of CPU0.  Tasks screen at 48 MHz: CPU0 76% vs 75.5% median,
    AudioOut 49% vs 49% (includes UI/Tasks redraw); at 24 MHz both
    saturate near 100%, so the 48 MHz / cycle-counter figures are the
    meaningful comparison.
  - **Code:** decoder object `.text`/rodata is 28 093 B for dr_mp3 vs
    5 564 B glue for stock (the stock decoder itself runs from mask ROM and
    is not in XIP).  XIP image 518 744 B vs 499 288 B (-19 456 B with
    stock); full ELF text 957 260 vs 937 592 B (-19 668 B).
  - **RAM:** dr_mp3 uses `sizeof(drmp3)` 32 288 B + 12 288 B arena =
    44 576 B heap + 648 B static `.bss` = 45 224 B total.  Stock uses
    `stock_state_t` 18 520 B + ROM context/scratch/buffer 16 060 B =
    34 580 B heap + 24 B static = 34 604 B total, so stock saves ~10.4 KiB
    (~23%).  Measured FreeRTOS heap used while playing: 60 160 B vs
    50 184 B (-9 976 B with stock; includes the shared ~15.6 KiB
    AudioOut/player path).  Static ELF `.bss` 221 680 vs 221 048 B.
  - Added `tools/bench_mp3_codecs.py` for repeatable Tasks-load, heap and
    object-size comparison at configurable `SL6801_CPU_FREQ_HZ`.
- **Builds (not flashed):** default dr_mp3 `build-0663-drmp3/dump.bin`
  sha256 `8cbed7589eed8527ba354445d03495e97a6fa86fae4726e65cfe9b5aae0b4b49`,
  FIRM crc16 `0xcf8b`, XIP 518 744 B; stock test
  `build-0663-stock/dump.bin` sha256
  `f6686726c3276f43ea75cdf106d413e287c03ec8f32c545b1bbc0763f39b193d`,
  FIRM crc16 `0x0714`, XIP 499 288 B; both ASSETS 445 004 B, loadCrc
  `0x0cf9`, header crc `0x34db`.

## 0.66.2 — 2026-12-27

- **Restore the stock mask-ROM MP3 decoder as an experimental A/B option:**
  - `Makefile` gains `MP3_CODEC ?= drmp3` (default unchanged) /
    `MP3_CODEC=stock`, selecting restored `src/audio_mp3_stock.c`
    (mask-ROM decoder at `0x17548`/`0x174BC`/`0x17678`/`0x1750E` with the
    parser/refill glue and the same `audio_mp3_*` API as dr_mp3).
  - `sd_fs.c`: `ff_mutex_take()` again waits with `portMAX_DELAY` instead
    of a 1000 ms timeout, so slow UI SD writes cannot permanently stop the
    stream (`FR_TIMEOUT`); this was a known prerequisite of the stock path.
  - `audio_mp3_stock.c`: FreeRTOS ROM-heap hooks are installed only around
    the ROM `open` and `close` calls and previous hooks are restored
    immediately, so a running Bluetooth CPU1 core keeps its own isolated
    `rom_heap` hooks during playback.
  - `tools/test_mp3.py` auto-detects the selected decoder from `[AUDIO]
    stock codec:` and accepts both; stock A/B test compares audio against
    dr_mp3.
  - PASS on 0.66.2 stock test image: `test_mp3` (plain, `--bt-on`,
    `--tools-first`, `SL6801_SD_WRITE_BUSY_MS=300`),
    `emulator/tests/mp3_stock_test.py` (correlation 0.99997, RMS delta
    1.7%), `test_bt_reconnect`, `test_cassette_anim`.
  - Test image `build-stock-mp3/dump.bin` (no-touch, 2 097 152 B) sha256
    `60d2bce783acc2e4ec69cb8ff63b2213556742bd65edf00994c006e35687d228`,
    FIRM crc16 `0x05c0`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    445 004 B, XIP 499 100 B, boot stub 448 B.  Default dr_mp3 build
    `build-drmp3-0662/dump.bin` sha256
    `e39fb312c649bfc7ac567481fdcff258228121587bbc562f3ab775655feaac48`,
    FIRM crc16 `0xeebb`, XIP 518 556 B.  Not flashed yet.

## 0.66.1 — 2026-12-27

- **Hardware follow-up: smooth cassette scroll and robust Test Tone/BT
  recovery after auto-connect:**
  - Cassette reels are now a single 74x24 opaque RGB565 strip
    (`player_reels.png`, 10 frames, generated by
    `tools/make_cassette_reels.py`) blitted directly to the LCD window by
    `panel_flush_area()` from a heap staging buffer at 8 fps.  The reel
    animation no longer invalidates/repaints through LVGL, schedules a
    display refresh, or competes with the cassette title marquee; the
    LVGL strip object source is kept in sync silently for full redraws
    (wake/sheet close) and the animation still obeys Cassette spin,
    screen-off and idle-dim pause.
  - Test Tone / BT hang hardening: CPU1 stack increased from 12 KiB to
    20 KiB (256-byte guard); `bt_snap_read()` is bounded (400 tries) with
    a heap-cached last good snapshot instead of spinning forever on an
    odd seqlock after a CPU1 fault; `bt_core_service()` detects an odd
    seqlock for >200 ms and restarts CPU1; `bt_cmd_push()` is bounded to
    100 ms so UI key handlers never block on a dead CPU1 ring; CPU1
    startup repairs an odd seqlock left by a crashed publish.
  - Tone requested right after headset auto-connect now stays pending
    across SDP/AVDTP setup (and setup retries) instead of being cleared by
    `bt_proto_reset()`, and starts when AVDTP reaches the open state;
    connection loss/abort/disable/Stop Tone still clear it.
  - PASS on 0.66.1: `test_cassette_anim`, `test_bt_reconnect` (including
    Test Tone after auto-connect), `test_bt_pair`, `test_file_log`,
    `test_mp3 --bt-on`, `test_tasks_ui`, `test_memory_ui`.  Artifact
    `build-bt-cpu1/dump.bin` sha256
    `81379d91a12ace820beb9cebd936e68e3287aed4a349a88c65a528b777170818`,
    FIRM crc16 `0x1e07`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    445 004 B, XIP 518 556 B, boot stub 448 B.  Not flashed yet.

## 0.66.0 — 2026-12-27

- **Test Tone rename, BT device status above MAC, restored BT indicators,
  reels-only cassette animation + setting, MP3/UI/logging performance:**
  - `bt_ui.c` + `i18n.c`: the A2DP test button is labelled `Test Tone` /
    `Stop Test Tone` (RU `Тест-тон` / `Стоп тест-тон`).  In both paired and
    found Device submenus the connection status row (`Connected` /
    `Not connected` / `Not paired`) is shown above the MAC address rows.
    The button now unlocks from the ACL link (`bt_is_linked`) instead of
    waiting for the encryption flag, and CPU1 accepts the tone request as
    soon as the link is up, starting AVDTP once encryption/setup reaches
    the open state.  Early Authentication Complete / Encryption Change
    events arriving around Connection Complete are remembered by handle
    and adopted, and a duplicate Authentication Requested is skipped.
  - Restored compact Bluetooth rune indicators: `bt_icon_main.png` on the
    main screen (right of the battery, battery shifts left) and
    `bt_icon_pix.png` on the cassette status line (right of the battery,
    same rows), both visible only while Bluetooth is enabled.
  - Cassette animation split into a static `player_cassette_base.png` plus
    two 10-frame 24x24 reel strips (`player_reel_l/r`) via
    `tools/make_cassette_reels.py`; only the two reel windows are
    invalidated at 8 fps (10x less redraw area, ~236 KiB less flash).
    Reels animate only while the player screen is visible, playing, not
    under the player sheet, and not screen-off/idle-paused.
  - New Settings row `Cassette spin` (On/Off, NV `canim`, INI
    `cassette_anim`, default On) freezes/restarts the reel animation.
    Progress-bar time digits now update only when a glyph actually
    changes.
  - Performance: `hle_printf()` again tail-branches straight to ROM printf
    when the file logger is off (no `vsnprintf` per focus/key log); when
    enabled it feeds a low-priority `FileLog` worker owning all SD/FatFs
    open/write/sync/close work via a double 2 KiB RAM buffer (400 ms
    flush, 2 s sync) so MainTask never blocks on card I/O.  Logging stays
    readable/durable on disable, sleep and shutdown.
  - Screen-off volume keys no longer make playback choppy: the deferred
    `settings.ini` mirror now waits 1.5 s after the last change even with
    the screen off, and both the INI mirror flush and NV NOR commit are
    skipped while a track is playing (they flush on pause/stop, manual
    sleep, shutdown or reboot), keeping SD mutex contention and
    IRQ-masked NOR erase/program off the audio path.
  - Tests: new `tools/test_cassette_anim.py` (Cassette spin toggle + NV
    persistence, reels-only redraw, static when off, main/cassette BT
    icons on/off); `test_bt_reconnect.py` now verifies Test Tone unlocks
    and starts/stops after headset auto-connect; updated `test_bt_pair.py`,
    `test_file_log.py`, etc. for 0.66.0.  PASS: `test_mp3` (`--bt-on`,
    `--tools-first`), `test_file_log`, `test_bt_ui`, `test_bt_scan`,
    `test_bt_pair`, `test_bt_reconnect`, `test_cassette_anim`,
    `test_tasks_ui`, `test_tools_cpu_sleep`, `test_memory_ui`,
    `test_main_first_frame`, `test_ui_settings`, `test_screen_sleep`
    (`--skip-deep`), `test_idle_brightness` (`--skip-power-off`); MP3
    background playback with logger ON measured CPU0 ~5% in Tasks.
  - Preview: `assets/previews/stages/bt-cassette-ui-stage19.png`.
    Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `9c48da56ba612d5515caaf5a4afa9bdc078af20e93cc0496065c21a38230185e`,
    FIRM crc16 `0x5c51`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    432 524 B, XIP 518 348 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-27 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0660-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.65.0 — 2026-12-27

- **SD file logger toggled in TOOLS + CPU1 BT crash/hang recovery for Tone
  after auto-reconnect:**
  - **File logger**: `include/file_log.h`, `src/file_log.c`, wired into
    `hle_printf()` in `src/app_main.c` (formatted with new `vsnprintf()` in
    `src/libc.c`, then still sent to ROM printf) and `file_log_tick()` from
    MainTask.  Writes `/log.txt` on the SD card (append, 1 MiB cap, 1 KiB
    buffer flushed every 250 ms/flush calls, heap context only allocated
    when enabled).  Enabled state persists in NV key `flog`.
  - `src/tools_ui.c` + `i18n.c`: TOOLS bottom section **Debug log** with a
    `Log: Off` / `Log: On` toggle (focus stop 12/13 after Bootloader);
    enabling logs `[LOG] enabled` / `[LOG] file logging ON`, disabling
    flushes, closes and logs `[LOG] disabled` / `[LOG] file logging OFF`.
    `power.c` flushes the logger before manual sleep and shutdown.
  - **BT ring logging**: CPU1 writes a lock-free 32x64 ring in shared RAM
    (`s_shared.log_ring_addr` heap block, `log_enabled`) drained by CPU0
    `bt_core_service()` into the SD log with `[BT]` prefix.  Records HCI
    commands/events, core start/boot count, commands, tone state and RTP
    progress (`CORE`, `CMD`, `HCI C/E`, `TONE`, `RTP`, `NAME`), so a
    hardware failure can be diagnosed from `/log.txt`.
  - **Tone-after-auto-reconnect lockup**: CPU1 stack was only the 7.5 KiB
    CPU1_RAM window while the RTP path adds `rtp[428]` + `l2_send[548]`
    frames on top of the deep vendor ACL send path; overflow/fault left
    CPU1 dead (headset stuck in A2DP hiss, Tone/Disconnect/Turn Off
    commands ignored).  Moved CPU1 stack to a 12 KiB heap block with a
    64-byte guard below it; CPU1 exception vectors 2..6 now point to
    `bt_core_fault()` (sets shared `core_fault`); shared `core_heartbeat`
    is updated every CPU1 loop.  `bt_core_service()` checks stack guard /
    fault / 3 s heartbeat loss, logs `[BT] CPU1 restart ...`, forces Tone
    off (and sends AVDTP Suspend if step 6), gates/releases CPU1 with
    VTOR/IRQ26 re-arm so the command path recovers instead of locking up.
    `bt_get_cpu1_stats()` reports stack high-water from the new stack.
  - Tests: new `tools/test_file_log.py` PASS (no file before enable,
    enable writes header/LOG/TOOLS lines + NV `flog=1`, BT Turn On writes
    `[BT] CORE start` + `HCI C 0C03` + `HCI E 0E` into `/log.txt`,
    disable writes `[LOG] disabled` + `flog=0`); `test_bt_ui`, `scan`,
    `pair`, `reconnect`, `tasks_ui`, `tools_cpu_sleep`, `memory_ui`,
    `deep_sleep` PASS with 13-stop Tools layout.
  - Preview: `assets/previews/stages/bt-tools-logger-stage18.png` (TOOLS
    Debug log Off/On).  Artifact `build-bt-cpu1/dump.bin` (no-touch,
    2 097 152 B) sha256
    `c6b44fc0d8c4e5d084b3f34aa432382c215aa25645b8579c9a2928fd84382aed`,
    FIRM crc16 `0x23c3`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 515 668 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-27 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0650-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.64.2 — 2026-12-27

- **Bluetooth Device submenu header shows the device name with scrolling:**
  - `src/bt_ui.c`: the detail header title (previously the static string
    "Device") now shows the selected device's name, falling back to its
    MAC address if the name is not known yet.  The name sits in a 102 px
    horizontal clip viewport in the top bar; short names are centered and
    long names auto-scroll with the existing BT marquee timer (same
    scroll speed/delay settings as other rows/titles).
  - The duplicate scrolling name line was removed from the detail body
    (buttons stay on top; MAC/Class/state/diagnostic text rows remain
    focusable for vertical scrolling).  Device detail focus is now
    Back(0), action button(s), then text rows (paired detail 8 stops;
    `test_bt_pair.py` updated to 3/8 .. 7/8).
  - Emulator PASS: `test_bt_pair.py` (with 15 settings keys in NV);
    extra header-scroll check waits for `[BT] row end, hold 2s`, verifies
    the header visibly moves (`diff > 100`), long name scrolls from
    `JBL TUNE590BT L...` to `...590BT Long Name`.
  - Preview: `assets/previews/stages/bt-header-name-stage17.png` (found
    header name / paired long header / scrolled header end).
  - Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `387d9650cca058f8cd7ea0920cf91f0f7ef205442553ebc3880817a00e40afc3`,
    FIRM crc16 `0xf821`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 512 264 B, boot stub 448 B.  Not yet flashed.

## 0.64.1 — 2026-12-26

- **Fix missing paired device name after reboot (NV store overflow):**
  - Root cause: `NV_MAX_ENTRIES` was 16, but each paired BT slot uses 13
    NV keys (12 data words with MAC/link key/name + class), while normal
    settings use up to 15 keys (`bright`, `volume`, `theme`, `font`,
    `lang`, `scroll`, idle/sleep, ...).  On a real device with saved
    settings the store filled up during `bt_cpu0_persist_slot()` and the
    ignored `nv_set()` failures silently dropped the tail words — often
    after the MAC/key prefix, so after reboot the paired row showed only
    the MAC address and no name (and the link key could also be incomplete).
  - `include/nv.h`: increased `NV_MAX_ENTRIES` 16 -> 64 (3 pair slots x
    13 + 15 settings fits with headroom; blob 16 + 64*16 = 1040 bytes,
    still inside the two 4 KiB NV sectors).  Old 16-entry blobs remain
    readable (CRC is over `count*16` only).
  - `src/nv.c`: moved the larger NV working arrays (`s_slots`, `s_blob`,
    `s_readback`) to the isolated `.bt_ram` section in the BT layout
    (cleared by `xip_main` before `nv_init()`); `.bss` headroom is
    0x458 bytes, `.bt_ram` ends at `0x0080C940` below `0x0080CC40`.
    Added an explicit `[NV] full (...) cannot add ...` diagnostic.
  - `src/bt_driver.c`: `bt_pairs_load_nv()` now rejects old truncated
    slots: if any of words 0..5 (MAC/link key) is missing, logs
    `[BT] pair slot N incomplete in NV (link key); ignored` and drops the
    dead slot instead of authenticating with a zero-padded key and failing
    with `auth fail 05` after reboot; if only name words 6..11 are missing
    the slot is kept and Remote Name Complete refreshes/persists the name.
  - `tools/test_bt_pair.py`: pre-populates 15 settings keys in NV before
    pairing and verifies all 12 pair words + class + name bytes persist;
    also verified reload on a fresh boot (`s_pairs[0]` has MAC + name).
  - Emulator PASS: `test_bt_pair.py` on 0.64.1; fresh-boot NV reload
    probe (15 settings + pair slot -> slot0 used=1, MAC and
    `JBL TUNE590BT Long Name` restored); incomplete old slot probe
    (words 0..4 + cod only -> `[BT] pair slot 0 incomplete ... ignored`,
    `s_pairs[0].used == 0`).
  - Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `7a411ecf8e28247e9cdf2708a231c0b7c5c1246aff585672f3cec1bdcd7f5bfc`,
    FIRM crc16 `0x0f19`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 512 264 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0641-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.64.0 — 2026-12-26

- **Idle power-off policy with screen off and active playback + screen-off
  volume keys:**
  - `src/screensaver.c/.h`: idle handling is now a MainTask-driven
    `screensaver_tick()` (called every loop, also while the screen is off
    and LVGL timers are not serviced) instead of an LVGL timer only.
  - Manual screen off (long press / player sheet Screen off / player sleep
    timer) now arms the configured `idle_power_off` countdown while the
    screen is dark and powers off after that interval.
  - If the player is playing (`player_is_playing()`), idle power-off never
    shuts the device down: when the screen is on and the idle power-off
    deadline fires, the screen is blanked instead (log
    `[IDLE] player playing after Nmin idle -> screen off instead of power
    off`); while screen-off and still playing no power-off timer runs.
  - Once playback pauses/stops, the folder ends, or the player Sleep timer
    fires (pausing and blanking the screen), a fresh `idle_power_off`
    countdown is armed for the dark screen (log
    `[IDLE] power off after Nmin idle (screen off)`).
  - `src/app_main.c`: with the screen off and a track/book playing, physical
    Up/Down keys adjust volume via `volume_step()` (+/- with hold-repeat
    acceleration) without waking the screen; other screen-off keys remain
    ignored.
  - Verified in emulator with 1-minute idle policy: manual screen off ->
    power off at 59.3 s; playing track at 59.3 s -> screen off (no
    shutdown), then folder end -> fresh 60.1 s countdown -> power off;
    screen-off Up/Down volume logs `[KEY] VOL+/-` without `[POWER] screen
    on` and backlight stays 0.  `test_idle_brightness.py --skip-power-off`
    and `test_bt_ui.py` PASS on 0.64.0.
  - Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `cda666218c991fdfed52ecac222f5bc038ca78e351fd0574bb999e5da837ff43`,
    FIRM crc16 `0x0d81`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 512 088 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0640-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.63.0 — 2026-12-26

- **Idle low brightness now pauses all LVGL/UI animations globally:**
  - `include/screensaver.h` / `src/screensaver.c`: added global
    `volatile int g_ui_anim_paused` and `screensaver_anim_paused()`.  When
    the idle-low-brightness timer dims the backlight, the flag is set and
    all LVGL animations are paused; any key/touch activity (or screen-off
    reset) clears the flag and resumes them.  Logs
    `[IDLE] animations paused (running=N)` / `[IDLE] animations resumed
    (running=N)`.
  - `third_party/lvgl8/src/misc/lv_anim.c/.h`: new
    `lv_anim_pause_all()` / `lv_anim_resume_all()`.  Pausing stops the
    animation scheduler timer and makes `anim_timer`/`lv_anim_refr_now`
    skip work while paused; resume resets `last_timer_run` so infinite
    animations continue from the same frame instead of jumping ahead by
    the whole paused interval.  Covers all `lv_anim`/`lv_animimg` widgets
    (main background mascot, player cassette etc.).
  - Custom marquee/progress timers respect the same flag and return
    without redrawing while dimmed: browser title/row scroll, player title
    scroll and progress timer, BT row scroll.
  - Energy effect: after dim, CPU0 stops animation redraws and LVGL
    rendering until activity; the dim screen stays static and resumes
    without a visual jump.  CPU1 Bluetooth work is unaffected.
  - `tools/test_idle_brightness.py`: checks `[IDLE] animations paused`
    with running animations > 0 on timeout, `[IDLE] animations resumed`
    on key activity, and paused again on the next idle window.
  - Emulator PASS: `test_idle_brightness.py --skip-power-off`,
    `test_bt_ui.py` (0.63.0).
  - Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `ebd448ebaf859992e4eb8977c8051be37c3387840904cf6e5b21b9ca08543cbc`,
    FIRM crc16 `0xef11`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 512 088 B, boot stub 448 B.  Not yet flashed.

## 0.62.0 — 2026-12-26

- **Bluetooth: immediate menu focus, device menu button/text layout, A2DP
  test tone button and power/timer behavior:**
  - `src/focus.c` (`focus_select_first_content()`), `src/app_main.c`:
    a fresh screen entry now focuses the first content stop immediately
    (skipping the pinned header Back button); remembered screen positions
    are still restored on Back/return.  Applies to Settings, Bluetooth,
    Device, Tools, Tasks, Clock and other menus.  Fresh Settings lands on
    Bluetooth, fresh Bluetooth on the first button, fresh Device submenu
    on Pair/Connect/Disconnect, fresh Tools on Tasks.
  - `src/bt_ui.c`: in both paired and found Device submenus the action
    buttons (Pair/Connect/Disconnect/Forget) are placed at the top above
    the text; the device name and MAC/Class/state/diagnostic text rows are
    clickable focus stops so Up/Down scrolls through the details.  Back
    cursor offsets account for the new Tone button.
  - **Tone button** under Scan (`src/bt_ui.c`, `src/bt_driver.c`,
    `include/bt_tone_sbc.h`, `src/i18n.c`): shown when Bluetooth is on,
    disabled without an encrypted/connected device; pressing starts/stops
    the bare-metal A2DP test tone (AVDTP Start/Suspend, 428-byte RTP PT96
    packets with 5 SBC frames encoding the 413.44 Hz tone, paced at 640
    samples / 44.1 kHz) on CPU1.  Tone state is published in the shared
    snapshot (`bt_is_connected()`, `bt_is_tone_playing()`, `bt_tone_set()`)
    and cleared on link loss/disable/protocol reset.
  - Power/timers (`src/power.c`, `src/player.c`): while Bluetooth is
    enabled or the tone is active the idle 32 MHz deep-sleep transition is
    postponed so CPU1 keeps full-speed baseband/keepalive/A2DP timing;
    screen off alone keeps BT/Tone running.  Manual Deep sleep stops the
    tone, pauses/gates CPU1 before the PLL-off sleep and resumes it after
    wake.  Power off pauses CPU1 before the PMU-off sequence.  The player
    Sleep timer stops the BT test tone together with pausing local audio
    and turning the screen off.
  - Tests: `test_bt_pair.py` now also verifies Tone start (AVDTP Start,
    >=3 RTP packets of 428 B PT96 with 5 SBC frames) and stop, focus from
    buttons into all 9 Device text/button stops with detail scroll, and
    immediate menu focus; updated navigation counts in
    `test_tasks_ui.py`, `test_memory_ui.py`, `test_tools_cpu_sleep.py`,
    `test_mp3.py`, `test_scroll_speed.py`, `test_ui_settings.py`,
    `test_shutdown.py`.  PASS: `test_bt_ui.py`, `test_bt_scan.py`,
    `test_bt_pair.py`, `test_bt_reconnect.py`, `test_tasks_ui.py`,
    `test_memory_ui.py`, `test_tools_cpu_sleep.py`, `test_deep_sleep.py`,
    `test_mp3.py --bt-on`, `test_mp3.py --tools-first`,
    `test_scroll_speed.py`, `test_ui_settings.py`, `test_shutdown.py`.
  - Preview: `assets/previews/stages/bt-focus-tone-stage16.png` (Settings
    first-row focus, BT Scan+Tone, found/paired Device buttons-top,
    Tone playing, text focus/scroll).  Artifact `build-bt-cpu1/dump.bin`
    (no-touch, 2 097 152 B) sha256
    `bf1d94f5f34613c59cffde79162b37263c7e9fc0747c0c826b04a76becc6e8de`,
    FIRM crc16 `0xa981`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 511 576 B, boot stub 448 B.  Not yet flashed.

## 0.61.1 — 2026-12-26

- **TOOLS -> Tasks: show the CPU1 Bluetooth task and real CPU1 load:**
  - `src/bt_driver.c`/`include/bt_driver.h`: new `bt_get_cpu1_stats()`
    reports whether the CPU1 BT core is released/alive, whether the BT
    session is active (continuous poll = 100% CPU1) and the CPU1 stack
    high-water mark.  The stack window `0x00877000..0x00878EFF` is painted
    with `0xA5A5A5A5` once before CPU1 release and scanned on CPU0 when the
    Tasks screen samples.
  - `src/tasks_ui.c`: when CPU1 is running, adds a synthetic `BT` row
    (state `R` while enabled, `B` while idle; priority `P1`; CPU1 stack
    high-water; `C0 0% C1 100%` while enabled) and reports `CPU1 100%` /
    `C1 ON` in the summary/caption.  Previously the screen hard-coded
    CPU1 0% and only checked the old research `cpu1_ready()` flag, so after
    the 0.61.0 move to CPU1 the BT task disappeared and CPU1 always read 0.
  - `tools/test_tasks_ui.py`: defaults to `build-bt-cpu1`, keeps the
    BT-off `CPU1 0% OFF` checks, then enables Bluetooth and verifies
    `CPU1 100% ON`, the `BT st=R ... c0=0% c1=100%` row, and that MainTask
    stays CPU0-only.
  - PASS: `test_tasks_ui.py`, `test_bt_ui.py`, `test_bt_scan.py`,
    `test_bt_pair.py`, `test_bt_reconnect.py`.
  - Preview: `assets/previews/stages/bt-cpu1-tasks-stage15.png`
    (Tasks before/after Bluetooth Turn On: C1 OFF 0% vs BT row C1 100%).
    Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `51f3b056533ed44132ada9506b71e41ef8c721f57ff18f44ccb421317895731e`,
    FIRM crc16 `0x0c1c`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 509 760 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0611-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.61.0 — 2026-12-26

- **Bluetooth: move the whole BT stack to CPU1/context 2 so CPU0 tasks can
  never preempt the baseband poll loop:**
  - `bt_core_main()` on CPU1 runs the complete bare-metal BT stack
    (vendor overlay/baseband/BH, continuous 32 × `bt_hle_poll()`, HCI,
    L2CAP/SDP/AVDTP/AVCTP, pairing/auto-reconnect, diagnostics) with no
    FreeRTOS calls and no LVGL access.  CPU1 reads the CPU0 1 ms tick
    (`g_fw_rt_ticks`) for timers.
  - Added the CPU1 XIP trampoline (`bt_cpu1_trampoline`, stack
    `0x00878F00` in the 8 KiB CPU1 work area) released lazily by
    `bt_driver_init()` on first Turn On (`0x30000600/604/608` +
    `rcc_cpu1_release()`), leaving boot BT-dormant and CPU1 gated.
  - CPU0 public `bt_*` API is now a thin snapshot reader / command
    producer over a seqlocked shared block and a 16-entry command ring in
    `.bt_ram` (`ENABLE/SCAN/CONNECT_ADDR/CONNECT_SLOT/DISCONNECT/FORGET`).
    NV pair-slot persistence and UI redraws stay on CPU0 (`bt_core_service`
    in MainTask + `bt_ui_sync`); CPU1 never touches `nv_*` or LVGL.
  - RX ring made single-producer/single-consumer across cores (CPU0 HLE
    injection / CPU1 vendor callback -> CPU1 consumer; drop newest when
    full, DMB around head/tail).
  - Manual Deep sleep / power-off pause CPU1 with a safe handshake
    between snapshot updates (`pause_req/pause_ack`), gate it off before
    the PLL-off sleep sequence, then re-release and re-arm CPU1 VTOR/IRQ26
    after wake.  CPU1 reset no longer loses the BT vector table or NVIC
    enable; a BT-active manual sleep/wake regression passes.
  - QEMU model (`emulator/qemu/smartlink_sl6801.c`, emulator 0.82.4):
    IRQ26 line routed to both cores' NVICs (CPU1 takes it when its NVIC
    enables it), and a two-word bt-hle marker at `0x00878FF0` tells the
    firmware to proxy CPU1 HCI/ACL/poll seam calls through a CPU0 helper
    task so QEMU's CPU0 breakpoints still work.
  - Emulator regressions on `build-bt-cpu1/dump.bin`: `test_bt_ui.py`,
    `test_bt_scan.py`, `test_bt_pair.py`, `test_bt_reconnect.py`,
    `test_memory_ui.py`, `test_mp3.py --bt-on`, `test_mp3.py --tools-first`,
    `test_deep_sleep.py` PASS, plus BT-on manual sleep/wake CPU1 resume.
  - Preview: `assets/previews/stages/bt-auto-stage14.png` (settings row,
    BT on with CPU1 stack, scan idle/scanning/found/inquiry complete).
    Artifact `build-bt-cpu1/dump.bin` (no-touch, 2 097 152 B) sha256
    `ae4ce30d8213d6ce564b7f63b66f720260721f5f1b3e250aa5e1f9284825b2a9`,
    FIRM crc16 `0xb5bd`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 509 592 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0610-bt-cpu1.stdout` / `.log`.  Hardware result
    pending.

## 0.60.8 — 2026-12-26

- **Bluetooth: stop UI redraw preemption during SSP + event-ring
  diagnostics (0.60.7 photo showed stuck after IO Capability Reply):**
  - Decoded 0.60.7 photo statuses: `PAIRING... EV 0E 052B04` means HCI
    Command Complete for `0x042B` (IO Capability Request Reply) — pairing
    reached SSP and then stalled; `CONN FAIL FF EV 0E 051A0C` means the
    16 s connection watchdog fired with last Command Complete `0x0C1A`
    (Write Scan Enable); `CONN FAIL 08` is controller Connection Timeout
    (page timeout); `CONNECTING... EV 0F ...` is a Command Status event.
  - `src/bt_ui.c`: removed last-event/event-ring fields from `ui_hash`.
    Previously every HCI Command Complete changed the hash and triggered
    a full LVGL Device-screen rebuild in MainTask; since the continuous
    polling BT task is priority `idle+1`, that preemption stalled the
    vendor baseband right after IO Capability Reply.  Now the screen is
    rebuilt only on pairing phase/error transitions.
  - `src/bt_driver.c`: removed `bt_process_rx()` from inside
    `bt_idle_poll_1ms()`; now it matches final bare-metal exactly —
    32 × `bt_hle_poll()` (~30 µs) in the inner loop, event processing
    once per outer task loop.
  - Added a 5-entry HCI event ring (`bt_diag_t.ev[]`, 4 payload bytes each)
    and expanded the Device debug view (shown while busy/error) to
    status + last 4 events in `EVxx b0b1b2b3` format (+ Pair/Connect/
    Disconnect/Forget buttons below), so Command Complete/Status opcode
    and status bytes are fully visible for future photos.
  - Emulator regressions: `test_bt_reconnect.py`, `test_bt_pair.py`,
    `test_bt_scan.py`, `test_bt_ui.py`, `test_mp3.py --tools-first`,
    `test_mp3.py --bt-on`, `test_deep_sleep.py`, `test_memory_ui.py`
    PASS.
  - Preview: `assets/previews/stages/bt-auto-stage13.png`.  Artifact
    `build-bt-auto9/dump.bin` (no-touch, 2 097 152 B) sha256
    `ccb5da9febbd98d4026bb4e1465fe021531ad4b4b5a71004e3010c7004608a44`,
    FIRM crc16 `0x13aa`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 507 716 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26: range `0xD000:0x1A1000`,
    101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0608-bt-auto9.stdout` / `.log`.  No hardware
    result was recorded before 0.61.0 superseded it.

## 0.60.7 — 2026-12-26

- **Bluetooth: continuous bare-metal polling loop in the FreeRTOS BT task +
  on-screen pairing status/event diagnostics:**
  - Root cause of unstable pairing 1-in-5 attempts and page/connection
    timeouts: the BT task still blocked between iterations (waiting on
    notifications/tick); the final bare-metal main loop services
    `bt_hle_poll()` 32 times (~30 µs spacing) continuously while BT is on.
    `bt_driver_task()` now runs the same `bt_idle_poll_1ms()` loop
    (`32 × bt_hle_poll + process_rx + short delay`) continuously while
    enabled, only blocking when Bluetooth is off.  Task priority is
    `tskIDLE_PRIORITY + 1` so MainTask (2), AudioOut (2), Keys (3) and
    higher-priority work still preempt immediately; the BT task uses the
    remaining CPU like the bare-metal main loop.
  - New diagnostics API `bt_get_diag()` (`bt_driver.h`): connection
    `conn_ok`, errors (`conn_err`, `auth_err`, `enc_err`, `name_err`),
    `auth_ok`, `enc_ok`, last HCI event (`evt`, len, first 3 bytes) and
    IRQ26 count.
  - Device submenu (`src/bt_ui.c`) now displays the same live status
    strings as the final bare-metal test while connecting/pairing or on
    error: `CONNECTING...`, `PAIRING...`, `AUTH OK`, `AUTH+ENC OK`,
    `CONN FAIL xx`, `AUTH FAIL xx`, `ENC FAIL xx`, `NAME FAIL xx`, plus
    the last HCI event line `EV xx b0b1b2`; when idle again it returns to
    `Connected` / `Not connected` / `Not paired`.  `ui_hash` includes the
    diagnostic fields so the screen refreshes through each state.
  - `tools/test_bt_reconnect.py`, `test_bt_pair.py`, `test_bt_scan.py`,
    `test_bt_ui.py`, `test_mp3.py --tools-first`, `test_mp3.py --bt-on`,
    `test_deep_sleep.py`, `test_memory_ui.py` all PASS.
  - Preview: `assets/previews/stages/bt-auto-stage12.png` (includes a
    captured `CONNECTING...` / `EV 0E 010204` pairing screenshot).
    Artifact `build-bt-auto8/dump.bin` (no-touch, 2 097 152 B) sha256
    `df7bfe41877b4737a64633e871ba177acb7cb3a57327ff19a4dfa684aad397fa`,
    FIRM crc16 `0xe7ea`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 507 492 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0607-bt-auto8.stdout` / `.log`.  Hardware
    result: diagnostic photo showed stuck `PAIRING...` with
    `EV 0E 052B04` = Command Complete for IO Capability Request Reply
    `0x042B` (SSP reached, then stalled); also `CONN FAIL FF` after
    Command Complete `0x0C1A` and `CONN FAIL 08` page timeout.  Fixed in
    0.60.8.

## 0.60.6 — 2026-12-26

- **Bluetooth: remove remaining differences from the final bare-metal
  host (pairing during scan, link drop after a few seconds):**
  - `src/bt_driver.c` Inquiry Cancel now follows the final bare-metal
    handler exactly: no 500 ms status-only fallback and no Command Status
    `0x0402` timeout.  Pairing during an active inquiry waits for Command
    Complete `0x0402` (or Inquiry Complete `0x01`) and only then sends
    Create Connection.  The fallback could send Create Connection before
    the vendor controller had finished cancelling inquiry, which failed
    with Command Disallowed and explains pairing only after scan ended.
  - Removed the connection/auth watchdog abort of an established link.
    The final bare-metal host has no auth/setup abort: only a missing
    Connection Complete is recovered (16 s).  The old 8 s auth timer could
    clear `s_conn_handle` while the controller/headset still kept the link
    (headset thinks connected, UI Not connected, Connect fails).
  - `bt_vendor_wake(bit)` now also wakes the high-priority BT task
    (context-aware `xTaskNotifyGive` / `vTaskNotifyGiveFromISR`), not just
    IRQ26, so vendor command/event queues are pumped immediately like the
    bare-metal 30 µs poll loop.
  - FreeRTOS BT task priority raised to `tskIDLE_PRIORITY + 5`
    (`configMAX_PRIORITIES = 6`) so it preempts the software-timer task
    on baseband events, like stock `bt_isr_bh`.
  - RX ring raised to final bare-metal size `16 × 520` bytes (was
    `8 × 260`): large SDP/L2CAP/AVDTP responses are no longer dropped;
    the 8320-byte ring is allocated once from the FreeRTOS heap at
    `bt_driver_init()` (heap has >120 KiB free; `.bt_ram` shrinks to
    `0x4F40`).  `test_memory_ui.py` still PASS.
  - `tools/test_bt_reconnect.py`: Inquiry Cancel headset now returns the
    real Command Complete `0x0402`; pairing during scan PASS.  All other
    Bluetooth/MP3/deep-sleep/memory UI regressions PASS.
  - Preview: `assets/previews/stages/bt-auto-stage11.png`.  Artifact
    `build-bt-auto7/dump.bin` (no-touch, 2 097 152 B) sha256
    `76439c3009135096a9099a7b6438e48042ea617167240b5916e7623fa9c5d730`,
    FIRM crc16 `0x42b0`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 506 600 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0606-bt-auto7.stdout` / `.log`.  Hardware
    result: pairing succeeded only after ~5 attempts, button/pairing
    unstable, link still dropped after a few seconds; superseded by 0.60.7
    with continuous bare-metal-style polling and on-screen diagnostics.

## 0.60.5 — 2026-12-26

- **Bluetooth: fix vendor BH pump + immediate IRQ26 wake to match final
  bare-metal timing in the FreeRTOS BT task:**
  - Root cause of 0.60.4 failing exactly like before despite the ported
    SDP/L2CAP/AVDTP logic: two vendor-plumbing differences from the final
    bare-metal test.
    1. `bt_vendor_bh_poll()` processed normal IRQ26 flag entries into the
       vendor BH handlers but only called `bt_vendor_pump()` in the
       overflow path.  Pending vendor queue bits stayed until the next
       FreeRTOS tick, so page/connection/L2CAP/pairing events stalled.
       It now matches the final bare-metal implementation exactly: count
       processed flags and call `bt_vendor_pump()` whenever any flag was
       handled.
    2. The FreeRTOS BT task only polled `bt_hle_poll()` once per 1 ms tick.
       Bare-metal explicitly warns that 1 ms delay misses 625 µs page
       slots; stock `bt_isr_bh` preempts immediately.  `bt_vendor_irq26()`
       now wakes the high-priority BT task with
       `vTaskNotifyGiveFromISR()` + `portYIELD_FROM_ISR()` on every IRQ26
       event, so it services BH/queue immediately; the 1 ms task timeout is
       only for software timers/keepalive when no IRQ arrives.
  - BT task stack raised from 4 KiB to 5 KiB (`configMINIMAL_STACK_SIZE*5`)
    for the ported L2CAP/SDP/AVDTP call depth; `.bt_ram` still fits
    (`0x5740` within `0x5B40`).
  - `tools/test_bt_reconnect.py`, `test_bt_pair.py`, `test_bt_scan.py`,
    `test_bt_ui.py`, `test_mp3.py --tools-first`, `test_mp3.py --bt-on`,
    `test_deep_sleep.py`, `test_memory_ui.py` all PASS.
  - Preview: `assets/previews/stages/bt-auto-stage10.png`.  Artifact
    `build-bt-auto6/dump.bin` (no-touch, 2 097 152 B) sha256
    `6d66cb22726c8e3a74d6fc28bb9b2ddb23b1d97e651f450c92aeafeb3d12b37d`,
    FIRM crc16 `0x896a`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 506 724 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0605-bt-auto6.stdout` / `.log`.  Hardware
    result: unchanged (pairing failed during scan, link dropped after a
    few seconds); remaining differences from the final bare-metal source
    fixed in 0.60.6.

## 0.60.4 — 2026-12-26

- **Bluetooth: port the final hardware-proven bare-metal HCI/L2CAP/SDP/AVDTP
  setup logic into the FreeRTOS BT task (pairing fix):**
  - Root cause of pairing stopping in 0.60.3: the hand-written minimal
    AVDTP keepalive opened PSM 0x0019 directly without the bare-metal
    SDP → L2CAP channel setup → AVDTP Discover/GetCapabilities/SetConfig/
    Open sequence.  The final bare-metal test (`BT test #30`) had that full
    sequence hardware-proven, including setup retries/watchdog and
    GetCapabilities keepalive timeout.
  - `src/bt_driver.c`: replaced the minimal L2CAP/AVDTP helper with the
    final bare-metal Bluetooth logic driven from `bt_service_timers()` /
    `bt_process_rx()` in the FreeRTOS BT task:
    - `bt_proto_reset()` allocates four L2CAP channels on Connection
      Complete: SDP PSM 0x0001, AVDTP signaling PSM 0x0019, AVDTP media
      PSM 0x0019, AVCTP PSM 0x0017 (fresh CIDs per connection).
    - After Encryption Change: deferred stack start (100 ms) connects SDP,
      sends the same two ServiceSearchAttributeRequest queries (A2DP Sink
      0x110B, AVRCP Target 0x110C), waits for both SDP responses (1.5 s
      timeout), opens AVDTP signaling, runs Discover → GetCapabilities/
      SBC SetConfiguration → Open, then opens AVDTP media and AVCTP.
    - Implements incoming L2CAP Connection Request (accept matching PSM
      with fresh local CID, reject unsupported with PSM not supported),
      Connection/Configure Request/Response, Disconnection Request/Response,
      L2CAP Echo reply, AVDTP reject/retry/SEP parsing, AVCTP response.
    - Same channel/config retry timing (1.5 s), AVDTP retry (2.5 s), 4 s
      setup progress watchdog with 2 full restarts then disconnect, and
      AVDTP GetCapabilities liveness keepalive every 1 s with 2.5 s timeout
      (instead of the earlier Discover probe).  Link Supervision Timeout is
      still resent after Encryption Change.
    - Retains the FreeRTOS-specific behavior from 0.60.2/0.60.3: graceful
      Turn Off pumping the vendor transport until Disconnection Complete;
      no player-initiated auto-connect (only paired headset incoming page
      `0x04`, including during inquiry); Back restores the device row.
  - `tools/test_bt_reconnect.py`: now also exercises the full SDP/AVDTP
    profile setup by checking `avdtp_sig` role channel + GetCapabilities
    tx/rx; PASS.  `test_bt_pair.py`, `test_bt_scan.py`, `test_bt_ui.py`,
    `test_mp3.py --tools-first`, `test_mp3.py --bt-on`,
    `test_deep_sleep.py`, `test_memory_ui.py` all PASS.
  - Preview: `assets/previews/stages/bt-auto-stage9.png`.  Artifact
    `build-bt-auto5/dump.bin` (no-touch, 2 097 152 B) sha256
    `dcc1bf786e6eedb61f199336ae94b63abb06c026a5a10eeb92a73483561b4b12`,
    FIRM crc16 `0x6dee`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 506 672 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0604-bt-auto5.stdout` / `.log`.  Hardware
    result: behavior unchanged (pairing only after scan ended, link drop
    after a few seconds, headset-initiated reconnect failed); root cause
    was vendor BH/task timing, fixed in 0.60.5.

## 0.60.3 — 2026-12-26

- **Bluetooth hardware follow-up: ACL keepalive, headset-only auto-connect,
  cursor restore (emulator PASS):**
  - Root cause of "connected then disappears after ~10 s": the HCI-only
    host set Link Supervision Timeout 5 s and then sent no ACL/air traffic
    while idle.  The controller dropped the link while the headset still
    considered itself connected, leaving the UI `Not connected` and manual
    Connect paging a stale peer.  `src/bt_driver.c` now implements the
    bare-metal-style liveness keepalive: minimal L2CAP signaling + AVDTP
    signaling channel (PSM 0x0019, open/configure, Echo reply, incoming
    channel request/reject, Disconnect handling), responds to incoming ACL
    frames in `bt_process_rx`, and sends an AVDTP Discover probe every 1 s.
    Link Supervision Timeout `0x0C37` is resent 40 ms after Encryption
    Change (as in the bare-metal host) in addition to the post-connect write.
  - Player-initiated auto-connect is disabled for now, per feedback: Turn On
    no longer schedules an outgoing page, and paired Inquiry/EIR results no
    longer trigger Create Connection.  The only automatic reconnect is an
    incoming page `Connection Request 0x04` from the paired headset while
    page scan `0x03` is active (accepted even during an inquiry: Inquiry
    Cancel first, then `Accept Connection Request 0x0409`, stored link key,
    auth/encryption/name).  Manual Connect/Pair from Device submenu remains.
  - `src/bt_ui.c`: Back from the Device submenu restores focus to that
    device row in the Bluetooth list (paired or found), instead of jumping
    to `Turn Off`.
  - `tools/test_bt_reconnect.py`: now asserts no player auto page on Turn
    On or paired EIR, headset incoming page reconnects after Turn On and
    during active inquiry (cancel -> accept, no Create Connection), AVDTP
    keepalive channel + tx/rx probes + post-encryption `0x0C37` resend, and
    Back cursor restore; PASS.  `test_bt_pair.py` verifies Back focuses the
    paired row so Play/Pause immediately reopens it; PASS with
    `test_bt_scan.py`, `test_bt_ui.py`, `test_mp3.py --tools-first`,
    `test_mp3.py --bt-on`, `test_deep_sleep.py`, `test_memory_ui.py`.
  - Preview: `assets/previews/stages/bt-auto-stage8.png`.  Artifact
    `build-bt-auto4/dump.bin` (no-touch, 2 097 152 B) sha256
    `832a888121779363f0d51eb2429c7ce7bb1080ab11f6d09245c200357a7f7af4`,
    FIRM crc16 `0xdcef`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 504 492 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0603-bt-auto4.stdout` / `.log`.  Hardware
    result: pairing stopped working with the hand-written minimal AVDTP
    keepalive; superseded by 0.60.4 which ports the final bare-metal stack.

## 0.60.2 — 2026-12-26

- **Bluetooth reconnect aligned with the hardware-proven bare-metal host
  (BT tests #22–#30; emulator PASS):**
  - `src/bt_driver.c` link loss / Disconnection Complete no longer starts
    blind outgoing auto-paging.  It clears the link state and sends Write
    Scan Enable `0x03` (inquiry+page scan), matching the bare-metal
    `reset_link_to_scan(0)` proven on hardware: the paired headset pages
    the player when powered on, and the host accepts.
  - Incoming `Connection Request 0x04` is accepted even while an outgoing
    page or inquiry is pending (unless already accepting): it clears the
    pending outgoing state, cancels an active inquiry first, then sends
    `Accept Connection Request 0x0409` (role 1) after Inquiry Complete,
    replies to Link Key Request with the stored key, and runs normal
    auth/encryption/name.  Link Key Notification no longer schedules an
    outgoing page; reconnect is driven by the headset page or scan.
  - Inquiry Result `0x02` / Extended Inquiry Result `0x2F` now call the
    equivalent of bare-metal `auto_connect_if_paired()`: if the result
    address matches a paired slot, clear any pending wait, cancel inquiry
    (`0x0402`) and page the stored address (`0x0405`); Page Timeout `0x04`
    retries up to twice via the existing retry path.  Page scan `0x03` is
    restored after final failure.  Turn On still performs a single direct
    auto-connect pass over paired slots after 800 ms (no background retry
    loop); if it fails, the player stays page-scannable for the headset.
  - Graceful Turn Off from 0.60.1 is retained (HCI Disconnect / Create
    Connection Cancel + Scan Enable `0x00`, keep polling vendor BH/RX up
    to 1.5 s until Disconnection Complete before the BT task sleeps) — this
    is the fix for headphones still reporting connected after BT off and
    for stale links breaking Turn On auto-connect.  Connection watchdog
    (16 s overall, 8 s auth/setup) and Scan-cancel `0x0408` are retained.
  - `tools/test_bt_reconnect.py`: updated to the bare-metal model — post-pair
    link drop asserts no blind second `0x0405`, page scan `0x03`, then
    `headset.page_host()` -> `0x0409` accept + `0x040B` link key + auth/name;
    Turn On with two `Page Timeout 0x04` failures reconnects on third page;
    Scan cancels pending auto page; paired EIR during inquiry triggers
    auto-cancel + Create Connection and connects.  PASS.  Regressions
    PASS: `test_bt_pair.py`, `test_bt_scan.py`, `test_bt_ui.py` (MP3/deep
    sleep/memory UI passed on the same driver layout in 0.60.1).
  - Preview: `assets/previews/stages/bt-auto-stage7.png`.  Artifact
    `build-bt-auto3/dump.bin` (no-touch, 2 097 152 B) sha256
    `cd146e32bfec1e669f98a66072efbf1c226d8c5b50b9011d23f3a938a152041f`,
    FIRM crc16 `0x04be`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 503 180 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0602-bt-auto3.stdout` / `.log`.  Hardware
    verification pending.

## 0.60.1 — 2026-12-26

- **Bluetooth hardware follow-up: graceful Turn Off, continuous auto-connect
  retries, page-scan restore (emulator PASS, awaiting hardware flash):**
  - `src/bt_driver.c` Turn Off now runs a graceful disable phase before the
    BT task goes dormant: send HCI Disconnect (or Create Connection Cancel
    for an in-flight outgoing page), Write Scan Enable `0x00`, keep polling
    the vendor transport/BH and processing RX for Disconnection Complete
    (max 1.5 s, then finalize).  Previously the task slept immediately after
    queueing Disconnect, so on hardware the ACL could survive Turn Off
    (headphones still reported connected; the stale link also broke Turn
    On auto-connect and left `Connecting...`).
  - Auto-connect now retries continuously while Bluetooth is on with paired
    slots and no manual Disconnect/Forget: round-robin paired slots, page
    scan is re-enabled (`0x0C1A 0x03`) after failed page attempts, final
    failure backs off 4 s, and each attempt has the 16 s watchdog (8 s
    auth/setup).  Turn On initial auto-connect delay is 800 ms.  This lets
    headphones reconnect when powered on later (or via their own page) and
    guarantees Turn On auto-connect retries if the first page fails.
  - Pressing Scan cancels an in-flight automatic connection (HCI Create
    Connection Cancel `0x0408`) and clears the retry loop; manual Connect /
    Disconnect / Forget / Turn Off also stop or suppress automatic retries
    as before.  Late Connection Complete during disable is dropped with a
    Disconnect command; timers are gated while disabled.
  - `tools/test_bt_reconnect.py`: extended checks — graceful disable reaches
    `s_applied_enabled=0`, simulated two full failed auto-connect rounds
    (`Page Timeout 0x04`) still retry until the headset answers, page scan
    `0x03` is restored after failures, and Scan cancels a pending auto-page
    (`0x0408` before Inquiry `0x0401`).  PASS.  Regressions PASS:
    `test_bt_pair.py`, `test_bt_scan.py`, `test_bt_ui.py`,
    `test_mp3.py --tools-first`, `test_mp3.py --bt-on`,
    `test_deep_sleep.py`, `test_memory_ui.py`.
  - Preview: `assets/previews/stages/bt-auto-stage6.png`.  Artifact
    `build-bt-auto2/dump.bin` (no-touch, 2 097 152 B) sha256
    `d64301e2df7aa1e085a231f2c2d313a3c79997aabd4a5a459b42c36b0e67f377`,
    FIRM crc16 `0xcf2d`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 502 888 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26: range `0xD000:0x1A1000`,
    101/101 `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0601-bt-auto2.stdout` / `.log`; superseded by
    0.60.2 to match the bare-metal reconnect model.

## 0.60.0 — 2026-12-26

- **Bluetooth pairing/auto-connect fixes from hardware feedback
  (emulator PASS, awaiting hardware flash):**
  - `src/bt_ui.c` + `src/i18n.c`: found-device Device submenu now uses
    `Pair` / `Pairing...` / `Not paired` (RU `Сопрячь` / `Сопряжение...` /
    `Не сопряжено`) instead of `Connect`; paired devices still show
    `Disconnect` or `Connect` as appropriate.  Class of Device is kept in
    both found and paired detail.  Smart TV Pro `0x2C0420` decodes as
    `car audio`; the Car Audio minor class stays allowed.
  - `src/bt_driver.c` auto-connect: enabled Bluetooth schedules connection
    to a paired slot after Turn On (600 ms), unexpected link loss schedules
    reconnect (800 ms), and Link Key Notification schedules reconnect
    (900 ms).  Manual Connect clears the manual-disconnect guard; user
    `Disconnect`/`Forget` suppress automatic reconnect until manual Connect
    or next Turn On.  This also connects automatically when the headset
    drops the link immediately after SSP pairing.
  - `src/bt_driver.c` scan/pair race: connecting from a found device while
    inquiry is active sends Inquiry Cancel and waits for Inquiry Complete;
    if the controller only ACKs with Command Status (or sends nothing),
    a 500 ms fallback stops inquiry and sends Create Connection instead of
    hanging forever.  Command Complete/Status for Inquiry Cancel `0x0402`
    are handled.  A 16 s connection watchdog (8 s auth/setup after
    Connection Complete) clears a stuck `Connecting...` state and aborts
    the handle; normal pairing retries remain unchanged.
  - New `tools/test_bt_reconnect.py`: PASS — Pair while scan active with a
    status-only Inquiry Cancel (no Inquiry Complete), pairs and cancels
    scan; immediate post-pair link drop auto-reconnects with link key;
    paired slot/class persisted; Turn Off/On auto-connects again.
  - Regression PASS: `test_bt_pair.py`, `test_bt_scan.py`, `test_bt_ui.py`,
    `test_mp3.py --tools-first`, `test_mp3.py --bt-on`,
    `test_deep_sleep.py`, `test_memory_ui.py`.
  - Preview: `assets/previews/stages/bt-auto-stage5.png`.  Artifact
    `build-bt-auto1/dump.bin` (no-touch, 2 097 152 B) sha256
    `a1f73a105069c51782d61c52ec21f0f777bca3771a1f34fd678a322ac6cd977b`,
    FIRM crc16 `0xa253`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 501 972 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0600-bt-auto1.stdout` / `.log`.  Hardware
    verification pending.

## 0.57.0 — 2026-12-26

- **Bluetooth stage 3 — scanning UI with blocked `Scanning...` button
  (emulator PASS, awaiting hardware flash):**
  - `src/bt_ui.c`: when enabled the Bluetooth screen now shows `Turn Off`
    and `Scan`; while an inquiry is active the Scan button is disabled
    (`LV_STATE_DISABLED`, muted style), its label changes to
    `Scanning...` (RU `Сканирование...`) and `scan_cb` ignores repeated
    activation, so Play/Pause on the focused button cannot start a second
    inquiry.  After Inquiry Complete the button returns to `Scan` and is
    re-enabled.  Found devices from Inquiry/Extended Inquiry results are
    listed below (`Found:`, EIR name or MAC address); the body scrolls
    vertically, and `bt_ui_sync()` hashes scanning/error/found state so the
    screen redraws as results arrive.
  - `src/bt_driver.c`: base init now writes scan enable `0x03`
    (inquiry+page scan, stock value) instead of stage-1 `0x00`, so the
    controller is discoverable while Bluetooth is on.  Inquiry, EIR
    parsing and the 1 ms wake/service path already existed; Turn On still
    does not start Inquiry automatically.
  - `src/i18n.c`: RU strings `Сканировать`, `Сканирование...`,
    `Найдено:`, `Максимум 3 устройства`.
  - New `tools/test_bt_scan.py` (HLE headset with delayed Inquiry):
    PASS — Turn On does not scan, Scan sends `0x0401`, button shows
    `Scanning...`, repeated Play/Pause sends no second scan callback or
    Inquiry, EIR result adds found device, Inquiry Complete ends scanning,
    Scan re-enables and starts a second Inquiry; no HardFault/HANG.
  - Regression PASS: `test_bt_ui.py`, `test_mp3.py --bt-on`,
    `test_mp3.py --tools-first`, `test_usb_msc.py`,
    `test_memory_ui.py`, `test_deep_sleep.py`.
  - Preview: `assets/previews/stages/bt-scan-stage3.png`.  Artifact
    `build-bt-scan1/dump.bin` (no-touch base, 2 097 152 B) sha256
    `6c92bcfb59b06880a566e3da9b7c77c5b3c060e62f27becd67c1d16ddc8a4a25`,
    FIRM crc16 `0xa128`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 496 680 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0570-bt-scan1.stdout` / `.log`.  Hardware
    verification pending.

## 0.59.1 — 2026-12-26

- **Bluetooth Device submenu on found devices + Class of Device display
  (emulator PASS, awaiting hardware flash):**
  - `src/bt_ui.c`: pressing a **found** device now opens the **Device**
    submenu instead of connecting immediately.  The submenu shows the
    device name, `MAC` + address, `Class` (`0xXXXXXX` + short decoded type
    such as `headset`, `speaker`, `headphones`, `hi-fi`, `TV/display`),
    connection state (`Not connected` / `Connecting...` / `Connected`),
    and a `Connect` button; while connecting the button becomes
    `Connecting...` and is disabled, then the view switches to the paired
    detail (`Disconnect`/`Connect`, `Forget`) automatically once paired.
    Pressing a paired row opens the same Device submenu with class,
    MAC, state, `Disconnect`/`Connect`, `Forget`.
  - `include/bt_driver.h` + `src/bt_driver.c`: `bt_dev_t` now carries the
    24-bit `cod`; found and paired slots store Class of Device.  Paired
    class is persisted in NV as an extra `btNcod` key (the existing 12
    `btNw0..11` keys/slot are unchanged) and erased by Forget.
  - `src/i18n.c`: `Class` → `Класс`, `Connecting...` → `Подключение...`.
  - `tools/test_bt_pair.py`: updated for the found-device submenu — checks
    `[BT-UI] detail found=0 addr=11:22:33:44:55:66 cod=0x240404`, Connect
    from submenu pairs, NV persists `bt0cod=0x240404`, Back to list and
    paired row reopens Device submenu with MAC/class, Disconnect and
    Forget still work.  `test_bt_scan.py` and `test_bt_ui.py` PASS.
  - Preview updated: `assets/previews/stages/bt-pair-stage4.png`.  Artifact
    `build-bt-pair2/dump.bin` (no-touch base, 2 097 152 B) sha256
    `8f3dfd41ceef9a0b4a0ab7eda5ff21ab23fc302b915ce633367102404d2f2d97`,
    FIRM crc16 `0xe9d4`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 500 516 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0591-bt-pair2.stdout` / `.log`.  Hardware
    verification pending.
  - Note: Smart TV Pro still passes the audio-output CoD filter if it
    advertises one of the allowed Audio/Video output minor classes; the
    Class value is now visible in its Device submenu for exact filtering
    in the next step.

## 0.59.0 — 2026-12-26

- **Bluetooth stage 4 — pairing, paired submenu (name/MAC), disconnect
  and Forget (emulator PASS, flashing to T90026):**
  - `src/bt_ui.c`: restored the full scan/paired UI with current
    protections: `Turn Off` and `Scan` stay disabled while scanning
    (`Scanning...`), audio-only scan filter remains, and focused device
    names use the horizontal marquee.  Found-device rows start
    `bt_connect_addr()`; the `Paired (n/3)` list marks the connected
    device with `*` and opens a **Device** submenu on press showing the
    device name, `MAC` label + formatted address, `Connected` /
    `Not connected` state, `Connect`/`Disconnect`, and `Forget`.
    Back in the submenu returns to the Bluetooth list; Back there returns
    to Settings/main with focus restore.  Action logs:
    `[BT-UI] connect found=`, `detail slot=`, `disconnect slot=`,
    `connect slot=`, `forget slot=`.
  - `src/bt_driver.c`: `bt_driver_init()` now calls `nv_init()` and
    `bt_pairs_load_nv()` so paired slots persist across reboot, while
    Bluetooth still starts off and the BT task/vendor init remain lazy on
    first Turn On.  Pairing stores 12 NV words/slot and Forget erases them.
  - `src/i18n.c`: RU strings `Устройство`, `Подключено`, `Не подключено`,
    `Отключить`, `Подключить`, `Забыть`, `Сопряжённые` (plus existing
    scan/audio strings).
  - Verification (emulator, PASS): new `tools/test_bt_pair.py` (HLE SSP
    headset) — scan -> audio headset found -> Connect/pair -> NV slot
    persisted (`bt0w0..bt0w11`, `0x44332211`) -> Device submenu logs MAC
    `11:22:33:44:55:66` and shows state -> Disconnect sends HCI `0x0406` ->
    Forget logs slot 0 and erases NV keys.  Also `test_bt_scan.py`,
    `test_bt_ui.py`, `test_mp3.py --tools-first` PASS; no
    HardFault/HANG/errors.
  - Preview: `assets/previews/stages/bt-pair-stage4.png`.  Artifact
    `build-bt-pair1/dump.bin` (no-touch base, 2 097 152 B) sha256
    `9261faaf6a4664de407616d8fcb9bffc5bbf349deeecd7e5ccc76eb68387898b`,
    FIRM crc16 `0x74c5`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 499 372 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0590-bt-pair1.stdout` / `.log`.  Hardware
    verification pending.

## 0.58.1 — 2026-12-26

- **Bluetooth scan fixes — block Turn Off during scan and drop TV/video
  class (emulator PASS, awaiting hardware flash):**
  - `src/bt_ui.c`: while an inquiry is active, both `Scan` and `Turn Off`
    are visually disabled/muted; `enable_cb` ignores activation during
    scanning, so Play/Pause on `Turn Off` cannot disable Bluetooth until
    Inquiry Complete.  After scan both buttons re-enable.
  - `src/bt_driver.c`: removed minor class `0x0F` (video display with
    loudspeaker) from the audio-output whitelist — TVs are no longer shown
    in the scan list.  Accepted minors remain wearable headset `0x01`,
    hands-free `0x02`, loudspeaker `0x05`, headphones `0x06`, portable
    audio `0x07`, car audio `0x08`, hi-fi audio `0x0A`.
  - `tools/test_bt_scan.py`: adds Phone + TV (`CoD 0x24043C`, minor 0x0F)
    EIR results and checks both are filtered; moves focus to Turn Off
    during scanning and verifies no toggle callback occurs.  All other
    scan/blocking/audio-device checks PASS.  `test_bt_ui.py` PASS.
  - Artifact `build-bt-afilter2/dump.bin` (no-touch base, 2 097 152 B)
    sha256 `6e8ff8465975f514535191b59658221838ec5af6fadacb5466fecf82d9de9185`,
    FIRM crc16 `0x5f4b`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 496 796 B, boot stub 448 B.  Not yet flashed.
  - Preview updated: `assets/previews/stages/bt-scan-stage3.png`.

## 0.58.0 — 2026-12-26

- **Bluetooth scan filter — show only audio-output devices (emulator
  PASS, awaiting hardware flash):**
  - `src/bt_driver.c`: parse Class of Device in both Inquiry Result
    (`0x02`, 3 bytes at record +8..+10) and Extended Inquiry Result
    (`0x2F`, bytes at parameter +9..+11) and accept only Audio/Video
    major class (`major == 4`) with audio-output minor classes:
    `0x01` wearable headset, `0x02` hands-free, `0x05` loudspeaker,
    `0x06` headphones, `0x07` portable audio, `0x08` car audio,
    `0x0A` hi-fi audio, `0x0F` video display+loudspeaker.  Non-audio
    phones/computers and input-only microphones are dropped before they
    enter the Found list; EIR name updates now only modify an already
    accepted device.
  - `tools/test_bt_scan.py`: queues a Phone EIR (`CoD 0x5A020C`) and
    checks found count stays 0; then queues an audio headset EIR
    (`CoD 0x240404`, `JBL TUNE590BT Long Name`) and checks it is added
    and displayed.  All scan/button-blocking checks still PASS.
  - Artifact `build-bt-afilter/dump.bin` (no-touch base, 2 097 152 B)
    sha256 `8f037469b4f39eb53ec8d3899608191b7fb634c1cb980faadac9b22968131f84`,
    FIRM crc16 `0xf5fd`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 496 796 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0580-bt-afilter.stdout` / `.log`.  Hardware
    verification pending.

## 0.56.1 — 2026-12-26

- **Fix Tools/Player coexistence in the T90026 BT layout (emulator PASS,
  awaiting hardware flash):**
  - Root cause: 0.56.0 served LVGL allocations from the same capped
    FreeRTOS heap (`0x23AA0`) as tasks and decoders.  With the persistent
    Tools screen open, starting MP3 exhausted the heap and logged
    `[OUT] task create failed` (player frozen/HANG); opening Tools after a
    paused player similarly ran out of LVGL heap.  Reproduced in emulator;
    hardware report confirmed Tools/Player conflict independent of BT.
  - `config/lvgl8/lv_conf.h` + `linker_t90026_bt.ld` + `src/app_main.c`:
    restored LVGL8's built-in pool allocator (`LV_MEM_CUSTOM=0`) and moved
    the pool into the previously unused reserved gap
    `0x82D000..0x842000` (`LV_MEM_SIZE=0x15000`) with a linker-validated
    `LVGL_POOL` region between `ROM_STATE` and `AUDIO_BUF`.  FreeRTOS heap
    remains `0x847000..0x86AAA0` (`0x23AA0`), audio DMA stays at
    `0x842000..0x847000`.  Removed `src/lv_mem_custom.c/.h`.
    `src/memory_ui.c` accounts the BT layout regions accordingly.
  - Verification (emulator, PASS): `test_mp3.py --tools-first` (new; Tools
    open first then MP3 plays, 440.6 Hz), `test_deep_sleep.py` (paused audio
    player -> Settings -> Tools -> Deep sleep), `test_bt_ui.py`, `test_mp3.py`
    normal and `--bt-on`, `test_usb_msc.py`, `test_ui_settings.py`,
    `test_settings_bottom.py`, `test_tasks_ui.py`, `test_tools_cpu_sleep.py`,
    `test_memory_ui.py` (heap 18968/146080, pool 37404/86016,
    SRAM 347628/524288).
  - Artifact `build-bt-vendor2/dump.bin` (no-touch base, 2 097 152 B)
    sha256 `e376f58ead67bfd692b8130395d2ce3fe5a374116c410ff4aa2cfd400a47579a`,
    FIRM crc16 `0x3600`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 495 656 B, boot stub 448 B.  Flashed to T90026
    bootloader `301a:2800` on 2026-12-26 with approval: range
    `0xD000:0x1A1000`, 101/101 chunks `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0561-bt-vendor2.stdout` / `.log`.  Hardware
    result (confirmed by user, 2026-12-26): Tools is reachable at any time
    with Bluetooth on or off, no hangs; MP3 plays with Bluetooth off, on,
    and turned off again.

## 0.56.0 — 2026-12-25

- **Bluetooth stage 2 — lazy vendor radio/baseband init + BT task (boot
  remains fully BT-dormant):**
  - Restored the T90026 `BT_STOCK_LAYOUT=1` split layout (auto-enabled for
    `KEYS=t90026`):
    - `linker_t90026_bt.ld`: preserves stock overlay source `0xC39470` and
      vendor tail `0xD7DE00..`; assets at `0xC48A00` (relocated stock data
      table + LVGL pixel maps), XIP at `0xCF8300` (`XIP` main code at
      `0xCFA300`).  New layout: `port_vectors` 512-aligned at `0xD6E800`,
      `.bt_text` at `0xD6E940..0xD70A9C`, `.data` LMA `0xD70A9C..0xD70D28`,
      `.bss` `0x879290..0x87FC4C`, `.bt_ram` `0x807200..0x80C540`,
      `.static_ram` `0x806C00..0x807060`, `.sd_dma_buf` `0x806800`,
      `.audio_buf` `0x842000..0x847000`, FreeRTOS heap
      `0x847000..0x86AAA0` (`0x23AA0`).  Linker assertions cover every
      window and both VTOR tables.
    - `scripts/build_dump_bt.py` + `scripts/linker_ram_boot.ld`: keeps the
      stock 4 KiB RAM block/helpers and overlays only a 448-byte boot stub
      on `0x805200`; relocates the stock data table and all 200 stock
      references.  `scripts/linker_ram_boot.ld`, `src/rom_heap.c`,
      `src/lv_mem_custom.c`, `src/audio_out.c`, `src/sd_card.c`,
      `src/memory_ui.c`, `include/FreeRTOSConfig.h`,
      `config/lvgl8/lv_conf.h` and `tools/gen_images.py` carry the layout
      pieces.  LVGL8 custom allocator is enabled only for
      `BT_STOCK_LAYOUT`; touch/non-BT LVGL8 builds keep their pool.
    - `src/rom_heap.c` installs ROM allocator hooks (`0x1100C/0x11044/
      0x110C0`) and caps the stock `0x9D28` heap to `0x8242A0..0x82C298`;
      its private 0x3800 arena and BT host arrays live in `.bt_ram`.
      Deferred to `bt_driver_init()` (first Turn On), not called at boot.
  - `src/bt_driver.c`: restored full task/service loop.  First Turn On
    lazily calls `bt_driver_init()` (state, queues, ROM heap hooks) then
    `bt_set_enabled(1)` creates the static BT task; the task brings up the
    vendor overlay/RF/baseband/IRQ26 only when enabled and sleeps in
    `portMAX_DELAY` when off.  `s_bt_vectors_ram` is 512-byte aligned
    (`0x808C00`) so the vendor VTOR table also satisfies the SL6801 OR
    erratum; `port_vectors` includes IRQ26 and stays 512-aligned.
  - Boot path still calls no BT code: no init, no ROM heap hook/stock heap
    init, no task, no IRQ26/register access until Turn On.
  - Artifact `build-bt-vendor1/dump.bin` (no-touch base
    `dumps/no_touchscreen_stock2/flash.bin`, 2 097 152 B) sha256
    `74577b98a1f4881614ad5632af04799b55373f4b881a92d3188ab5222a5aa9df`,
    FIRM crc16 `0x02b5`, loadCrc `0x0cf9`, header crc `0x34db`; ASSETS
    668 468 B, XIP 494 120 B, boot stub 448 B.
  - Emulator PASS: `tools/test_bt_ui.py` (boot no BT init/IRQ26/heap;
    first Turn On initializes vendor transport once with IRQ26 fired,
    baseband/RF/RCC/CPLD readbacks, bounded stock heap free 0x7f30; Off
    and second On do not re-init; Back/focus ok), `test_mp3.py` normal and
    new `--bt-on` (BT active while MP3 plays, 439.8 Hz, 76288 frames),
    `test_usb_msc.py`, `test_ui_settings.py`, `test_settings_bottom.py`,
    `emulator/tests/vtor_or_test.py`; LVGL8 touch build compiles.
  - Flashed `build-bt-vendor1/dump.bin` to T90026 bootloader `301a:2800`
    on 2026-12-25 with approval: range `0xD000:0x1A1000`, 101/101 chunks
    `OK` + `VERIFY OK`, 100.0%; logs
    `logs/flash-0560-bt-vendor1.stdout` / `.log`.  Hardware
    result: with BT off MP3 plays; Bluetooth Turn On/Off works; exiting
    Settings and opening Tools/Player hangs because Tools and Player
    exhaust the shared LVGL/FreeRTOS heap (fixed in 0.56.1).
    `src/lv_mem_custom.c/.h` and custom heap allocator below were removed
    in 0.56.1.

## 0.54.0 — 2026-12-25

- **Stage 1 restarted from known-good 0.51.6 — Bluetooth functions
  integrated but completely dormant (no BT startup, task or UI):**
  - Rolled the firmware tree back to `c6711ff` (known-good 0.51.6; MP3 and
    USB MSC proven on the T90026 player).  The abandoned 0.52.x/0.53.x
    integration state and docs were saved under `logs/rollback_0527/`
    (`working_tree.patch`, `untracked.tar`, `PLAN.md`, `CHANGELOG.md`).
  - Added `src/bt_driver.c` and `include/bt_driver.h` with the Bluetooth
    driver API/functions compiled into the working image, but with no
    Settings/UI entry, no icons, no `app_main` hooks, no boot-time init
    call, no heap allocation at boot, and no BT task creation or task loop
    (`bt_driver_task`/`bt_ensure_task` removed; `bt_wake_task` is a no-op;
    `bt_driver_init()` exists as an API function but has no caller).
  - `Makefile` + `linker.ld`: `bt_driver.c` is built with
    `-fkeep-static-functions` and the linker `KEEP`s `.text.bt_*`, retaining
    all 88 BT functions in XIP (XIP 1 150 460 B).  Explicit linker mapping
    assertions cover XIP text bounds, `.sram_heap`, `.sram_top`, `.data`,
    `.bss`/`_ebss <= 0x00880000`, and `.firm_pad`; all pass.  BT static
    `.bss` adds 600 B (`_ebss=0x0087FC44`, inside the app RAM window); the
    existing FreeRTOS heap, LVGL pool, audio buffers, SD and USB code/layout
    are unchanged.
  - Register-write audit of `bt_driver.c` (dormant paths): shared config
    writes are read-modify-write (`0x008041E4 |= bit`, `0x40020030 |= 0x10`,
    `0x40010000 &= ~0x04000000`); direct writes target W1C acknowledge bits
    (`0x40020018` values 1/2/4/0x400/0x1000, NVIC clear-pending
    `0xE000E280`), the dedicated IRQ26 priority byte `0xE000E41A`, or full
    VTOR pointer updates.  Vendor RAM markers/queues (`0x81A094`, `0x81E788`,
    `0x8041E4`, etc.) are only touched by dormant init/IRQ functions.
  - Verification (`build-bt-funcs/dump.bin` sha256
    `b0fb4ec38c81aaba7f12bd0ba22fe46d8fdc55e2bc19be22b0cc70ed03f9aaf0`,
    FIRM crc16 `0x7132`, loadCrc `0x3eb6`, XIP 1 150 460 B, RAM block
    3904 B): `test_mp3.py` PASS (74496 frames, ~440.1 Hz, no HardFault),
    `test_usb_msc.py` PASS.  Flashed in `301a:2800` (25.12.2026) with
    approval: `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`; logs
    `logs/flash-usb-bt-funcs-t90026.stdout` / `.log`.  Hardware
    result: MP3 freezes again even though no BT function is called.  The
    cause is layout: adding `bt_driver.o` in the middle of `APP_SRCS` shifted
    active `.xip_text` by +0x2094 (`_sdata_lma` 0xD25F18→0xD27FAC), inserted
    BT `.bss` at the front of app `.bss` (+0x600, `_ebss` 0x87F9EC→0x87FC44),
    and pulled `nv_erase` (+0x88) into `.xip_text`.  The pure known-good
    `build-kg-0516/dump.bin` was reflashed for hardware verification
    (`0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`; logs
    `logs/flash-usb-kg0516-verify.*`).

## 0.54.2 — 2026-12-25

- **SL6801 VTOR OR erratum fixed in the port layout (emulator PASS,
  T90026 hardware MP3 verified):**
  - Root cause of the 0.54.0 MP3 `0:00` freeze found by isolated hardware
    experiments: SL6801 computes exception vector addresses as
    `VTOR | (4 * exception)` (bitwise OR) instead of `VTOR + 4 * exception`.
    With `port_vectors` at `0xC11380` (bit 8 set), DMA2 IRQ62 offset
    `0x138` aliases onto the PendSV slot `0x38`; UI/SysTick work (system
    offsets < 0x80 have no overlapping bits), then pressing Play enables
    IRQ62 and the CPU dispatches to `PendSV_Handler`, freezing at `0:00`.
    Known-good `0xC0F480` has bit 8 clear, so IRQ62 works by accident
    (bit 7 is set, so IRQ16..47 would alias — relevant for future BT IRQ26).
  - Evidence: moving the same table among `0xD31380`, `0xD30180` hangs,
    `0xD30C80` works; zeroing only SysTick slot at `0xD30180` prevents
    boot (VTOR write is accepted); all external slots -> DMA2 still hangs;
    trampoline in both slots 14 and 78 dispatching on `IPSR` makes MP3 work
    (IRQ62 fetches slot 14).
  - `linker.ld` + `Makefile`: `port_vectors` removed from active
    `.xip_text` into a new 512-byte aligned `.xip_port_vectors` section at
    `0xD28400`; the old `0xC0F480` slot remains zero padding so every active
    code/rodata/data/`.bss` address stays byte-identical to 0.51.6.
    Linker assertions enforce 512-byte alignment and section disjointness
    from `.bt_text`; `xip.bin` includes `.xip_port_vectors` (now
    1 151 248 bytes).
  - Emulator `0.82.3` models `v7m-vtor-or` on `smartlink-sl6801`; new
    regression `emulator/tests/vtor_or_test.py` PASS; `test_mp3.py` on
    `build-vtor-fix/dump.bin` and `test_usb_msc.py` PASS.  Flashed
    `build-vtor-fix/dump.bin` in `301a:2800` with approval:
    `0xD000:0x1A1000`, 101/101 `OK + VERIFY OK`; log
    `logs/flash-0542-vtor-fix.stdout`.  Hardware result: MP3
    starts and plays (confirmed by user).

## 0.55.0 — 2026-12-25

- **Bluetooth UI stage 1 — Settings → Bluetooth on/off (lazy init only
  from the UI):**
  - Added `src/bt_ui.c` + `include/bt_ui.h` with `Bluetooth: Off/On`
    header, `Turn On`/`Turn Off` button, Back and focus restore; RU labels
    via `i18n.c`.  `settings_ui.c` places the Bluetooth button as the
    **first Settings row with no section caption** (per user request).
  - First `Turn On` calls `bt_driver_init()` only when
    `bt_is_initialized()` is false, then `bt_set_enabled(1)`; `Turn Off`
    and repeated toggles do not re-init.  The boot path calls no BT code
    and allocates no BT heap: no BT init/task/register access at boot.
  - `app_main.c` routes menu Back and `bt_ui_sync()`; `linker.ld` moves
    `.bt_text` to `0xD28600` after the 512-byte aligned
    `.xip_port_vectors` (`0xD28400`) and places `.bt_bss` dynamically
    after the app `.bss`; active `.xip_text` 0x117138, `.data` LMA
    0xD26568..0xD267E8 (all below 0xD28400).
  - Artifact `build-bt-ui1/dump.bin` sha256
    `1e6ce1e24829cf7fc617e602a1bcf03999077470c687302614b9df1e4b7c70e2`,
    FIRM crc16 `0xa6bb`, loadCrc `0x9c41`, XIP 1 159 732 B.
  - Emulator PASS: new `tools/test_bt_ui.py`; also `test_mp3.py`,
    `test_usb_msc.py`, `test_ui_settings.py`, `test_settings_bottom.py`.
    Preview: `assets/previews/stages/bt-ui-stage1.png`.
  - Flashed `build-bt-ui1/dump.bin` in `301a:2800` with approval:
    `0xD000:0x1A1000`, 101/101 `OK + VERIFY OK`; log
    `logs/flash-0550-bt-ui1.stdout`.  Hardware result: Settings →
    Bluetooth (first row, no caption), Turn On/Turn Off and MP3 playback
    both with Bluetooth off and on work without hanging.  Vendor radio/
    baseband init and BT task remain for the next stage.

## 0.54.1 — 2026-12-25

- **Bluetooth functions-only baseline with active layout byte-identical to
  known-good 0.51.6 (emulator PASS, awaiting hardware check):**
  - `Makefile` + `linker.ld`: `bt_driver.c` moved to the end of `APP_SRCS`,
    excluded from active `.xip_text`/`.data`/`.bss`; dormant BT code/rodata
    goes to `.bt_text` at fixed `0x00D26200` (after known-good `.data` LMA
    `0xD25F18..0xD26197`), BT `.bss` to `.bt_bss` at
    `0x0087FA00..0x0087FC57`.  Active `.xip_text` size `0x116AE8`, `.data`
    LMA `0xD25F18`, `.bss` size `0x676C`, `_ebss=0x87F9EC` and every active
    symbol address match 0.51.6 exactly.  `nv_erase` (referenced only by
    dormant BT) is placed in `.bt_dep.nv_erase` so it cannot shift active
    text.  Active XIP prefix differs from 0.51.6 in only 10 bytes: version
    string `0.54.1` and two LVGL keyboard string pointers merged with the
    version-string suffix.  BT `.bt_bss` is outside the `xip_main` zero loop
    and no BT function is called.
  - Linker assertions now also cover `.bt_bss` bounds/disjointness from
    `_ebss`, in addition to `.bt_text`, `.data`, `.bss`, `.sram_heap`,
    `.sram_top` and `.firm_pad`.
  - `build-bt-funcs-iso/dump.bin` sha256
    `873e3da138136afc0f3bb5c0cde93e0be37e6544fbfd078b228fa2bb16076d54`,
    FIRM crc16 `0x6f92`, loadCrc `0x1e25`, XIP 1 150 472 B.  Emulator
    `test_mp3.py` and `test_usb_msc.py` PASS.  Known-good 0.51.6 was
    verified on hardware (MP3 works).  Flashed 0.54.1 in `301a:2800` with
    approval: `0xD000:0x1A1000`, 101/101 `OK` + `VERIFY OK`; logs
    `logs/flash-usb-bt-funcs-iso-t90026.stdout` / `.log`.
    Hardware result: MP3 playback works again (same as 0.51.6), confirming
    that 0.54.0's failure came from the shifted active code/.data/.bss
    layout, not from the dormant BT code itself.

## 0.51.6 — 2026-12-22

- **RU label:** the Tools **Update firmware** button is now `Обновить`
  (was `Обновить прошивку`); English remains `Update firmware`. No other
  UI/layout changes.
- **Bluetooth barebone test (stock reference / emulator):** new
  `emulator/tests/bt_barebone_test.py` exercises six scenarios through the
  stock T90026 key-only UI over the BT HLE bridge and virtual headset:
  enable + device scan, pairing, connection + auto-reconnect (incoming
  headset page and `bt_open(2)` BT re-enable), AVRCP Pause/Play/Next/Prev,
  A2DP RTP/SBC audio output, and headphone-loss/speaker fallback.  The
  virtual headset now handles `HCI Disconnect 0x0406`, link-key
  request/reply, authentication/encryption on an incoming page, and exposes
  `queue_event`/`disconnect`/`page_host` in `emulator/tests/bt_headset.py`.
  Results: stages 1–5 verified; two stock gaps recorded — incoming page
  restores ACL/auth but stock does not auto-open A2DP (only BT re-enable
  does), and link loss stops playback at IDLE instead of switching to the
  speaker (manual Play uses the speaker path).  Preview:
  `assets/previews/stages/bt-barebone.png`; trace:
  `assets/previews/stages/bt-barebone-trace.json`.
- **Barebone Bluetooth test firmware:** new `stock_plugin/bt_barebone_nt.c`
  and `scripts/build_bt_barebone.sh` build a separate stock-hooked T90026
  test image (`build/bt-barebone/dump-bt-barebone.bin`) with its own
  screen and six stages: enable + multi-device inquiry list showing MAC
  and EIR name per device with `>` cursor (`UP/DOWN` select), pair,
  link-loss/incoming-page auto-reconnect,
  AVRCP controls, A2DP RTP/SBC output, and automatic speaker fallback
  (`SPKPLAY`).  The screen uses the pixel X11 Fixed 5x7 test font
  (`include/font5x7_pixel.h`; the ugly DejaVu 6x8 font `font6x8.h` is
  forbidden for test screens by AGENTS.md).  Fixed the
  `FONT5X7_PIXEL_H` header guard collision in `font5x7_pixel.h`.
  `s_target_mac[6]` is the target MAC slot (zeros =
  wildcard/manual selection; fill with the headphones' BD_ADDR and the
  matching inquiry entry is auto-selected).  A connected headset now
  opens a `CONNECTED DEVICE` menu (MAC+name, `AVRCP TEST`, `AUDIO OUTPUT`,
  `RECONNECT TEST`, `LOSS->SPEAKER`, `UNPAIR + SCAN`), including after
  restart/reconnect while scanning; UNPAIR disconnects/unpairs and returns
  to Stage 1 inquiry.  Fixed hardware resets when BT was connected/AVRCP
  started: payload `.bss` moved out of stock CPU1 region
  `0x876000..0x87FFFF` into `0x86B700..0x86EFxx`; inquiry retry 6 s;
  restart waits 1200 ms between BT close/open.  New
  `emulator/tests/bt_barebone_firmware_test.py` validates all six stages
  plus menu/unpair in QEMU; PASS.  Preview:
  `assets/previews/stages/bt-barebone-fw.png`; trace:
  `assets/previews/stages/bt-barebone-fw-trace.json`.  Image sha256
  `27dc64866bd70ba84d0478b1ab3bb3a9a31dfe539b395c554f9096dbbd4b25d4`.
  Hardware reset fix: drain the stock ViewTask mailbox
  (`0x80D81E`/`0x80DA06`) every loop, use a private stack at `0x870000`,
  feed ViewTask + MgrTask watchdog (`TASK_GET(9)`), and treat paired
  state > 0 as connected for the menu.  Flashed to T90026 in bootloader
  `301a:2800` on 2026-12-22: ranges `0xD000:0x1A1000` and
  `0x1A9000:0x1AB000`, all chunks + CRC `VERIFY OK`; target MAC still
  wildcard, select the headset in Stage 1.
- **Verification:** PASS `test_ui_fixes` (0.51.6), `test_updater`. Preview
  for the RU label: `assets/previews/stages/ui-fixes-0516.png`. Builds:
  T90026 XIP 1 142 120 B, FIRM crc16 `0xc41a` (loadCrc `0x1e25`); touch
  XIP 1 147 620 B, crc16 `0x5553` (loadCrc `0x2242`); RAM block 3904 B.
  SD-updater image `build-usb-t90026/firmware.bin` (sha256
  `03c944b67e962e72bb4ed83636491a1f4d200744716572ef333c9b533d5ab808`).
  Not flashed to hardware yet.

## 0.51.5 — 2026-12-22

- **Battery 0 % fixed (real root cause).** The PMU read helper wrongly
  treated `CPLD+0x110 & 0xF000` as a read error and returned 0. Stock RAM
  helper `0x804F90` never checks that register on reads (only the write
  helper `0x804F28` checks it); a sticky status bit made
  `pmu_read(0x2E)` return 0 -> 2800 mV -> 0 %, which also blocked the
  updater preflight (<30 %). `pmu_read` now returns `+0x10C` exactly like
  stock, and the busy poll has no timeout (also like stock). The
  interrupt-masked PMU transactions remain.
- **Settings / labels.** `DEBUG` section renamed to **SYSTEM** / RU
  `Система`; the description text under the Tools button is removed;
  **Reboot bootloader** renamed to **Bootloader** / RU `Бутлоадер`.
- **Bootloader reset fixed.** The old button only wrote SYSRESETREQ; on
  hardware that did not reset the board (frozen frame, no USB bootloader).
  After setting PMU[0x23]|=0xC0 and PMU[0x00]|=1 it now requests the stock
  reset `PMU[0x20] |= 0x80` (`0x80CF9E`), keeping SYSRESETREQ as emulator
  fallback. Emulator still enters `boot--->update from pc` flag 7.
- **Deep sleep.** Tools `Sleep` renamed **Deep sleep** / RU `Глубокий сон`.
  It now stops playback itself via new `player_stop()` (saves position to
  last.pos/last.global, closes decoder/audio output and clears the loaded
  session) before the RAM clock-down/WFE and short-POWER wake; the old
  "Stop playback first" refusal is gone.
- **Memory screen.** New button **Memory** / RU `Память` directly below
  Tasks opens a status screen showing RTOS heap used/total + free, LVGL
  pool used/total + free, overall 512 KiB SRAM used/free (static + heap
  + pool + fixed reserved regions) and SD card total/free MiB
  (`f_getfree`, cached on open), refreshed once per second.
- **CPU divider.** `rcc_cpu_divider_set()` now waits for the divider
  busy/ack bit31 to clear after the write, matching ROM `clk_set_div`
  `0x2E2C`; `/1` = 384 MHz remains selectable but its real speed is still
  unconfirmed on hardware (stock only uses `/2`..`/12`).
- **Verification.** PASS: `test_ui_fixes` (0.51.5), `test_tools_cpu_sleep`,
  `test_tasks_ui`, new `test_memory_ui`, new `test_deep_sleep`,
  `test_settings_bottom`, `test_updater`, `test_memory_map`.
  Preview: `assets/previews/stages/ui-fixes-0515.png`. Builds: T90026 XIP
  1 142 140 B, FIRM crc16 `0x5406` (loadCrc `0x4a72`); touch XIP
  1 147 640 B, crc16 `0xdaf9` (loadCrc `0x7615`); RAM block 3904 B.
  SD-updater image `build-usb-t90026/firmware.bin` (sha256
  `47a461ceadc0e4a3e5a682b15d3b3948cb709e98d1cd52afbf6488a8a06589e8`).
- **Flashed T90026.** Bootloader `301a:2800`, range `0xD000:0x1A1000`,
  1 654 784 B, 101 × 4 KiB chunks, all `VERIFY OK`; logs
  `logs/flash-usb-0515-t90026.stdout` / `.log` (and earlier
  0.51.4 flash in `flash-usb-0514-t90026.*`). Device remains in
  PC-update mode until USB reconnect/power cycle. Hardware checks still
  needed: battery percentage (PMU read fix), Bootloader reset entering
  `301a:2800`, Deep sleep stopping playback/waking, Memory values and
  CPU `/1` actual speed.

## 0.51.4 — 2026-12-22

- **Tools / Buttons mapping wording and order (corrections 1–4).** The
  Tools section is titled **Buttons mapping** / RU `Разметка кнопок` with a
  **Calibrate** / RU `Настроить` action button; the old separate
  `Default mapping` / `Custom mapping` status note above it was removed, so
  there is only one section header. The button-setup screen title remains
  simply **Buttons** / `Кнопки`. Touchscreen and Buttons mapping now sit
  above CPU: Tools order is RTOS (`Tasks`), Touchscreen (`Auto detect`,
  `Calibrate`, `Reset`), Buttons mapping (`Calibrate`), CPU divider,
  `Sleep`, Firmware (`Update firmware`, `Reboot bootloader`). RU
  `Auto detect` is now `Автоопределение` (buffer enlarged to fit), and the
  `CPU` term is no longer translated to `ЦП`.
- **Battery 00 % explanation.** The 0.51.2 image had a PMU bridge race: the
  Keys scanner task (`pmu_read(0x31)`) and MainTask battery sampling
  (`pmu_read(0x2E)`/`0x47`) could interleave command/start/data reads on the
  shared CPLD bridge, returning code 0 (2800 mV -> 0 %). 0.51.3/0.51.4 mask
  interrupts around every PMU transaction; the battery hardware is not
  faulty. Verify on hardware after the final flash.
- **Verification:** `test_ui_fixes` (0.51.4), `test_tools_cpu_sleep`,
  `test_tasks_ui`, `test_updater`, `test_memory_map` PASS. Preview:
  `assets/previews/stages/ui-fixes-0514.png`. Builds: T90026 XIP
  1 138 868 B, FIRM crc16 `0xc1de` (loadCrc `0x7410`); touch XIP
  1 144 368 B, crc16 `0xc0d9` (loadCrc `0xed82`); RAM block 3904 B.
  SD-updater image `build-usb-t90026/firmware.bin` (sha256
  `58a76b0fe57f7ecb6c013d9fb641202807808d7b6516e32052f03edf23147de2`).
- **Flashed T90026 (bootloader 301a:2800).** Wrote table+FIRM range
  `0xD000:0x1A1000` (1 654 784 B, 101 × 4 KiB chunks) via
  `smartlink_flash/flash_ranges.py --verify`, all chunks `VERIFY OK`;
  logs `logs/flash-usb-0514-t90026.stdout` /
  `.log` (earlier preliminary 0.51.3 flash logs are
  `logs/flash-usb-0513-t90026.*`). Bootloader/TONE/PSMP were
  preserved; device remains in PC-update mode until USB reconnect/power
  cycle. Hardware checks still pending for PMU battery, updater table
  verify, manual Sleep wake, CPU `/1`, and Reboot bootloader.

## 0.51.3 — 2026-12-22

- **Settings reordered and renamed (items 5–15).** `Default buttons` is now
  `Buttons mapping` / RU `Разметка кнопок`; Touchscreen controls and Buttons
  mapping moved from Settings to TOOLS. Settings order is now Brightness,
  Volume, Idle low brightness, Idle power off, Sleep, Clock, Default mode,
  Sort, Language, Theme, RGB/BGR, Scroll speed, Scroll delay, Background,
  Debug → Tools, Power → Shutdown, Version. Left/Right adjusts the focused
  Brightness/Volume control in place. Defaults: idle low brightness 30 s and
  idle power off 5 min, both enabled. Idle low brightness dims to **10 %**
  (not 0 %), and idle power off works even when idle low brightness is Off.
- **TOOLS additions.** CPU divider `-`/`+` (`/16`..`/1`, logs
  `[RCC] CPU divider /n = N MHz`; `/1` = 384 MHz is still an untested
  hardware experiment), manual **Sleep** (RAM-resident clock-down, core/aux
  PLL off, CPU/AHB/NOR on 24 MHz OSC, WFE, 512-byte-aligned RAM vector table;
  PMU IRQ3 short POWER press wakes and restores RCC/NVIC/VTOR/SysTick/panel/
  codec/backlight/UI; refuses while
  a decoder/track is open), Touchscreen mode/Calibrate/Reset, Buttons
  mapping, and **Reboot bootloader** (same 5 s two-press confirmation as the
  updater; sets PMU[0x23] bits7:6 and PMU[0x00] bit0 then resets; emulator
  bootloader enters `boot--->update from pc`).
- **Browser top bar.** Removed the old right-button spacer; the folder title
  viewport is 100 px (full remaining width after the 20 px back button) and
  keeps the slow pass / ~2 s hold / quick return auto-scroll.
- **Updater and PMU.** `flash_nor_read()` now uses the controller DMA
  fast-read command (`0x84E6BDEB`) and `nor_cmd_end()` writes command 0,
  fixing table verify after the XIP/table sector was read earlier. Done and
  Failed screens now wait for a fresh POWER key press and reset the SoC;
  `test_updater` verifies the updated firmware boots after that restart.
  PMU bridge transactions mask interrupts so the Keys and Main tasks cannot
  interleave commands (root cause of transient `00%` battery).
- **Verification (emulator, final builds).** PASS: `test_ui_fixes` (0.51.3),
  `test_tools_cpu_sleep` (new: CPU divider, manual Sleep wake/restore,
  touch controls in Tools, bootloader reboot decision), `test_tasks_ui`,
  `test_ui_settings`, `test_scroll_speed`, `test_reset_sleep`,
  `test_persistence`, `test_settings_bottom`, `test_browser_title`,
  `test_updater` (incl. POWER restart), `test_idle_brightness` (10 % dim and
  idle power off with/without brightness), `test_memory_map` (both builds).
  Preview: `assets/previews/stages/ui-fixes-0513.png`. Builds: T90026 XIP
  1 139 132 B, FIRM crc16 `0xe9cd` (loadCrc `0xd720`); touch XIP
  1 144 632 B, crc16 `0x8beb` (loadCrc `0x6e5c`); RAM block 3904 B.
  SD-updater image `build-usb-t90026/firmware.bin` (sha256
  `3c3f738125ddac63bc42be811f63c5f2d2f11959349ed7d3cea6cf66e72cb2f0`);
  not flashed to hardware.
- **Hardware validation pending:** PMU battery concurrency fix, NOR table
  verify via DMA fast-read, manual Sleep enter/wake/restore, CPU divider
  `/1` >192 MHz, and Reboot bootloader flag behavior on the real
  bootloader. No hardware flashing without approval.

## 0.51.2 — 2026-12-22

- **TOOLS CPU1 controls removed.** CPU1 verification is complete (it
  works, stays gated off at boot, and the memory-map tests keep covering
  its region), so the CPU1 caption and `CPU1 test` / `CPU1 task` /
  `CPU1 off` buttons are gone. TOOLS now contains only RTOS → Tasks and
  Firmware → Update firmware (3 focus stops with Back); the Settings
  DEBUG note reads `Tasks and firmware update`. Removed the obsolete
  `test_cpu1_task.py` / `test_cpu1_off.py`; updated focus expectations in
  `test_tasks_ui.py`, `test_updater.py`, `test_ui_fixes.py`.
- **Research: stock sleep and CPU clock ceiling.** Stock has the 60 s
  screen-off idle path (backlight 0, `sleep_stimer`), then when media is
  idle a state-4 deep sleep: LCD sleep-in, BT close, PMU sleep handshake,
  core/aux PLL off, CPU/AHB/NOR switched to 24 MHz OSC, peripheral clocks
  gated, SysTick off and WFI; wake restores clocks/LCD. No RTC/retention
  hibernate mode or wake timer exists; final poweroff cuts rails. The
  port currently implements only the partial 60 s idle point (CPU /12 =
  32 MHz + codec clock gate) and still keeps XIP/watchdog running.
  Register-wise the CPU divider field supports /1 (384 MHz from the
  existing 384 MHz core PLL) and the ROM PLL search allows higher N, but
  no SL6801 datasheet or max-frequency spec is available; stock only uses
  /2../12 DVFS points and /2 (192 MHz), so >192 MHz is an untested
  hardware experiment (risk to core voltage, thermal, flash timing).
- **Verification:** `test_memory_map` (both builds), `test_ui_fixes`
  (0.51.2), `test_tasks_ui`, `test_updater` PASS (low-battery guard still
  works, 3 TOOLS focus stops). Preview:
  `assets/previews/stages/ui-fixes-0512.png`. Builds: T90026 XIP
  1 136 364 B, FIRM crc16 `0xf1b0` (loadCrc `0x19a0`); touch XIP
  1 142 120 B, crc16 `0xa142` (loadCrc `0x6fe4`); RAM block 3904 B.
  Ready for SD updater as `build-usb-t90026/firmware.bin` (sha256
  `4a2f70f0f516079d1b1468985bd635cfd299c1c47b3c64dd539c0510475216ce`);
  not flashed to hardware.

## 0.51.1 — 2026-12-22

- **USB card-reader speed restored to the full-speed ceiling.** The bulk
  path now caches the selected endpoint `INDEX` (`usb_write_index()` skips
  redundant writes), runs a tight EP1-only `usb_msc_bulk_tick()` pump
  during BOT data phases (TXCSR/RXCSR/FIFO only, no EP0/INTRUSB/FRAME
  reads per poll), and calls the full `usb_msc_tick()` once per tick for
  control, detach and watchdog handling. A short register-poll pad keeps
  the loop from saturating the emulated CPU budget without adding wire
  delay. Verified: `test_usb_eject.py` 64 KiB `READ(10)` 0.07 s ≈ 960
  KiB/s (threshold tightened to < 0.085 s); `test_usb_msc.py`,
  `test_usb_play_after.py` PASS.
- **Browser top-bar long folder titles scroll.** The persistent top bar
  now uses a 76 px horizontal title viewport with a natural-width label
  and the same slow pass / ~2 s hold / quick return timer as the player
  title and focused browser rows (`Scroll speed`/`Scroll delay` apply;
  finger drag suspends it). It resets and restarts when entering a long
  folder from the browser and when coming from the player sheet
  Files/Tracks shortcut. New `tools/test_browser_title.py` PASS covers
  both paths (right-edge hold, return to start, second pass).
- **Updater refuses low battery (<30 %).** `updater_preflight()` resamples
  the gauge and rejects below 30 %, leaving the Tools screen with the same
  status note used for the confirmation (`Low battery (<30%)`,
  `[TOOLS] update preflight: battery N% < 30%`). The preflight now runs on
  the confirmation press too, so a battery drop or removed image during
  the 5 s window cannot enter the updater. `test_updater.py` PASS
  (flash unchanged, note visible, no handoff).
- **Fast volume taps no longer miss on the playing player.** Hardware keys
  are scanned by a dedicated 10 ms FreeRTOS `Keys` task (priority
  `idle+3`) that queues debounced events; `keys_tick()` drains them on
  MainTask so LVGL callbacks stay in UI context. Press debounce now matches
  its documented two consecutive samples (it previously required three),
  and the scanner phase is offset 3 ms from the tick boundary so the
  emulator hang detector no longer samples the GPIO settle loop as a stuck
  PC. New `tools/test_fast_keys.py` PASS: 10/10 fast taps on main, playing
  player (volume+ and volume-), and paused player; `test_key_repeat.py`,
  `test_seek.py`, `test_player_hold.py`, `test_ui_fixes.py`,
  `test_tasks_ui.py` PASS.
- **TOOLS dump section removed.** Memory dumps are no longer needed and
  CPU1 sees the same ROM/flash windows as CPU0, so TOOLS now contains only
  RTOS → Tasks, CPU1 → CPU1 test / CPU1 task / CPU1 off, Firmware → Update
  firmware (6 focus stops incl. Back). The Settings DEBUG note says
  `Tasks and CPU1 controls`; obsolete `test_cpu1_dump.py` removed and
  focus expectations updated in `test_updater.py`, `test_tasks_ui.py`,
  `test_cpu1_task.py`, `test_cpu1_off.py`, `test_ui_fixes.py`.
- **Tests/docs/preview:** `test_memory_map` (both builds),
  `test_ui_fixes` (0.51.1), `test_idle_brightness` (full 1 min power-off),
  `test_updater`, `test_browser_title`, `test_fast_keys`, `test_tasks_ui`,
  `test_key_repeat`, `test_browser_scroll`, `test_player_nav`,
  `test_usb_eject`, `test_usb_msc`, `test_usb_play_after`,
  `test_cpu1_task`, `test_cpu1_off`, `test_reset_sleep`,
  `test_persistence`, `test_ui_settings`, `test_screen_sleep --skip-deep`,
  `test_summary_play`, `test_speed_playback`, `test_scroll_speed`,
  `test_info`, `test_player_hold`, `test_seek`, `test_track_switch`,
  `test_shutdown` PASS. Preview:
  `assets/previews/stages/ui-fixes-0511.png` (Tools without dumps, low
  battery note, browser long-title scroll from browser and player Files).
  Builds: T90026 XIP 1 138 496 B, FIRM crc16 `0xbc87` (loadCrc `0x19a0`);
  touch XIP 1 144 252 B, crc16 `0x856e` (loadCrc `0x6fe4`); RAM block
  3904 B. Ready for SD updater as `build-usb-t90026/firmware.bin` (sha256
  `9cf4e75d66b55ca2e1c90cf6fd4156541ba5cf72a8a75e58e13d94b1f9ead21f`);
  not flashed to hardware.

## 0.51.0 — 2026-12-22

- **Idle low brightness replaces Screensaver/Timeout.** One Settings row (EN
  `Idle low brightness`, RU «Низкая яркость в простое») cycles Off / 10s / 20s / … /
  60s, so a non-Off value means enabled. The idle timer runs on every
  screen whenever enabled, dims PWM3 to 0% after the timeout, and resets
  (restoring the configured brightness) on every touch sample and key
  action. It no longer navigates to the main screen. Verified:
  `tools/test_idle_brightness.py` PASS — brightness 0% and restore 60% via
  QOM, idle window restart after activity.
- **Idle power off replaces Idle off + Idle time.** One Settings row
  (EN `Idle power off`, RU «Выключение в простое») cycles Off / 1m / 5m /
  10m / … / 60m; a non-Off value means enabled. Its own activity timer is
  used (not LVGL inactive time), every enable/disable/time change resets
  it, and it is armed only after idle low brightness has fired; it then counts
  the configured minutes of continued inactivity and powers off, while any
  touch/key cancels and resets it until the next idle-brightness event.
  `test_idle_brightness.py` PASS: no immediate power-off when enabled, no
  power-off at the brightness timeout, shutdown after the full 1 minute.
- **Sleep timer firing resets to Off and blanks the screen** (if still on):
  `player_tick()` pauses playback, resets the shared Sleep timer/labels for
  both player sheet and Settings, logs `sleep timer: reset Off`, and calls
  `power_toggle_screen()` when the screen is still on.
- **Player sheet: Background removed, Files/Tracks added after Screen off.**
  Sheet order: Screen off, Files (Book) / Tracks (Music), contextual
  Home/Browser/Back, Speed (hidden in Music), Sleep, Info, Settings. The
  Files/Tracks row closes the sheet and calls `browser_open_folder()` with
  the currently playing track's folder; Russian labels «Файлы»/«Треки».
  `tools/test_player_nav.py` PASS for Book and Music folders.
- **Updater table verification hardened.** `Table verify` now waits for the
  NOR write to settle and retries flash readback (explicit expected CRC +
  FIRM record comparison; never compares against the RAM image), then runs
  a final table verify after the final FIRM verify. This addresses the false
  `Table verify` failure where the table had actually been written and the
  next boot loaded the new firmware. `test_updater.py` PASS.
- **Tests/docs/preview:** updated Settings focus expectations and player
  sheet order in existing tests; `test_ui_fixes` (0.51.0), `test_player_nav`,
  `test_idle_brightness`, `test_reset_sleep`, `test_player_hold`,
  `test_persistence`, `test_ui_settings`, `test_screen_sleep --skip-deep`,
  `test_summary_play`, `test_speed_playback`, `test_scroll_speed`,
  `test_player_nav`, `test_updater`, `test_memory_map` PASS. Preview:
  `assets/previews/stages/ui-fixes-0510.png` (Settings EN/RU
  `Idle low brightness`/«Низкая яркость в простое» and `Idle power off`,
  player sheet Book Files, Music Tracks). Builds: T90026 XIP 1 139 488 B,
  FIRM crc16 `0x11c0` (loadCrc `0xd716`); touch XIP 1 145 228 B, crc16
  `0xbc43` (loadCrc `0xa73b`); RAM block 3904 B. Ready for SD updater as
  `build-usb-t90026/firmware.bin` (sha256
  `6547036d9c55089539ee6b5fe37dd9a0257a5ad57f59ae4ad798362634f31ca0`);
  not flashed to hardware yet.

## 0.50.1 — 2026-12-22

- **Fixed clean-boot summary hang with real covers (root cause: heap
  overlapped bootloader/ROM-`printf` RAM state).** On hardware `hle_printf()`
  runs the mask-ROM `printf` through the bootloader backend, which keeps
  its state at `0x0082C7xx..0x0082CAxx` (e.g. the backend pointer at
  `0x0082C8B4`). With the old heap base `0x00824070`, the first clean-boot
  128×128 cover buffer was allocated at `0x008285B0..0x008305B0` and
  overwrote those addresses with pixel data; the next `[COVER]` log then
  jumped through corrupted ROM state and hung. 64×64 (`…0x0082A5B0`) ended
  before the region and worked; after launching the player, heap
  allocations shifted the cover buffer to `0x0083C0D0` (above the region),
  which is why summaries started working after one player launch. The
  emulator masked the bug because `hle_printf` is HLE-stubbed there.
  Fix: RTOS heap now starts at `0x0082D000` (266 240 B, `0x41000`,
  `0x0082D000..0x0086DFFF`, exact 8 KiB MSP window `0x0086E000..0x00870000`)
  and no longer zeroes/uses the bootloader/ROM-printf state. Boot free
  heap is 248 512 B; clean-boot cover buffer is
  `0x00831540..0x00839540` (static + runtime checks added in
  `test_memory_map.py` / `test_summary_extra.py`).
- **CPU1 is gated off by default at boot.** `xip_main()` calls `cpu1_off()`
  before zeroing the heap/starting the scheduler, so a stock context-2
  payload cannot keep running; TOOLS still releases CPU1 explicitly for
  `CPU1 test/task/dump` (all CPU1 tests PASS, including off/restart).
- **Verification:** `test_summary_extra`, `test_summary_play`,
  `test_browser_focus_restore`, `test_info`, `test_ui_fixes`,
  `test_cpu1_off`, `test_cpu1_task`, `test_tasks_ui`, `test_updater`,
  `test_memory_map` PASS; real `01.mp3` clean-boot summary cover decodes
  at `300x266 -> 128x128 (0x00831540..0x00839540)` and plays/pauses/resumes.
  Preview: `assets/previews/stages/ui-fixes-0501.png`. Builds: T90026 XIP
  1 138 808 B, FIRM crc16 `0x25a8` (loadCrc `0x4e62`); touch XIP
  1 144 548 B, crc16 `0x4d83` (loadCrc `0x3e4f`); RAM block 3904 B.
  Ready for the SD-updater test as `build-usb-t90026/firmware.bin`
  (sha256 `ff179bd902ab9ad5301c2e9751f739e696ec7b472b4c93c178c3f2464922a417`);
  not flashed to hardware yet.

## 0.50.0 — 2026-12-22

- **Fixed the real-cover summary crash/hang on clean boot.** TJpgDec skips
  unknown JPEG segments (APP1/Exif, APP13/Photoshop, APP2, COM) by calling
  its input callback with a NULL buffer. `cover_in()` passed that NULL
  pointer to FatFs `f_read()`, which wrote into address 0 on small APP0
  segments and faulted/locked up on large metadata segments (reproduced in
  the emulator with the real 5.5 MB `01.mp3`, 300×266 embedded JPEG with
  9 KB Exif + 18 KB APP13: HardFault after `jd_prepare`). Skip paths now
  advance with `f_lseek()`; the real track boots cleanly to summary,
  decodes `300x266 -> 128x128 (scale 1/2)`, plays/pauses/resumes, and the
  rebuilt summary decodes the cover again. `test_summary_extra` and
  `test_summary_play` now embed large APP1/APP13 metadata so the skip path
  stays covered.
- **Full-width summary cover 128×128.** `SUM_COVER` restored 96→128
  (32 KiB lazy heap buffer, released with the summary); the cover spans
  the entire 128 px screen width flush below the top bar, cropped square
  centrally. PLAY overlays the bottom-right at `-12,-6`, clear of the
  3 px scrollbar. `test_summary_extra` checks full-width/128×128 bbox,
  PLAY overlay and scrollbar clearance; `test_summary_play` checks
  clean-boot summary → PLAY → pause/resume → player Back → rebuilt cover.
- **Browser focus/scroll restore after summary.** `browser_save_focus()`
  stores the focused entry index and list scroll offset whenever a
  summary opens from the browser (Right/long press); `browser_focus_initial()`
  restores the row, sets `s_selected_idx`, and reapplies the saved scroll
  offset on return instead of jumping to the first row. New
  `tools/test_browser_focus_restore.py` PASS: scrolled 12-folder list,
  Folder08 focused, summary opened and Back returns with exact 0-pixel
  screenshot difference and Right reopens the same summary.
- **Firmware updater in TOOLS.** New standalone SRAM updater linked at
  `0x00805C00..0x0081AA00` (20,772 B blob embedded in FIRM) and
  `TOOLS -> Update firmware` (focus stop 11/12, double activation within
  5 s). Accepts full 2 MiB `0:/firmware.bin` (fallback `0:/dump.bin`),
  validates `HLKJ`/header CRC/FIRM table record/loadCrc/FIRM CRC and
  device-partition overlap before any erase, writes only FIRM
  (`0xE000..`) and the FIRM table record (`0xD000..`), preserving
  bootloader `0..0xD000`, `0xD040..0xE000`, TONE and PSMP, then verifies
  FIRM/table readback. Progress UI: `Checking`, `Updating NN%` + bar,
  `Verify`, `Done` (restart required) or `Failed` with reason. New
  `tools/test_updater.py` PASS: valid update updates FIRM+table and
  reboots, bad CRC/missing file rejected with flash byte-for-byte
  unchanged, touch dump rejected by TONE overlap; all 30 emulator tests
  relevant to UI/memory/updater PASS, touch build compiles cleanly.
- **Docs/tests/previews:** updated TOOLS focus-stop expectations
  11→12 in CPU1/UI/tasks tests and version checks to 0.50.0. Preview:
  `assets/previews/stages/ui-fixes-0500.png` (summary with real `01.mp3`
  128×128 cover, browser before/after showing identical focus+scroll,
  TOOLS updater confirm, Checking/Updating/Done/Failed). Builds: T90026
  XIP 1 138 748 B, FIRM crc16 `0xad7e` (loadCrc `0x4e62`); touch XIP
  1 144 496 B, crc16 `0x409e` (loadCrc `0x3e4f`); RAM block 3904 B.
  `test_memory_map` PASS for both (app RAM headroom 2324/2268 B).
  Прошито на T90026: 1 654 784 Б `D000:1A1000`, 101 VERIFY OK
  (логи `logs/flash-usb-0500-t90026.stdout` и `.log`).

## 0.49.13 — 2026-12-22

- **Причина зависаний на железе (плеер по любой кнопке, summary при
  открытии): `.data/.bss` пересекали стоковый резерв SRAM
  `0x00870000..0x00875FFF`.** Новый расклад:
  - heap_4 `0x49F80` (302 976 Б) `0x00824070..0x0086DFEF`, `SP` =
    `0x00870000`, 8 КиБ MSP-окна `0x0086E000..0x0086FFFF` до резерва;
  - draw band 128×16 (4 КиБ) в `0x00876000..0x00876FFF`;
  - CPU1 перенесён в `0x00877000..0x00878FFF` (stub `0x877000`,
    control/4 КиБ буфер `0x877100..0x8781FF`, task stack
    `0x878200..0x878F00`);
  - `.data/.bss` — `0x00879000..0x0087FFFF` (28 КиБ, `_ebss` ≈
    `0x87F7F8`); 32-записная таблица плейлиста (~9 КиБ) вынесена в
    heap; LVGL-пул остаётся максимальным 83.5 КиБ в low-окне (и в
    LVGL8, и в LVGL9 `lv_conf.h`); `summary_release()` сбрасывает
    img-кеш перед освобождением буфера обложки. Добавлены
    `_Static_assert` на кучу/пул/адреса CPU1.
- **RU-локализация единиц/подписей:** Scroll delay `0.2с/0.5с/1.1с`,
  Timeout `15с/30с`, Hold 1s → «Держать 1с», idle/sleep `м` (без
  латинских `s`/`m`); `Touchscreen` → «Сенсорный экран», режим
  `Auto detect` → «Автопоиск», `Buttons` → «Кнопки» (алиас
  `Default buttons` → «Кнопки»); версия в Settings — `Firmware
  version 0.49.13` / «Версия прошивки 0.49.13»; шапки калибровок
  используют `Touchscreen`/`Buttons`. Буферы текста режима сенсора
  увеличены с 8 до 24 Б (иначе в кнопке оставалось «Авт»/«Auto de»);
  строка версии переносится по ширине, дублирующий заголовок «Версия»
  убран.
- **Idle time в Settings:** последовательность `1, 5, 10, 15, … 60`
  минут с переходом `60 → 1 → 5` (вместо `+5` с обёрткой на 60).
- **TOOLS:** повторное открытие очищает прошлую строку статуса
  (`note_update("")`), заголовок показывает `Tools 0.49.13`.
- **Проверки:** новые `test_ui_fixes` (0.49.13, heap free 285 248 Б,
  RU `0.2с`, idle 5→10…60→1→5, touch mode 1/2/0 и полные подписи
  «Вкл/Выкл/Автопоиск», очистка статуса TOOLS после CPU1 test) и
  `test_memory_map` (статическая проверка ELF обеих сборок: все
  SRAM-секции/символы вне `0x870000..0x875FFF`, heap/draw band/CPU1/
  .data+.bss не пересекаются, SP вектора `0x870000`, headroom ≥1 КиБ);
  обновлённые адреса CPU1 в `test_cpu1_task`/`test_cpu1_dump`. Полный
  прогон 28 эмуляторных тестов (включая `test_ui_fixes`) + touch
  boot-smoke и touch long-press summary PASS; `test_memory_map` PASS на
  обеих сборках; после финальной правки подписей/буфера повторно PASS
  `test_ui_fixes`, `test_settings_bottom`, `test_scroll_speed`,
  `test_reset_sleep`, `test_ui_settings`, `test_memory_map`. Превью:
  `assets/previews/stages/ui-fixes-04913.png` (10 панелей: RU единицы/
  Touchscreen/Автопоиск/Кнопки/версия, EN Touchscreen/Auto detect/
  Buttons/Firmware version, TOOLS до/после очистки статуса). Сборки:
  T90026 XIP 1 116 548 Б, FIRM crc16 `0x70b5` (loadCrc `0xe6c1`);
  touch XIP 1 122 296 Б, crc16 `0x7d21` (loadCrc `0x5e33`); RAM block
  3904 Б. Первая попытка прошить промежуточную 0.49.13 (XIP 1 116 532,
  crc16 `0x36f9`) прервалась на 45.5% (`0xC5000`, `LIBUSB_ERROR_IO`);
  после физического replug финальный образ прошит: 1 654 784 Б
  `D000:1A1000`, 101 VERIFY OK (логи
  `logs/flash-usb-04913-final.stdout` и `.log`). Устройство
  осталось в загрузчике `301a:2800` до переподключения/перезагрузки;
  проверки на железе ждут. В `smartlink_flash` добавлен
  `USBDEVFS_RESET` перед sysfs-fallback (commit `237a336`, запушен в
  `feature/flash-timeouts`).

## 0.49.12 — 2026-12-21

- **CPU1: полный дамп памяти глазами второго ядра.** `CPU1 dump` теперь
  снимает не только ROM 368 КиБ и банк 1 МиБ, а весь набор окон через
  `cpu1_read`/общий блок 4 КиБ: `rom_cpu1.bin` (`0x5C000`),
  `flash_cpu1.bin` (2 МиБ XIP), `sram_cpu1.bin` (512 КиБ `0x800000..`),
  `bank_cpu1.bin` (полное 2 МиБ окно `0x400000..0x5FFFFF`),
  `high_cpu1.bin` (2 МиБ alias `0x01000000..0x011FFFFF`) и
  `cpu1_vec.bin`/`cpu1_ram.bin` (вектор/SP/entry уже установленного
  payload). `DUMP ALL` включает тот же полный CPU1-набор. Payload
  копирует перекрывающиеся src/dst назад (иначе дамп SRAM затирал общий
  блок) и работает в busy-poll; `CPU1 bank`/`DUMP ALL` на CPU0 также
  пишут `bank_00400000.bin` 2 МиБ. Новый `test_cpu1_dump`: 7 файлов,
  размеры, nonzero/sum из лога сверены с SD, ROM/flash совпадают с
  эмулятором (кроме HLE-печати/пещеры), high alias == flash, банк
  нулевой кроме scratch, SRAM содержит payload, вектор/SP/entry верные.
- **TOOLS: кнопка `CPU1 off`.** Гасит второе ядро через gate 0
  (`rcc_cpu1_stop()`, `cpu1_off()`): `s_ready=0`, общий блок в idle,
  gate 0 disable; `cpu1_start()` после этого заново ставит payload и
  отпускает ядро. В эмуляторе gate 0 теперь учитывается: при снятии
  gate 0 выпущенный CPU1 паркуется (`halted`, лог `CPU1 gated off`), при
  повторном release будится с вектора `0x30000600`. `test_cpu1_off`
  запускает CPU1 task, гасит кнопкой, проверяет halt в эмуляторе и
  повторный запуск task после off. Фокус-стопов в TOOLS стало 11.
- **Распределение ядер:** звук/кодеки остаются на CPU0: в стоке на
  CPU1/контексте 2 работает `ViewTask`/LVGL, а не декодеры; перенос
  аудио на второе ядро не требуется.
- **Проверки:** все 27 `tools/test_*.py` PASS (включая новые
  `test_cpu1_dump`, `test_cpu1_off`), touch boot-smoke PASS, touch
  long-press summary PASS. Превью: `assets/previews/stages/
  ui-fixes-04912.png` (RU «Выключить» + версия 0.49.12, Tools 0.49.12,
  кнопка CPU1 off). Сборки: T90026 XIP 1 116 136 Б, FIRM crc16
  `0xe0e0` (loadCrc `0x4a44`); touch XIP 1 121 884 Б, crc16 `0x3e46`
  (loadCrc `0xf2b6`); RAM block 3904 Б. Эмулятор: `smartlink_sl6801.c`
  и `0001-smartlink-sl6801.patch` обновлены, QEMU пересобран (0.79.1).
  Прошита T90026: 1 654 784 Б `D000:1A1000`, 101 VERIFY OK (логи
  `logs/flash-usb-04912-t90026.stdout` и `.log`); устройство
  осталось в ROM-загрузчике (`301a:2800`) до переподключения.

## 0.49.11 — 2026-12-21

- **Плеер после USB unmount/eject снова играет.** При выборе `Files`
  прошивка ставила трек на паузу и закрывала декодер (`audio_close()`),
  но после SCSI eject/отключения `player_resume()` выходил из-за
  `!audio_is_open()` — кнопка Play на экране плеера/главном ничего не
  делала. Теперь `player_resume()` при закрытом декодере переоткрывает
  текущий файл (`player_reopen_audio()`), восстанавливает скорость и
  позицию из `last.pos`/отложенного сохранения (Book), запускает
  `audio_start_output()` и продолжает play/pause как обычно; Music
  начинает с 0:00. Новый `test_usb_play_after`: играет трек → USB
  Files → SCSI eject → SD remount → Play переоткрывает декодер и
  выводит audio → пауза/продолжение без повторного reopen. Все 25
  `tools/test_*.py` PASS, touch boot-smoke PASS, touch long-press
  summary PASS. Превью (UI не менялся относительно 0.49.10, обновлена
  версия в заголовке/футере): `assets/previews/stages/ui-fixes-04911.png`.
  Сборки: T90026 XIP 1 115 636 Б, FIRM crc16 `0xd1af` (loadCrc
  `0x4a44`); touch XIP 1 121 384 Б, crc16 `0x38bc` (loadCrc `0xf2b6`);
  RAM block 3904 Б. На железо не прошивалось.

## 0.49.10 — 2026-12-21

- **Settings (RU): Shutdown → «Выключить».** В `i18n.c` строка
  `Shutdown` переведена как `Выключить` (включая возврат подписи после
  отменённого удержания); английская подпись осталась `Shutdown`.
- **Settings: нижний скролл на кнопочном плеере.** При фокусе на
  последнем стопе (Power → Shutdown) `focus.c` прокручивает тело до
  самого низа, поэтому не-кликабельный футер (Version + `Firmware
  0.49.10`, а также примечание под Tools) виден и достижим без тача.
- **TOOLS: версия прошивки в заголовке.** Заголовок экрана показывает
  `Tools 0.49.10` шрифтом `ui_font_10` в пределах 80 px между Back и
  spacer, без обрезки.
- **Проверки:** новые `test_settings_bottom` (фокус до последнего
  стопа, видимый футер) и `test_main_first_frame`, все 24
  `tools/test_*.py` PASS, touch boot-smoke PASS, touch long-press
  summary PASS. Превью: `assets/previews/stages/ui-fixes-04910.png`.
  Сборки: T90026 XIP 1 115 176 Б, FIRM crc16 `0x70b1` (loadCrc
  `0x4a44`); touch XIP 1 120 924 Б, crc16 `0x6a64` (loadCrc `0xf2b6`);
  RAM block 3904 Б. На железо не прошивалось.

## 0.49.9 — 2026-12-21

- **Summary: обложка 96×96.** `SUM_COVER` 64→96 (буфер 18 432 Б из
  RTOS-кучи); центрированный кроп/масштаб и PNG/JPG-декодер прежние.
  `test_summary_extra` проверяет `jpeg -> 96x96`, bbox 96×96 без полос,
  PLAY в правом нижнем углу и прокрутку.
- **Память и устойчивость плеера после summary с обложкой.**
  - RTOS heap увеличен `0x3F000`→`0x45000` (258 048→282 624 Б,
    `ucHeap` `0x00824070`–`0x0088696F`), в `linker.ld`/
    `linker_ram_rodata.ld` и `_Static_assert` оставлен запас ≥8 КиБ
    MSP-стека до `0x0086B470`. После старта свободно 264 896 Б.
  - Стеки: `MainTask` 12→16 КиБ, `AudioOut` 3→6 КиБ (декодер +
    ROM printf); `CoverLoad` 12 КиБ. `LVGL pool` уже занимает всё
    безопасное low-окно 83.5 КиБ (`0x14E00`, до stock BSS `0x1AA44`
    всего 68 Б), поэтому вместо рискованного выхода за него экран
    summary теперь освобождается при уходе: при открытии плеера из
    summary удаляются его виджеты и буфер обложки 96×96, а по Back из
    плеера summary пересобирается заново (сохраняя исходный экран
    возврата). Пик LVGL в сценарии ~44 %, после release снова ~30 %
    (`lv_free` 59 448 Б).
  - Убран принудительный `lv_refr_now()` из `player_pause()`/
    `player_resume()`/`speed_cb` (обновление через обычный
    `lv_timer_handler`, без синхронной перерисовки в обработчике).
  - Новый `test_summary_play`: чистая загрузка → summary с обложкой →
    play → pause → resume → pause → лист плеера → Back → summary снова
    с обложкой 96×96 → Back; `[SUMMARY] released`, heap free растёт,
    ошибок нет.
- **Главный экран: первая отрисовка без лага и заглушек.**
  - Состояние экрана (фокус, release summary, обновление значений)
    обрабатывается до `lv_timer_handler()`, поэтому новая главная
    открывается сразу с рамкой фокуса без кадра без фокуса.
  - При входе на главный экран и после пробуждения вызывается
    `main_screen_refresh_all()`: `battery_poll()`, принудительное
    обновление часов (`clock_refresh_ex(1)`), таймера сна и кнопки
    media; таймер главного экрана 1000→250 мс, первые 4 тика после
    входа ещё раз опрашивают PMU/RTC (защита от стартовых 00:00/100 %
    до готовности датчиков). Новый `test_main_first_frame` сверяет
    цифры часов с локальным временем, скрытие разряда сотен при
    заряде <100 % и наличие рамки фокуса на первом кадре после
    возврата с браузера.
- **Проверки:** все 23 `tools/test_*.py` PASS (включая новые
  `test_summary_play`, `test_main_first_frame` и обновлённый
  `test_summary_extra`), touch boot-smoke PASS, touch long-press
  summary PASS. Превью: `assets/previews/stages/ui-fixes-0499.png`.
  Сборки: T90026 XIP 1 115 008 Б, FIRM crc16 `0x5acf` (loadCrc
  `0x4a44`); touch XIP 1 120 756 Б, crc16 `0xf959` (loadCrc `0xf2b6`);
  RAM block 3904 Б. На железо не прошивалось.

## 0.49.8 — 2026-12-21

- **Главный экран: луна и таймер сна справа от часов.**
  - Строка отсчёта сна перенесена с позиции под часами на `x=24, y=1`
    (сразу справа от 18-пиксельных часов, на той же строке).
  - Исправлен генератор `tools/make_clock.py`: `MOON` был задан символами
    `#`, а рендер проверял только `X`, поэтому `main_clock_moon.png`
    получался полностью прозрачным. Теперь луна рисуется 7×7 серпом и
    видна на главном экране, как на кассете; `test_reset_sleep` проверяет
    пиксели луны и цифр справа от часов и их исчезновение при `Off`.
- **TOOLS: тест запуска задачи на CPU1.**
  - В payload CPU1 добавлено состояние `TASK` (3) / `TASK_DONE` (4) и
    отдельная задача на своём стеке `0x0087F000`: она считает сумму
    1..100 (`0x13ba`), пишет маркер `TASK`, результат и фактический SP,
    возвращается в опрос диспетчера. CPU0-обёртка `cpu1_task_test()`
    проверяет состояние, маркер, результат и диапазон стека.
  - В TOOLS добавлена кнопка `CPU1 task` с результатом в нижней строке
    (`CPU1 task OK n=0x64 s=0x13ba sp=0x87eff8`). Фокус-стопов в TOOLS
    стало 10 (Back + 9 кнопок); обновлены `test_tasks_ui` и новый
    `test_cpu1_task`.
- **Сон при выключенном экране: после 60 с простоя без трека.**
  - Проверено по стоку: короткое нажатие/таймер лишь гасят подсветку
    (PWM3 duty 0), UI получает событие сна; через `sleep_stimer`
    (600×100 мс = 60 с) при простое приложение/медиа не занято, сток
    уходит в глубокий сон: `watch_monitor_deinit`, `watch_sdcard_deinit`,
    затем команда 7 сохраняет RCC/GPIO, гасит периферийные клоки,
    выключает core/aux PLL, переводит CPU/AHB/NOR на 24 МГц OSC, снижает
    PMU-напряжение и исполняет WFI; на пробуждении восстанавливает клоки и
    SysTick. Воспроизведение/открытый MediaTask сток в глубокий сон не
    пускает.
  - В порте после 60 с выключенного экрана без открытого декодера/трека:
    CPU переводится на DVFS `/12` (32 МГц), clock gate/clock id кодека
    (`0x25`/`0x13`) выключаются, состояние инициализации кодека сбрасывается
    (`codec_sleep_enter`). На пробуждении CPU и часы кодека
    восстанавливаются, следующий `audio_open()` заново выполняет полную
    инициализацию кодека — без «тихого» проигрывания после wake.
  - Если трек открыт (играет или на паузе), глубокий сон не включается:
    на экране off плеер продолжает декодировать, после wake пауза/плей
    работают, позиция не сбрасывается. `test_screen_sleep` проверяет оба
    сценария, включая 60-секундный переход и повторный `[CODEC] init`
    после пробуждения.
- **Кассета: условия подписи режима.** `badge_update()` выбирает
  `MUSIC`/`МУЗЫКА` только при `s_mode == SETTINGS_MODE_MUSIC`, иначе
  `BOOK`/`КНИГА`; `FOLDER`/`PLAYLIST` оставались в прошивках до 0.49.7
  (старая логика по `playlist_mode()`), поэтому `FOLDER i/N` на кассете
  означает прошивку до 0.49.7. В 0.49.7+ на кассете также справа видны
  луна с `MM:SS` (при включённом таймере сна) и батарея `NN%`/молния.
- **Проверки:** 17 существующих регрессий T90026, `test_cpu1_task`,
  `test_screen_sleep` (включая 60-с deep sleep), `test_player_transitions`,
  `test_reset_sleep`, `test_tasks_ui` PASS; touch boot-smoke PASS.
  Превью: `assets/previews/stages/ui-fixes-0498.png`. Сборки: T90026 XIP
  1114360 Б, FIRM crc16 `0x4cf9` (loadCrc `0xf365`); touch XIP
  1120108 Б, crc16 `0x1579` (loadCrc `0x38f5`); RAM block
  3904 Б. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
  (`logs/flash-usb-0498-t90026.*`).

## 0.49.7 — 2026-12-21

- **Сводка: обложка 64×64 без чёрных полос и зависания.**
  - `SUM_COVER` уменьшен со 128 до 64 px (буфер 8 КиБ вместо 32 КиБ);
    декодер `cover.c` теперь заполняет квадрат центральным кропом, поэтому
    у неквадратных APIC-обложек больше нет чёрной полосы сверху/снизу.
    Верхний `pad` тела summary убран — обложка вплотную под панелью.
  - `CoverLoad`/5-секундный таймаут сохранены; тест
    `test_summary_extra` проверяет 64×64, центрирование, отсутствие чёрной
    полосы и фокус PLAY на обложке.
- **Скорость: шесть точных ступеней и мгновенный отклик.**
  - `SPEED_STATES=6`: 1.0, 1.25, 1.5, 2.0, 2.25, 2.5x; перегенерированы
    шесть спрайтов скорости (1.0/1.25/1.5/2.0/2.25/2.5) и парсер/запись
    `settings.ini` (`speed=` в десятичном виде; старые 1.5/2.0/2.5 остаются
    точными, 3.0 ограничивается 2.5x).
  - `speed_cb` больше не пишет SD синхронно: значение, спрайт и
    `audio_set_speed()` обновляются сразу, запись `settings.ini` отложена
    до ухода с экрана плеера/выключения экрана/открытия другого трека, так
    что быстрые клики по кнопке не копятся и не задерживают отклик.
- **Переходы треков и удержание Left.**
  - Авто-переход на следующий трек и ручной PREV открывают файл с позиции
    0:00, не восстанавливая его старую `last.pos`; завершённый трек
    сохраняет 0:00.
  - Долгое удержание Left на плеере: после 10 с проигрывания перематывает
    текущий трек в начало; если проиграно меньше 10 с — переключает на
    предыдущий (который стартует с 0:00). Удержание Right по-прежнему
    переключает на следующий.
- **Строка статуса на кассете плеера.**
  - На второй строке кассеты слева выводится режим и позиция файла
    (`BOOK 1/2`, `MUSIC 3/10`; в RU `КНИГА`/`МУЗЫКА`), справа — индикатор
    батареи `NN%`/`100%` с молнией при зарядке и, если включён таймер сна,
    обратный отсчёт `MM:SS` с луной. Добавлены тёмные пиксельные глифы
    `%`, `:`, луны, молнии и кириллицы для режимов; ширина правого блока
    подобрана, чтобы не перекрывать левую часть.
- **Главный экран: новый значок таймера сна.**
  - `main_clock_moon.png` перерисован в читаемый 7×7 серп (вместо
    артефактного 3×5); строка обратного отсчёта под часами чуть выше
    (8 px). Иконка видна только при активном таймере.
- **RESET POS и таймер сна в Settings.**
  - RESET POS удаляет `last.pos` папки/плейлиста, очищает `last.global`
    при совпадении, сбрасывает активную сессию плеера (и отложенную запись
    позиции), обновляет строки LAST/LAST FILE и сразу скрывает кнопку
    Play на главном экране.
  - Добавлена строка `Sleep` в Settings с тем же общим циклом
    Off/15/30/45/60 мин, что и в листе плеера (`player_sleep_*` API);
    таймер можно запустить и остановить, не заходя в плеер. Срабатывание
    таймера сбрасывает состояние и в Settings, и в листе плеера.
- **TASKS: прокрутка кнопками.**
  - Строки задач стали фокус-стопами (`lv_btn`), тело получило
    `LV_OBJ_FLAG_SCROLLABLE`, экран строит до 16 строк; открытие ставит
    фокус на первую задачу. Up/Down перемещают фокус по строкам и
    прокручивают список (Back остаётся на крайних).
- **CPU1 DUMP: аппаратный запуск.**
  - Payload CPU1 больше не уходит в `WFE` в ожидании `SEV` от CPU0
    (межъядерный `SEV/WFE` на железе не гарантирован): активный цикл
    опрашивает общий блок и остаётся готов к следующему дампу в том же
    запуске (`CPU1 DUMP`, затем `DUMP ALL`). `cpu1_start()` делает повторный
    импульс gate 0, таймаут чтения чанка увеличен до 2 с; в конце
    DUMP/DUMP ALL вызывается `cpu1_park()` (возврат в idle-опрос).
- **Выключение/пробуждение экрана: плеер снова играет и время идёт.**
  - Убран экспериментальный low-power путь 0.49.6 (CPU /12 32 МГц и
    gate/clock id кодека `0x25/0x13`), после которого на железе плеер
    молчал и позиция не тикала после пробуждения: восстановление простым
    переписыванием регистров не возвращало состояние кодека/DMA.
    Screen-off снова только гасит подсветку и приостанавливает UI-анимации,
    оставляя тактирование ядра и кодека включённым; пауза/возобновление
    работают после пробуждения.
- Проверки: все 17 регрессий T90026 PASS, новые `test_player_transitions`
  и `test_reset_sleep` PASS, touch boot-smoke PASS, touch long-press
  summary PASS, CPU1 DUMP (эмулятор) PASS; сборки: T90026 XIP 1112816 Б,
  FIRM crc16 `0x16d7` (loadCrc `0x48d8`); touch XIP 1118564 Б, crc16
  `0xedc1` (loadCrc `0xa181`); RAM block 3904 Б. Превью
  `assets/previews/stages/ui-fixes-0497.png`.

## 0.49.6 — 2026-12-21

- **Ускоренное воспроизведение: время трека идёт с учётом скорости.**
  - В `src/audio.c` счётчик позиции переведён на исходные кадры в Q16.16:
    каждый выходной кадр Sonic умножается на текущий factor, поэтому на
    2x таймер/прогресс идут в 2 раза быстрее, а на 1x остаются 1:1.
    Проверено в эмуляторе (пауза/возобновление): прирост позиции на 2x
    `8406 мс` за `3.323 с` (было ~1x), на 1x `1.01x`.
- **Снижена нагрузка ускоренного аудио (Sonic).**
  - В `tools/sonic/sonic.c` поиск питча ускорен: AMDF на 4 кГц, грубый
    проход по кандидатам с шагом 4 и точное уточнение ±4, сужен диапазон
    уточнения после downsampling. Выходной сигнал на синусе/мультитоне
    совпадает с прежним бит-в-бит; на 2x в эмуляторе с ограничением
    CPU 192 МГц @ CPI 1.5 (128 MIPS) загрузка AudioOut упала с ~70 % до
    ~36 % (CPU0 ~40 %), на 1x ~12 %.
  - Сравнение со стоком (эмулятор с тем же лимитом CPU, тон 440 Гц):
    стоковый `X`-переключатель циклит `X1..X9`, но `audio_crab_speed_x`
    ограничивает индекс 5 (таблица 1.0/0.9/0.85/0.8/0.75/0.7 →
    максимум ~1.43x), pitch сохраняется, THD ~0.09 %; наша прошивка на
    1.5x/2x даёт точные периоды 333/250 мс, pitch 440–442 Гц и THD
    0.02–0.03 %, без дропаутов. В эмуляторе также исправлен захват audio
    стока (DMA ch2 → `0x4000910C` без `DMA_ROUTE`).
- **Summary/обложка: запас стека и heap, без зависания.**
  - Фоновая задача `CoverLoad` получила стек `configMINIMAL_STACK_SIZE*12`
    (12 КиБ, как MainTask); `f_open`+JPEG+ROM printf больше не рискуют
    переполнением. RTOS heap увеличен с `0x3B000` до `0x3F000` (258 КиБ).
  - Убран конкурентный `hle_printf` из рабочей задачи: результат/размеры
    обложки логирует MainTask после `cover_poll_async`. Добавлен
    watchdog-таймаут 5 с: если воркер не ответил, summary скрывает
    `loading`/обложку и остаётся управляемой.
  - Проверено на 800×800 JPEG: `stack_free=2354` слова (использовано
    ~2.8 КиБ из 12 КиБ), summary уходит назад, ошибок нет.
- **CPU1: диагностика запуска и тест в TOOLS.**
  - Трамплин CPU1 пишет маркеры этапов `0x1111..0x6666` в `0x0087D044`
    (вход, SP, FPU, `0x40000060`, прыжок, payload), без литералов XIP.
    При таймауте логируются marker/vector/SP/entry/CLK_ROOT/gate ACK/REQ.
    В TOOLS добавлена кнопка `CPU1 TEST`, показывающая `CPU1 OK/FAIL
    m=... aux=... a=... r=...` прямо на экране.
  - В `rcc_cpu1_release()` добавлена выдержка между `gate_disable(0)` и
    `gate_enable(0)` (5 мкс+) и после включения — на случай слишком
    короткого импульса сброса/клока CPU1 на железе.
- **UI-навигация, подписи и сон (пункты 6, 8–15).**
  - `src/focus.c`: кнопка Back (pinned header в верхней панели) исключена из
    обычного вертикального поиска и доступна направлением вверх-вниз только
    с крайних элементов списка; при уходе вверх из верхнего элемента тело
    прокручивается к началу. Скрытые родительские контейнеры больше не дают
    фантомных фокус-стопов. В summary Back включён в фокус, поэтому с
    обложки/строк можно вернуться кнопкой, а обложка прокручивается до
    начала. Исправлены настройки (курсор больше не прыгает на Back при
    прокрутке вверх) и браузер (Back только с первой/последней строки).
  - summary: убрана фиолетовая линия под верхней панелью.
  - `src/i18n.c`, `settings_ui.c`, `player.c`, `summary.c`, `browser.c`,
    `tools_ui.c`, `tasks_ui.c`, `clock_ui.c`, `usb_ui.c`, `keycal.c`,
    `touchcal.c`: названия и кнопки меню переведены в обычное написание
    (первая буква заглавная; сокращения RND/BG/USB/CPU1/ROM/RGB/BGR/OK и
    т.п. сохранены). В листе плеера: EN `Screen off` / `Speed 1.0x` /
    `Sleep 15m`, RU `Выкл экран` / `Скор. 1.0x` / `Сон 15м` (единицы `м`/`с`
    в русской локали, включая TIMEOUT/IDLE TIME).
  - браузер: убрана кнопка подменю и само подменю в верхней панели; на
    таче summary открывается долгим удержанием папки/файла (проверено
    `[SUMMARY] folder /FolderA` по long-press, без перехода в папку).
  - сон при выключенном экране без активного воспроизведения:
    `power_low_power_update()` переключает CPU на стоковую DVFS-точку /12
    (32 МГц), гасит clock gate/clock id кодека (`0x25`/`0x13`) и
    останавливает DMA/IRQ `AudioOut` на паузе (очередь декодера
    сохраняется, задача ждёт уведомления); на пробуждении/старте
    воспроизведения часы и 192 МГц восстанавливаются. Логи:
    `low-power sleep: CPU 32 MHz, codec clock gated`, `CPU clock restored
    to 192 MHz`; при играющем фоне sleep не включается.
  - USB CONNECTION: обе кнопки имеют одинаковый базовый фон/рамку, фокус
    показывает только outline/подсветка focus.c.
- **Проверка.** Все 17 регрессий T90026 PASS в эмуляторе с ограничением
  CPU 192 МГц/CPI 1.5 (128 MIPS); touch boot-smoke PASS; CPU1 TEST/DUMP в
  эмуляторе PASS; проверка 800×800 обложки PASS. Превью:
  `assets/previews/stages/ui-fixes-0496.png`.
  Сборки: T90026 `build-usb-t90026` XIP 1114124 Б, FIRM crc16 `0x4caf`
  (loadCrc `0x7626`), прошита 1654784 Б `D000:1A1000`, 101 VERIFY OK;
  touch `build-usb-touch` XIP 1119852 Б, crc16 `0xdc07` (loadCrc
  `0x4399`); RAM block 3904 Б.

## 0.49.5 — 2026-12-21

- **Summary: обложка декодируется в фоновой задаче, `loading` больше не
  зависает.**
  - В `src/cover.c` добавлен обработчик `CoverLoad` (одна задача
    `tskIDLE_PRIORITY + 1`, стек `configMINIMAL_STACK_SIZE * 5`), который
    декодирует JPEG в буфер обложки, а LVGL-таймер summary только
    опрашивает результат (`cover_start_async`/`cover_poll_async`/
    `cover_cancel_async`). UI-задача не блокируется на декодировании;
    `s_loading` скрывается до запуска фонового декодирования, старый
    запрос отменяется, при ошибке показывается сводка без обложки.
  - Поиск APIC/декодирование ограничены: 600 мс на JPEG-декодер, 3 с и
    512 кадров на скан ID3, проверка отмены; невыровненный доступ к
    буферу TJpgDec запрещён (`-mno-unaligned-access` для `tjpgd.o`),
    `ldb_word` читает побайтно через `volatile uint8_t`.
- **Ускоренное воспроизведение: меньше CPU и чище звук.**
  - `src/audio_speed.c` переведён на короткий audio API Sonic с прямой
    записью в ring buffer; Sonic AMDF пересчитан на 8000 Гц, overlap-add
    использует один Q24-шаг кроссфейда на сегмент вместо деления на
    каждый сэмпл (`tools/sonic/sonic.c`).
  - `src/audio_out.c` — целочисленный ресемплер Q16.16, таблица
    громкости Q15, заполнение стерео-очереди через `memcpy` без
    float/clamp в горячем цикле; `src/libc.c` — пословные
    `memcpy`/`memmove`/`memset`/`strlen`; `audio_out.o` и `libc.o`
    собираются с `-O2`.
  - Замеры в эмуляторе (TASKS): AudioOut на 1.0x — 2–3 % CPU0
    (было ~25 %), 1.5x — 6–7 %, 2.0x — 8–9 %, 2.5x — 9–12 %, 3.0x —
    ~15 % (было ~75 % на 2x); общая загрузка CPU0 4–5 % на 1x, 10 % на
    2x, 15–17 % на 3x. Захват звука 48 кГц: 1.0x/1.5x/2.0x/2.5x/3.0x —
    частота 440–438 Гц (pitch сохранён), THD 0.08–0.12 % (440 Гц),
    пропусков/дропаутов в окнах по 1 с нет, клиппинга нет.
- **Кассета: кадр сохраняется при паузе, листе настроек и screen-off.**
  - В `src/player.c` добавлен `s_cass_frame`: `cassette_freeze()`
    запоминает текущий кадр `animimg`, `cassette_ui_apply()`
    возобновляет анимацию с него (`[PLAYER] cassette start frame=N`),
    пауза/лист/screen-off оставляют кадр на месте.
  - Исправлен порядок в `screen_off_cb()`: лист закрывается уже внутри
    `player_ui_suspend()` после установки `s_ui_suspended`; раньше
    закрытие листа на миг запускало анимацию с кадра 0, и screen-off
    замораживал уже нулевой кадр.
  - Проверено эмулятором: анимация меняет кадры при игре; пауза
    фиксирует кадр 7, лист настроек и возврат из него сохраняют кадр 7,
    resume стартует с кадра 7 и анимация продолжается; открытие листа
    во время игры фиксирует кадр 5, screen-off/wake стартует с кадра 5.
- **Браузер/плеер: возврат из плеера и навигация по папкам без
  зависаний.**
  - `focus_clear()` вызывается до `lv_obj_clean(s_list)` при обновлении
    браузера; `player_leave()` возвращает экран через
    `browser_resume()`, сохраняя фоновое воспроизведение и фокус.
  - Эмуляторный сценарий: возврат из плеера в браузер во время игры →
    `/` → `/B` → сводка папки (обложка) → сводка файла (обложка) —
    без `[ERR]`/HardFault/HANG.
- **Проверка.** Все 17 регрессий T90026 PASS (`test_browser_scroll`,
  `test_info`, `test_key_repeat`, `test_mp3`, `test_persistence`,
  `test_player_hold`, `test_resume_pos`, `test_scroll_speed`, `test_seek`,
  `test_shutdown`, `test_speed_playback`, `test_summary_extra`,
  `test_tasks_ui`, `test_track_switch`, `test_ui_settings`,
  `test_usb_eject`, `test_usb_msc`); touch boot-smoke PASS; CPU1 DUMP
  probe PASS (`rom_cpu1.bin` 376832 Б, `bank_cpu1.bin` 1048576 Б,
  `nz=343432`). Превью:
  `assets/previews/stages/ui-fixes-0495.png`.
  Сборки: T90026 `build-usb-t90026` XIP 1112708 Б, FIRM crc16 `0xb29c`
  (loadCrc `0xdfcb`); touch `build-usb-touch` XIP 1118416 Б, crc16
  `0x3c6b` (loadCrc `0xd2e3`); RAM block 3904 Б. T90026 прошита
  (1654784 Б, `D000:1A1000`, 101 VERIFY OK; логи
  `logs/flash-usb-0495-t90026.stdout` и `.out`).

## 0.49.4 — 2026-12-21

- **Сводка: без зависания на `loading`, без обрезки имён, обложка — фокус-стоп.**
  - Убран динамический `lv_obj_set_parent` кнопки PLAY: статичные
    `s_cover_box` / `s_play_cover_btn` / `s_play_row` / `s_play_flow_btn`.
    PLAY показывается только поверх обложки (папка/плейлист), а без
    обложки — обычным элементом строки имени; у файла с обложкой сама
    обложка становится кликабельным фокус-стопом, поэтому Up с нижних
    строк возвращает фокус на обложку/PLAY и прокручивает тело вверх.
  - Имя файла/папки, путь и `LAST FILE` переносятся по строкам
    (`wrap_text` / `wrap_path`, `LV_LABEL_LONG_CLIP`) с точной высотой
    строки вместо `LV_LABEL_LONG_DOT`: символы `...` больше не режут
    названия.
  - Подсчёт размера/длительности папки/плейлиста идёт по одному элементу
    за тик таймера (10 мс), а декодирование обложки вынесено в следующий
    тик; открытие файловой сводки также сначала показывает экран, а
    обложку декодирует позже. Долгая SD/JPEG-операция больше не блокирует
    LVGL и не оставляет экран на `loading`.
- **Быстрая перемотка кликами и центрированные кнопки листа плеера.**
  - Клики Left/Right накапливаются до паузы 650 мс и дают один
    decoder seek: первые 4 клика по 10 с, далее 20, 30, ... с; шаг
    ограничен `max(10, duration / 6)` (часовая книга — до 10 мин,
    3-минутный трек — до 30 с). Комбо сбрасывается после commit/смены
    трека; проверено на 180-с файле: 7 кликов дали
    `10,10,10,10,20,30,30` с и один commit.
  - Кнопки листа настроек плеера (104 px) центрированы по горизонтали
    (`LV_FLEX_ALIGN_CENTER`, нулевые боковые padding): левый край x=12,
    правый x=115, 3 px скроллбар справа их не перекрывает.
- **LVGL heap и зависание TASKS / сводки после накопления экранов.**
  - Пул LVGL расширен с 72 КиБ до `0x14E00` (85 504 Б, ~83.5 КиБ) в
    свободном окне `0x805C00..0x81AA00`; при последовательном открытии
    Settings → Tools → Tasks экран задач раньше упирался в 100 % пула.
  - Экран Settings освобождается после перехода в Tools/Clock и
    пересобирается при возврате (сохраняются scroll и фокус), экран Tasks
    освобождается после Back; рабочие массивы `sample_tasks()` переведены
    в static (меньше стек UI-задачи). Пик LVGL в сценарии TASKS упал до
    ~68 %.
- **USB Files: восстановлено перечисление и снятие окна при отключении.**
  - Убран путь NVIC IRQ 41 + EP1 endpoint interrupts из 0.49.0 (он ломал
    перечисление на железе: `device descriptor read/64`, ошибки
    `-110`/`-32`, и мог оставлять зависший экран USB). `USB_IRQHandler`
    больше не будит задачу, NVIC/`INTRTXE`/`INTRRXE` держатся выключены.
  - В transfer-режиме MainTask опрашивает EP0/EP1 подряд только во время
    активной BOT data phase (слот 52 мкс), а между командами/CSW спит 1
    тик: сохраняется полная скорость Full-Speed и работают таймаут
    отключения, watchdog и возврат UI. `test_usb_msc.py` и
    `test_usb_eject.py` PASS (64 КиБ READ ~0.06 с, 1077 КиБ/с; detach
    определяется, SD перемонтируется, экран возвращается).
- **CPU1 DUMP/DUMP ALL.**
  - `cpu1_start()` теперь устанавливает контекст-блок по стоковой схеме
    (`0x30000600` — свой XIP-трамплин, `0x604` — SP, `0x608` — entry),
    трамплин включает FPU, пишет `8` в `0x40000060` и переходит на entry;
    затем `rcc_cpu1_release()` повторяет стоковый импульс gate id 0
    (`disable`/`enable`). Раньше запись вектора и `0x40000060=8` не
    поднимала ядро на железе.
  - `DUMP ALL` теперь включает `rom_cpu1.bin` и `bank_cpu1.bin` через
    `cpu1_start()`/`cpu1_read()`; если CPU1 не ответил, результат
    помечается FAIL, а не OK.
- **Проверка.** Все регрессии T90026 (`test_browser_scroll`, `test_info`,
  `test_key_repeat`, `test_mp3`, `test_persistence`, `test_player_hold`,
  `test_resume_pos`, `test_scroll_speed`, `test_seek`, `test_shutdown`,
  `test_speed_playback`, `test_summary_extra`, `test_tasks_ui`,
  `test_track_switch`, `test_ui_settings`, `test_usb_eject`,
  `test_usb_msc`) PASS; пробники CPU1 DUMP (созданы `rom_cpu1.bin` и
  `bank_cpu1.bin`), ускорения seek (180 с) и возврата Settings после
  Tools PASS; touch boot-smoke PASS. Превью:
  `assets/previews/stages/ui-fixes-0494.png`.
  Сборки: T90026 `build-usb-t90026` XIP 1111212 Б, FIRM crc16 `0x5d6c`
  (loadCrc `0xb456`); touch `build-usb-touch` XIP 1116920 Б, crc16
  `0x33b4` (loadCrc `0x23e5`); RAM block 3904 Б. T90026 прошита
  (1654784 Б, `D000:1A1000`, 101 VERIFY OK; логи
  `logs/flash-usb-0494-t90026.stdout` и `.out`).

## 0.49.3 — 2026-12-21

- **Summary: PLAY только поверх обложки, если она есть; без обложки — обычный элемент строки имени и первый фокус.**
  - Убран фиксированный экранный оверлей PLAY и нижний padding 36 px из
    `s_content`. Кнопка создаётся в строке имени (`s_name_row`) и при
    наличии обложки переносится (`lv_obj_set_parent`) внутрь
    `s_cover_box`, где выравнивается по правому нижнему углу обложки
    (`LV_ALIGN_BOTTOM_RIGHT, -12, -6`) с флагом `LV_OBJ_FLAG_FLOATING`.
    При прокрутке summary PLAY уезжает вместе с обложкой и не висит над
    информационными строками.
  - Если обложки нет, PLAY остаётся обычным flex-элементом строки имени
    (имя получило `flex_grow`, добавлен зазор 4 px) — первым в списке
    фокусировки и не перекрывает контент. Правый отступ 12 px в обоих
    случаях оставляет 3 px зазор до 3 px overlay-скроллбара (`x=119..121`)
    и 2 px циановой рамки фокуса.
  - `tools/test_summary_extra.py` расширен и PASS: PLAY поверх обложки
    (bbox `88,121..117,150`, до скроллбара `x=121..123` зазор 3 px),
    после прокрутки PLAY уезжает с обложкой (в области бывшей кнопки 0
    фиолетовых пикселей), папка `/NoCover` без обложки держит PLAY в
    строке имени (`bbox 88,31..117,60`) и не рисует оверлей над строками;
    `test_info.py` PASS, touch boot-smoke PASS. Превью:
    `assets/previews/stages/ui-fixes-0493.png`.
  - Сборки: T90026 `build-usb-t90026` XIP 1109352 Б, FIRM crc16
    `0xedc1` (loadCrc `0x946d`); touch `build-usb-touch` XIP 1115256 Б,
    FIRM crc16 `0x4962` (loadCrc `0x60b4`); RAM block 3904 Б. T90026
    прошита (1654784 Б, `D000:1A1000`, 101 VERIFY OK).

## 0.49.2 — 2026-12-21

- **Summary: кнопка PLAY перенесена в правый нижний угол, скроллбар её не перекрывает.**
  - PLAY (30×30, иконка 24×24) больше не привязана к hero-блоку с обложкой,
    а создаётся отдельным фиксированным оверлеем на экране
    (`s_screen`, `LV_ALIGN_BOTTOM_RIGHT, -12, -6`) и остаётся в правом
    нижнем углу при прокрутке summary. Правый отступ 12 px оставляет
    3 px зазор между кнопкой/её 2 px циановой рамкой фокуса и 3 px
    overlay-скроллбаром (`x=119..121` в логических координатах тела).
  - Нижний отступ прокручиваемого тела `s_content` увеличен до 36 px,
    чтобы последние строки и сфокусированный элемент (например,
    `RESET POS` или путь) прокручивались выше фиксированной PLAY и не
    оказывались под ней; строка имени снова использует обычный правый
    отступ 12 px (резерв под верхнюю PLAY убран).
  - `tools/test_summary_extra.py` PASS: обложка по-прежнему на всю ширину,
    PLAY в нижнем правом углу (циановая рамка фокуса, bbox 88,125..117,154
    на кадре), скроллбар виден и отстоит от рамки на 3 px; `test_info.py`
    PASS (фокус PLAY и запуск трека из summary), touch boot-smoke PASS.
    Превью: `assets/previews/stages/ui-fixes-0492.png`.
  - Сборки: T90026 `build-usb-t90026` XIP 1109280 Б, FIRM crc16
    `0x19ec` (loadCrc `0x946d`); touch `build-usb-touch` XIP 1115184 Б,
    FIRM crc16 `0xf46e` (loadCrc `0x60b4`); RAM block 3904 Б. T90026
    прошита (1654784 Б, `D000:1A1000`, 101 VERIFY OK).

## 0.49.1 — 2026-12-21

- **Summary: обложка на всю ширину экрана, PLAY поверх неё в правом верхнем углу.**
  - Превью обложки увеличено до **128×128** (вся ширина экрана) и вынесено
    в полноширинный hero-блок `s_hero`; имя идёт отдельной строкой под
    обложкой, а информационные строки — в `s_info` с прежним отступом
    4/12 px (правые значения и кнопка RESET POS не сливаются со
    скроллбаром). Декодер TJpgDec принимает размер до 128 px; буфер
    128×128 RGB565 (32 КиБ) выделяется из RTOS heap лениво при первой
    реальной обложке.
  - Кнопка PLAY (30×30, иконка 24×24) стала плавающим оверлеем
    (`LV_OBJ_FLAG_FLOATING`, `LV_ALIGN_TOP_RIGHT`, отступ 4 px) поверх
    обложки в правом верхнем углу; при отсутствии обложки она так же
    плавает поверх строки имени, для которой резервируется правая полоса.
    Циановая рамка фокуса остаётся видимой.
  - `tools/test_summary_extra.py` PASS: `jpeg -> 128x128`, обложка
    занимает пиксели у левого и правого краёв (полная ширина), рамка PLAY
    видна над обложкой; `test_info.py` PASS (фокус PLAY и запуск трека из
    summary). Превью: `assets/previews/stages/ui-fixes-0491.png`.
  - Сборки: T90026 `build-usb-t90026` XIP 1109296 Б, FIRM crc16
    `0x5ed2` (loadCrc `0x946d`); touch `build-usb-touch` XIP 1115200 Б,
    FIRM crc16 `0xb68f` (loadCrc `0x60b4`); RAM block 3904 Б. Touch
    boot-smoke PASS.

## 0.49.0 — 2026-12-21

- **Summary: крупная обложка 64×64, видимый фокус PLAY и отступ от скроллбара.**
  - Превью обложки ID3 APIC JPEG увеличено с 32×32 до **64×64** и
    вынесено в отдельную центрированную строку над именем, чтобы не
    сжимать название и кнопку PLAY. Декодер TJpgDec принимает размер до
    96 px, буфер 64×64 RGB565 берётся из RTOS heap.
  - Кнопка PLAY теперь 30×30 с иконкой 24×24 внутри: раньше непрозрачный
    спрайт 24×24 полностью перекрывал контур фокуса, нарисованный внутри
    кнопки, поэтому бордюр не был виден. Вокруг иконки остаётся поле, и
    циановый outline фокуса читается; `test_summary_extra.py` проверяет
    наличие циановых пикселей рамки вокруг PLAY.
  - Правый отступ тела summary увеличен с 8 до **12 px** (ширина пути
    112 px, перенос 110 px): правые значения (`SIZE`, `LAST`, `LENGTH`,
    `MODE`) и кнопка `RESET POS` больше не сливаются со скроллбаром.
  - Фоновый таймер подсчёта summary/обложки отменяется при Back и перед
    запуском PLAY (`summary_suspend_stats()`), а `stats_timer_cb` сразу
    выходит, если summary уже не активен. Раньше отложенное сканирование
    папки/декодирование обложки могло выполниться уже под плеером,
    открытым из summary или браузера, и надолго блокировать UI/конфликтовать
    с открытием трека.
  - Проверка: `test_summary_extra.py` PASS (folder/file LAST/LAST FILE,
    `[COVER] ... jpeg -> 64x64`, видимая рамка PLAY), `test_info.py` PASS
    (PLAY в фокусе, запуск трека из summary при ещё не игравшем плеере),
    `test_seek.py`/`test_track_switch.py` PASS (запуск файлов из браузера).

- **Перемотка ±10 с: частые нажатия больше не воспринимаются как удержание.**
  - Сканирование клавиш ускорено до 10 мс; отпускание клавиши принимается
    по первому отпущенному сэмплу (нажатие всё ещё фильтруется двумя
    сэмплами против дребезга), поэтому короткий интервал между быстрыми
    тапами не оставляет клавишу «зажатой».
  - Добавлен `keys_key_down(id)`: он сообщает, что логическая клавиша
    реально удерживается и не находится в переходном состоянии.
  - Смена трека удержанием Left/Right в плеере срабатывает только если
    пришёл autorepeat, клавиша всё ещё стабильно нажата по `keys_key_down()`
    и прошло 800 мс; состояние сброса удержания очищается при открытии
    трека. Быстрые серии тапов только накапливают цель seek.
  - `test_seek.py` PASS: +10/−10 с, fast MP3 seek, 4 быстрых тапа
    накапливаются в один commit, серия из 8 коротких нажатий не даёт
    `hold right -> next track`; `test_track_switch.py` PASS (настоящее
    удержание Right по-прежнему переключает трек без щелчка).

- **Лист настроек плеера всегда открывается с фокусом на SCREEN OFF.**
  - `player_settings_show()` при каждом открытии прокручивает лист вверх,
    обновляет layout и явно выбирает `s_off_btn` (`focus_select_obj` с
    fallback `focus_select(0)`), а не наследует прошлый пункт.
  - `test_player_hold.py` PASS: после фокуса на SPEED и закрытия листа
    повторное открытие ставит фокус на SCREEN OFF (`Down` даёт `1/7`).

- **USB Files: скорость BOT через прерывание EP1 и рабочий eject из Linux.**
  - Причина прежних 56–58 КБ/с: прошивка отправляла один 64-байтный
    пакет и ждала следующего 1-мс слота. Теперь при активном transfer
    включены NVIC IRQ 41 (USB main IRQ), биты EP1 TX/RX в `INTRTXE`/
    `INTRRXE` и обработчик `USB_IRQHandler`; он очищает статус EP и будит
    MainTask через task notification. MainTask ждёт событие/таймаут 1 мс
    через `ulTaskNotifyTake`, поэтому не крутит busy-spin (эмуляторные
    таймеры и detach продолжают работать), а на железе следующий пакет
    ставится сразу по прерыванию, не дожидаясь кадра. В эмуляторе 64 КиБ
    READ(10) проходит быстрее прежнего предела ~64 КиБ/с; новый
    `tools/test_usb_eject.py` проверяет время. (Уточнение: цифра ~0.53 с
    ≈120 КиБ/с была артефактом 0.5-мс poll хостовой модели эмулятора, а
    не железным пределом; SL6801 USB — USB 2.0 Full-Speed 12 Мбит/с,
    потолок ~1.2 МБ/с, см. PLAN 136.44.)
  - EP0 теперь отвечает на классовые Bulk-Only запросы `GET_MAX_LUN`
    (0xFE -> LUN 0) и `Bulk-Only Mass Storage Reset` (0xFF -> сброс BOT и
    FIFO EP1), которые Linux usb-storage использует при probe/teardown.
  - `START STOP UNIT (0x1b)` с `LOEJ=1, START=0` (eject из udisks/Linux)
    обрабатывается как медиа-извлечение: после отправки/подтверждения CSW
    прошивка снимает `SOFTCONN` (хост видит чистое отключение), сбрасывает
    endpoint FIFO/BOT, перемонтирует SD-карту и возвращает предыдущий
    экран (новое состояние `USB_MSC_EJECTED`); pull-up снова взводится
    только после пропадания VBUS, поэтому повторное подключение снова
    показывает USB CONNECTION. `SYNCHRONIZE CACHE(10)` подтверждается
    успешным CSW (запись в SD синхронная).
  - Новый `tools/test_usb_eject.py` PASS: enumeration, 64 KiB READ
    (тогда ~0.53 с из-за 0.5-мс poll эмулятора; после 0.78.2 ~0.06 с
    ≈1 МиБ/с — потолок Full-Speed), SYNCHRONIZE CACHE, START STOP UNIT eject ->
    `[USB] media ejected`, чистое `state=off attached=0`, возврат UI,
    VBUS off/on -> повторный USB CONNECTION. `test_usb_msc.py` PASS
    (detach/remount/браузер).
  - Полный прогон на финальной сборке T90026: `test_tasks_ui`,
    `test_usb_msc`, `test_usb_eject`, `test_summary_extra`, `test_info`,
    `test_player_hold`, `test_track_switch`, `test_resume_pos`,
    `test_speed_playback`, `test_seek`, `test_key_repeat`,
    `test_scroll_speed`, `test_browser_scroll`, `test_ui_settings`,
    `test_mp3`, `test_persistence`, `test_shutdown` — PASS; touch
    boot-smoke PASS.
  - Сборки: T90026 `build-usb-t90026` XIP 1109064 Б, FIRM crc16
    `0x2297` (loadCrc `0x6a42`); touch `build-usb-touch` XIP 1114968 Б,
    FIRM crc16 `0x4964` (loadCrc `0xdb09`); RAM block 3904 Б. Прошита
    T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK (логи
    `logs/flash-usb-0490-t90026.stdout` и `.out`).
  - Превью: `assets/previews/stages/ui-fixes-0490.png`.

## 0.48.0 — 2026-12-21

- **TOOLS → TASKS: живой просмотрщик задач RTOS с нагрузкой по ядрам.**
  - В Settings → DEBUG → TOOLS добавлена верхняя кнопка **TASKS**
    (подпись раздела `RTOS`); дампы памяти остались ниже под
    `DUMPS -> /DUMP`.
  - Новый экран `src/tasks_ui.c` (`Settings → DEBUG → TOOLS → TASKS`)
    показывает список задач FreeRTOS, отсортированный по нагрузке:
    имя, состояние (`X/R/B/S/D`), приоритет, свободный стек (high-water
    mark в словах, `S...`) и нагрузку на каждое ядро в двух строках:
    `C0 NN%` / `C1 NN%`. В шапке — общая загрузка `CPU0 NN% CPU1 NN%`,
    число задач и статус второго ядра `C1 OFF` (CPU1 припаркован) или
    `C1 ON` (payload CPU1 запущен).
  - Нагрузка считается по `uxTaskGetSystemState()` и счётчику runtime
    FreeRTOS: в продакшене включены `configUSE_TRACE_FACILITY`,
    `configGENERATE_RUN_TIME_STATS`, `configUSE_TICK_HOOK`,
    `INCLUDE_uxTaskGetStackHighWaterMark` и
    `INCLUDE_xTaskGetIdleTaskHandle`; `g_fw_rt_ticks` инкрементируется в
    `vApplicationTickHook()` (1 кГц SysTick, DWT на железе не считает).
    Каждые 500 мс считаются дельты от предыдущего сэмпла; первый сэмпл
    после открытия показывает накопленную нагрузку с загрузки, поэтому
    список заполняется сразу. Все задачи порта выполняются на CPU0;
    CPU1 в этой прошивке не имеет RTOS-задач, поэтому его колонка — 0%.
  - Навигация: Back/Left возвращает в TOOLS с сохранением фокуса на
    TASKS; повторный Play/Pause снова открывает просмотрщик. Экран
    прокручивается при большем числе задач, строки обновляются без
    пересоздания виджетов (статические буферы меток).
  - Проверка: новый `tools/test_tasks_ui.py` PASS (TOOLS → TASKS,
    строки MainTask/IDLE с `st/pri/stk/c0/c1`, `CPU1 0% OFF`, живое
    обновление сэмплов, возврат и повторное открытие, без
    `[ERR]`/HardFault). Превью:
    `assets/previews/stages/ui-fixes-0480.png`.
  - Сборки: T90026 `build-usb-t90026` XIP 1107096 Б, FIRM crc16
    `0x90b9` (loadCrc `0xf336`); touch `build-usb-touch` XIP 1113120 Б,
    FIRM crc16 `0xeccb` (loadCrc `0x427d`); RAM block 3904 Б.

## 0.47.0 — 2026-12-21

- **Summary: PLAY в шапке и фокусе, LAST / LAST FILE, обложка из MP3.**
  - Кнопка PLAY перенесена из отдельного оверлея в строку шапки рядом с
    именем и участвует в фокусной навигации; она больше не перекрывает
    строки информации. Для папок/плейлистов фокус ставится на PLAY после
    асинхронного подсчёта, Up/Down возвращаются к нему.
  - В summary папки теперь показываются **LAST** (позиция) и
    **LAST FILE** (имя последнего файла из `last.pos` slot 0); для
    аудиофайла LAST pos показывается как раньше. Строка LAST FILE сделана
    двухстрочной (подпись над значением), чтобы имя файла занимало всю
    ширину экрана, а не обрезалось в узкой колонке.
  - Добавлено извлечение обложки из ID3v2 APIC/PIC (MP3): поддерживаются
    JPEG baseline (TJpgDec, `tools/tjpgd`), JPEG читается потоково через
    FatFs без копирования всего файла в RAM и масштабируется в RGB565
    thumbnail 32×32 (32×32/память берётся из RTOS heap). Для summary
    папки обложка берётся из первого аудиофайла каталога, для файла — из
    него самого; при отсутствии/ошибке обложка скрыта.
  - Проверка: новый `tools/test_summary_extra.py` PASS (folder/file
    LAST/LAST FILE, `[COVER] ... jpeg -> 32x32`, обложка декодируется и
    для папки, и для файла), `test_info.py` PASS (PLAY в фокусе, Right по
    строке браузера открывает summary, возврат назад).

- **Плеер: мгновенная иконка паузы и лист настроек в стиле меню браузера.**
  - При паузе/возобновлении иконка обновляется первой, принудительно
    перерисовывается `lv_refr_now()` при активном экране плеера; главный
    экран обновляет свою кнопку через новый hook
    `player_ui_state_changed()` без ожидания таймера 500 мс.
  - Экран больше не выключается удержанием Play/Pause на плеере: HOLD
    игнорируется на экране плеера, а в лист добавлена верхняя кнопка
    **SCREEN OFF** с иконкой питания. Порог LONG на плеере снижен до
    0.6 с (`PLAYER_LONG_MS 600`), чтобы лист надёжно открывался
    удержанием ~0.7 с; закрытие/возврат — левым/Back/нав-кнопкой.
  - Лист настроек плеера полностью переведён на дизайн подменю браузера:
    полноэкранная панель с той же палитрой/отступами/скроллбаром,
    кнопки 104 px, шрифт 14, иконки справа (`POWER`, `LEFT` вместо
    домика, `PLAY`, `BELL`, `IMAGE`, `LIST`, `SETTINGS`), значения
    SPEED/SLEEP/BACKGND выводятся в самих подписях.
  - Проверка: `test_player_hold.py` PASS (лист ~0.73 с, отпускание не
    гасит экран, удержание >2.8 с не выключает экран, кнопка SCREEN OFF
    выключает экран), `test_info.py` PASS.

- **Прокрутка: скорость 3x и настройка задержки перед стартом.**
  - В Settings → SCROLL SPEED добавлен режим **3x**; скорости
    `0.5x/1x/2x/3x/4x`, периоды 220/110/55/37/28 мс.
  - Добавлена настройка **SCROLL DELAY** (`0.2s/0.5s/1.1s`, default
    1.1s, NV `sdelay`, INI `scroll_delay`): сокращает паузу перед началом
    автоскролла после наведения фокуса в браузере/на кассете; после
    возврата скролла к началу выдерживается прежняя пауза 1.1 с.
  - `tools/test_scroll_speed.py` PASS: цикл 1x→2x→3x→4x, SCROLL DELAY
    0.2s, браузер и кассета доходят до полного правого края,
    reboot восстанавливает `scroll=4` и `delay=0`.

- **Перемотка ±10 с: накопление быстрых нажатий.**
  - Вместо экспоненциального combo каждый тап теперь планирует +10 с
    относительно уже запланированной цели; серия из 4 нажатий даёт +40 с.
    Цель обновляет полосу/время сразу, а фактический decoder seek
    объединяется в `player_tick()` после 300 мс тишины — поэтому быстрые
    нажатия не теряются, пока выполняется предыдущий seek.
  - `tools/test_seek.py` PASS: +10/-10 с, fast MP3 seek, четыре Right-тапа
    регистрируются все и дают один commit.

- **USB Files: скорость BOT и объём SDSC-карты.**
  - В `sd_card.c` исправлен разбор CSD v1 для SDSC-карт (C_SIZE
    bits 73..62, C_SIZE_MULT 49..47, READ_BL_LEN 83..80): карта 2 ГБ
    больше не определяется как 512 МБ (`sectors` считается по полной
    формуле).
  - В основном цикле во время `USB_MSC_TRANSFER` выполняется серия из
    20 вызовов `usb_msc_tick()` на 1-мс слот вместо одного пакета на тик:
    PIO EP1 обслуживает несколько 64-байтных транзакций за кадр (снимает
    ограничение ~64 КБ/с на full-speed bulk), при этом `vTaskDelay(1)`
    сохраняет тики/таймеры и детект отключения.
  - В EP0 добавлено ожидание снятия `RXPKTRDY` перед загрузкой TX FIFO /
    сменой CSR0 (как в Linux MUSB) и очистка `SETUPEND`; вместе с
    отложенным применением `SET_ADDRESS` это устраняет оставшиеся
    таймауты перечисления.
  - `tools/test_usb_msc.py` PASS (полное перечисление, BOT/SCSI, detach,
    перемонтирование SD, браузер).

- **Проверка.** Эмулятор T90026: `test_usb_msc`, `test_summary_extra`,
  `test_info`, `test_player_hold`, `test_track_switch`, `test_resume_pos`,
  `test_speed_playback`, `test_seek`, `test_key_repeat`,
  `test_scroll_speed`, `test_browser_scroll`, `test_ui_settings`,
  `test_mp3`, `test_persistence`, `test_shutdown` — PASS; touch
  boot-smoke PASS. Превью: `assets/previews/stages/ui-fixes-0470.png`
  (Settings SCROLL SPEED+DELAY, summary с обложкой и LAST/LAST FILE, лист
  плеера в стиле браузера). Сборки: T90026 `build-usb-t90026` XIP
  1103000 Б, FIRM crc16 `0x7152` (loadCrc `0xf336`); touch
  `build-usb-touch` XIP 1109016 Б, FIRM crc16 `0xf220` (loadCrc
  `0xbc52`); RAM block 3904 Б. Прошита T90026 1654784 Б
  `D000:1A1000`, 101 VERIFY OK (лог `logs/flash-usb-0470-t90026.stdout`
  и `.out`).
  - Примечание по скорости воспроизведения: Sonic всё ещё даёт
    характерные артефакты «дёрганья» на некоторых треках; варианты
    замены — Sonic quality=1 (точнее pitch-search, дороже CPU), WSOLA
    с фиксированным окном/кросс-корреляцией, SoundTouch/Rubber Band
    (тяжелы для M4), фазовый вокодер (лучший тон, но дорогой) или
    простой переменный ресемплинг (гладко, но меняется высота тона).

## 0.46.1 — 2026-12-21

- **USB Files: исправлено повторное всплывание USB CONNECTION и ошибка
  перечисления `device descriptor read/64, error -32`.**
  - Причина: при выборе **Files** прошивка программно отключает и снова
    подключает USB (`SOFTCONN`), после чего реальный хост-Linux ~100 мс
    дебаунсит подключение и ~10–20 мс держит шину в reset без SOF. В это
    время `FRAME` не меняется. Старый детектор считал три одинаковых
    сэмпла `FRAME` (при опросе раз в 1 мс — всего ~3 мс) отключением
    хоста: порт выходил из transfer-режима в IDLE, перемонтировал SD, а
    затем снова видел SOF и показывал **USB CONNECTION**. В результате
    Linux пытался перечислить устройство, пока порт уже не обслуживал EP0,
    и получал `-32`/таймаут (new device number … device descriptor
    read/64, error -32).
  - Детектор отключения переведён на время: хост считается живым по SOF
    или изменению `FRAME`, а отключение фиксируется только после 1000 мс
    тишины (или пропадания VBUS). Это перекрывает reset и debounce
    подключения. Убран старый 3-сэмпловый счётчик.
  - `usb_fifo_write()`/`usb_fifo_read()` больше не пишут/читают хвост
    через байтовые lane-адреса `base+1..3`: MUSB FIFO продвигается на
    ширину доступа по фиксированному адресу, поэтому хвост теперь
    передаётся 16/8-битным доступом по `base` (как в Linux MUSB). Это
    важно для 18-байтного device descriptor и строк длины 30.
  - `SET_ADDRESS` теперь применяется к `FADDR` только после завершения
    status-stage (`DATAEND` снят), а не сразу в SETUP: иначе status-пакет
    уходил на старый адрес и следующая control-передача не проходила.
  - Очищается `CSR0.SETUPEND` (`SVDSETUPEND`) при раннем завершении
    control-транзакции; сброс/реинициализация обнуляют `FADDR` и
    отложенный адрес. Для EP1 выставляются `TXTYPE/RXTYPE=0x21`
    (full-speed bulk EP1), интервалы 0.
  - Проверка в эмуляторе T90026: `tools/test_usb_msc.py` PASS — prompt,
    Charge only + replug, Files, полное перечисление `301a:2801`
    (`EP 0x81/0x01 maxp 64`, строки), заблокированный экран, BOT/SCSI
    `INQUIRY`/`CAPACITY`/`TESTUNIT`/`READ`/`WRITE` с проверкой `sd.img`,
    detach -> перемонтирование SD -> браузер; лог показывает
    `[USB] address 1 applied` после SET_ADDRESS. Остальные регрессии
    (`test_info`, `test_player_hold`, `test_track_switch`,
    `test_resume_pos`, `test_speed_playback`, `test_seek`,
    `test_key_repeat`, `test_scroll_speed`, `test_browser_scroll`,
    `test_ui_settings`, `test_mp3`, `test_persistence`, `test_shutdown`)
    PASS, touch boot-smoke PASS. Сборки: T90026 `build-usb-t90026` XIP
    1096408 Б, FIRM crc16 `0xa1cb` (loadCrc `0xd796`); touch
    `build-usb-touch` XIP 1102388 Б, FIRM crc16 `0xe3d4` (loadCrc
    `0x1a6f`); RAM block 3904 Б. Прошита T90026 1654784 Б
    `D000:1A1000`, 101 VERIFY OK (лог
    `logs/flash-usb-0461-t90026.stdout` и `.out`). Ждём проверки
    на железе: Linux перечисляет устройство после выбора Files, диск
    появляется в системе, USB CONNECTION больше не всплывает во время
    перечисления; отключение кабеля возвращает плеер.

## 0.46.0 — 2026-12-21

- **Автоскролл названий до конца и настройка SCROLL SPEED (0.5x/1x/2x/4x).**
  - Причина обрыва прокрутки: полная длина считалась как
    `lv_obj_get_scroll_right()` (остаток до края), а не
    `x + lv_obj_get_scroll_right()`, поэтому название останавливалось
    раньше последних символов. Теперь и в браузере, и на кассете считается
    полный путь до правого края; на краю держится ~2 с и быстро
    возвращается влево.
  - В Settings добавлена строка **SCROLL SPEED** (`0.5x`, `1x`, `2x`,
    `4x`, default `1x`), период таймера 220/110/55/28 мс; значение
    хранится в NV (`scroll`) и зеркалируется в `settings.ini`
    (`scroll_speed`). Скорость применяется к автоскроллу выделенного имени
    в браузере и названия трека на кассете; строка есть в touch и
    кнопочной сборках. Ручная прокрутка пальцем и ручной возврат на кассете
    сохранены.
  - `tools/test_scroll_speed.py` PASS: переключение 1x→2x→4x, браузер и
    кассета доходят до полного правого края (`x=155 max=155`,
    `x=185 max=185`), reboot восстанавливает `scroll_speed=3` из NV.

- **Быстрая перемотка ±10 с без прогона декодера.**
  - Причина «зависания»/медленной перемотки: MP3-seek выполнял
    `drmp3_seek_to_pcm_frame()` с последовательным декодированием и
    пересчётом, а MainTask во время seek/смены скорости мог одновременно
    менять состояние декодера, пока AudioOut читал его из другого потока.
  - Добавлен `mp3_stream_t` с базовым смещением: целевой байт оценивается
    по длительности/размеру файла, ищется валидный MP3-заголовок в
    пределах ±4 KiB и выполняется `drmp3_init()` с этого места; если
    заголовок не найден — точный fallback `drmp3_seek_to_pcm_frame()`.
    Короткий тап Left/Right перематывает на 10 с (повтор ускоряет шаг),
    удержание переключает трек.
  - `audio_seek_ms()`, `audio_set_speed()` и `audio_speed_reset()`
    защищены мьютексом декодера `audio_out_decode_lock/unlock()`, чтобы
    seek/смена скорости не рвали кадр в worker'е. `tools/test_seek.py`
    PASS: backward seek -10 с -> `ok`, воспроизведение продолжается
    (`2.63s -> 3.66s`), без HardFault.

- **Пауза, старт и переключение трека без шипения/зависания.**
  - Причина шипения при удержании Right/смене трека во время
    воспроизведения и замирания: старый поток закрывал codec
    (`codec_close`) и пересоздавал DMA/буферы, пока worker ещё читал
    старый декодер/буфер; unmute происходил до реального запуска DMA.
  - Теперь `AudioOut` останавливается с mute codec (`codec_pause(1)`),
    ждёт подтверждения остановки worker'а, освобождает только свои
    буферы, а codec остаётся настроенным между треками. При старте
    codec либо открывается один раз, либо размьючивается после запуска
    первого DMA-блока; `audio_out_start()` заново размьючивает только
    при работающем DMA (`s_active >= 0`). `tools/test_track_switch.py`
    PASS: переключение Right во время игры 440 Гц -> 880 Гц, `[CODEC]`
    не закрывается, звук продолжается (880.0 Гц), без ошибок.

- **Скорость 1.5–3.0x: Sonic вместо Speex, без сдвига тона и зависаний.**
  - Причина stuttering/обрезанных слов на 1.5–2x и «неразборчивого»
    тона/фриза на >2x: старый путь использовал Speex-ресемплинг
    (менял тон/частоту) и тяжёлый ресемплер, а worker AudioOut с
    приоритетом `tskIDLE_PRIORITY + 3` забирал CPU у MainTask, из-за чего
    LVGL/фокус не успевали рисоваться. На железе проверили сток через
    Ghidra: в стоке скорость/питч задаются полями декодера, отдельного
    Speex-ресемплера нет.
  - Удалён Speex-путь из `audio_speed.c`; все `1.5–3.0x` идут через
    Sonic с сохранением высоты тона. Горячие файлы
    (`audio_mp3.c`, `audio_speed.c`, Sonic/resample) собираются с `-O2`
    (`AUDIO_FAST_CFLAGS`), приоритет AudioOut снижен до
    `tskIDLE_PRIORITY + 2` (как MainTask), смена скорости идёт под
    мьютексом декодера. `tools/test_speed_playback.py` PASS: на 3.0x
    звук не тихий и тон держится ~440 Гц (получено 438.0 Гц; старый
    Speex давал ~1320 Гц).

- **Отзывчивость UI, экран раньше звука, сохранение позиции после reboot.**
  - Причина лага pause/play и «звук раньше экрана»: `open_common()`
    синхронно писал `last.pos`/`last.global` и `settings.ini` на SD (это
    сотни мс) до отрисовки плеера, а `audio_start_output()` запускался
    сразу, пока MainTask ещё грузил экран; кроме того, worker мог занять
    CPU во время отрисовки.
  - `audio_open()` отделён от `audio_start_output()`, экран игрока
    загружается первым, а старт вывода откладывается на следующий тик
    после кадра (`s_audio_start_pending`). Запись `last.pos`/
    `last.global`/`settings.ini` отложена (`schedule_save()` /
    `flush_pending_save()` в `player_tick()`), UI обновляется сразу.
    Сохранение паузы/позиции больше не блокирует отрисовку.
  - В Book-режиме `open_common()` перед стартом вывода вызывает
    `player_audio_seek(stored_ms)`, поэтому после reboot и нажатия Play на
    главном продолжается сохранённая позиция, а не 0:00.
    `tools/test_resume_pos.py` PASS: пауза -> reboot -> resume открывает
    книгу и делает seek на сохранённую позицию (3319 мс, не 0).
  - `tools/test_player_hold.py` PASS: экран и звук не рассинхронизированы,
    ошибок нет.

- **Удержание Play/Pause и повторы клавиш.**
  - Причина медленного листания/громкости: фиксированный период повтора
    не ускорялся; долгое удержание на плеере продолжало считать
    обычные 1/2 с вместо отдельных порогов листа настроек плеера.
  - В `keys.c` интервалы повтора `{400, 200, 150, 110, 80, 60, 50}` мс,
    шаг громкости ускоряется (2..5 единиц), скан учитывает удержание.
    Для плеера `keys_set_player_screen()` ставит пороги 0.7 с
    (`PLAYER_LONG_MS`) для открытия листа и 2.8 с (`PLAYER_HOLD_MS`) для
    закрытия листа + выключения экрана; между LONG и HOLD выдерживается
    полный зазор, чтобы лист успел появиться. `tools/test_key_repeat.py`
    PASS: 13 шагов громкости за 1.45 с (69%), 9 перемещений фокуса в
    браузере за 1.2 с. `tools/test_player_hold.py` PASS: лист открывается
    на ~0.7 с, отпускание не гасит экран, удержание >2.8 с выключает
    экран (~2.85 с), без HardFault.

- **Player sheet: порядок, иконки и доступ к Info/Summary.**
  - Лист плеера перестроен: первая строка — контекстная кнопка
    HOME/BROWSER/BACK с иконкой `LV_SYMBOL_HOME`, ниже SPEED/SLEEP/
    BACKGND, затем INFO с `LV_SYMBOL_LIST` (открывает summary текущего
    трека) и SETTINGS с `LV_SYMBOL_SETTINGS`. Лист не прокручивается и
    не имеет лишнего заголовка; фокус стартует с первой строки, поэтому
    навигация Up/Down на 1.5–3x больше не тормозит.
  - В браузере Info из меню открывает summary выбранной строки (папки/
    трека), а не только последнего трека. **Right на выделенной строке
    браузера сразу открывает её summary** (папки или файла); Right на
    Back/кнопке меню по-прежнему перемещает фокус, Left/Back возвращает
    в браузер. В summary строки PLAY/FILES/LENGTH/MODE/RESET POS сделаны
    фокусными остановками (`lv_btn`), фокус ставится на PLAY после
    асинхронного подсчёта файлов и прокручивает тело summary; Left/Back
    возвращает на предыдущий экран.
  - `tools/test_info.py` PASS: Right на строке открывает summary, Left
    возвращает в браузер, Right с Back идёт в меню, меню Info открывает
    summary выбранной папки, PLAY открывает трек, удержание открывает
    лист, INFO листа открывает summary текущего трека; без ошибок.

- **SD: согласование 4-битной шины.**
  - Стоковый HAL после CMD16 переключает карту в 4-bit (ACMD6 arg=2,
    CTYPE=1); наш драйвер работал только в 1-bit, что ограничивало
    скорость чтения при открытии/seek. После выбора карты отправляется
    ACMD6/CMD6 (`SD_CMD6=0x00002546`), при успехе пишется `CTYPE=1` и
    `s_info.bus=4-bit`, иначе сохраняется рабочий 1-bit fallback; в лог
    добавлено `[SD] ready: 4-bit bus, SDHC, 262144 sectors`.
    Подтверждено в эмуляторе (`test_info.py` check), на железе ещё
    требует проверки.

- **Проверка.** Эмулятор T90026/touch: `test_info.py`,
  `test_player_hold.py`, `test_track_switch.py`, `test_resume_pos.py`,
  `test_speed_playback.py`, `test_seek.py`, `test_key_repeat.py`,
  `test_scroll_speed.py`, `test_browser_scroll.py`, `test_ui_settings.py`,
  `test_mp3.py`, `test_persistence.py`, `test_shutdown.py` — PASS; touch
  boot-smoke PASS (`[PANEL] color order=BGR`, main screen ready).
  Превью: `assets/previews/stages/ui-fixes-0460.png` (Settings SCROLL
  SPEED, player sheet с HOME/INFO/SETTINGS, folder summary справа по
  Right). Сборки: T90026 `build-usb-t90026` XIP 1096156 Б, FIRM crc16
  `0x67a0` (loadCrc `0xd796`); touch `build-usb-touch` XIP 1102144 Б,
  FIRM crc16 `0x3341` (loadCrc `0x1a6f`); RAM block 3904 Б. Прошита
  T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK (лог
  `logs/flash-usb-0460-t90026.stdout` и `.out`). Ждём проверки
  на железе: 4-bit SD скорость открытия/seek, быстрый ±10 с seek, смена
  трека удержанием Right без шипения, 1.5–3x Sonic без фриза/сдвига тона,
  отзывчивость листа/паузы, resume позиции после reboot, Right→summary,
  SCROLL SPEED 0.5x–4x.

## 0.45.0 — 2026-12-21

- **Автоскролл выделенного длинного имени в браузере.**
  - В `focus.c/h` добавлен `focus_get_obj()` (текущий объект с
    рамкой фокуса), чтобы браузер знал выбранную строку без отдельной
    регистрации обработчиков.
  - `browser.c` запоминает для каждой строки её name viewport и держит
    таймер 110 мс: после ~1.1 с (10 тиков) выделенное имя плавно едет
    вправо по 1 px/тик, на правом краю стоит ~2 с (18 тиков), затем
    быстро возвращается влево шагом `(max/18)+2` px/тик и начинает
    цикл заново — тот же ритм, что у названия трека на кассете.
  - Полная длина прокрутки считается как `x + lv_obj_get_scroll_right()`
    (в LVGL это остаток до правого края, а не вся ширина), поэтому имя
    доходит до самого конца и показывает последние символы.
  - При смене фокуса, уходе на Back/меню или перестройке списка старая
    строка возвращается в x=0 и состояние сбрасывается. В touch-режиме
    фокуса нет, поэтому там по-прежнему работает ручная прокрутка имени
    пальцем; вертикальный скролл списка не меняется.
  - Новый `tools/test_browser_scroll.py` PASS: длинное имя в первой
    выделенной строке проходит до `x=155 max=155`, ждёт, возвращается
    к началу (кадр совпадает с исходным) и сбрасывается при переходе на
    соседнюю строку; без HardFault. Остальные регрессии (`test_ui_settings.py`,
    `test_mp3.py`, `test_persistence.py`, `test_shutdown.py`) PASS,
    touch boot-smoke PASS.
  - Превью: `assets/previews/stages/ui-fixes-0450.png` (начало, середина
    и правый край с хвостом имени). Сборки: T90026 `build-usb-t90026`
    XIP 1096068 Б, FIRM crc16 `0xe683` (loadCrc `0x4d30`); touch
    `build-usb-touch` XIP 1102300 Б, FIRM crc16 `0xfc12` (loadCrc
    `0x86a0`); RAM block 3904 Б. Прошита T90026 1654784 Б
    `D000:1A1000`, 101 VERIFY OK (лог
    `logs/flash-usb-0450-t90026.stdout` и `.out`). Ждём проверки
    на железе: выделенная длинная строка в браузере прокручивается вправо,
    ждёт на конце и быстро возвращается влево.

## 0.44.0 — 2026-12-21

- **Перезагрузка темы в браузере после смены THEME.**
  - `browser_open()` теперь при `settings_revision() != s_revision`
    вызывает `apply_palette()` до `browser_refresh()`: скрытый браузер
    сохраняет постоянные bar/список/меню, поэтому без этого после смены
    темы в Settings и повторного входа из главного экрана он оставался
    в старых цветах (перекрашивались только пересозданные строки).
  - `browser_resume()` по-прежнему применяет палитру и перестраивает
    строки; `tools/test_ui_settings.py` PASS: повторно открытый браузер
    отличается от старого кадра >1000 пикселей.
- **Настройка RGB/BGR с запоминанием и живой командой MADCTL.**
  - В Settings добавлена строка **RGB/BGR** (рядом с THEME), значение
    `RGB`/`BGR`; нажатие меняет порядок цветов на работающем экране
    через DCS `0x36` (MADCTL bit3) и полностью перерисовывает
    активный экран.
  - Значение `bgr` (0=RGB, 1=BGR) хранится в NV и зеркалируется в
    `0:/settings.ini`; по умолчанию берётся порядок выбранного профиля
    панели: GC9106 (T90026) — **RGB**, ST7735S (touch) — **BGR**.
    `panel_set_bgr()` вызывается после `settings_global_init()` на
    загрузке, поэтому сохранённый порядок восстанавливается до
    отрисовки UI.
  - В эмуляторе модель панели уже трактует MADCTL BGR относительно
    `panel_native_bgr`, поэтому переключение видно на кадре: в
    `tools/test_ui_settings.py` PASS, изменённые пиксели являются
    R↔B-перестановкой старого кадра (9904 пикселя), после reboot с NV
    восстанавливаются `theme=1` и `BGR`. Touch boot-smoke:
    `[PANEL] color order=BGR`, `[UI] main screen ready`, без ошибок.
- **Зависание плеера при старте трека на железе (FatFs и AudioOut).**
  - Причина: `AudioOut` работает на приоритете `tskIDLE_PRIORITY + 3`
    выше MainTask (`+2`) и во время `open_common()` мог прервать
    MainTask посреди операций FatFs (`last.pos`/`last.global`,
    `settings.ini`), после чего оба потока одновременно читали/писали
    один том; FatFs был собран с `FF_FS_REENTRANT 0`, а SD-транзакции
    не защищены. В результате MainTask зависал до
    `lv_scr_load(s_screen)` (звук стартовал ровно, экран плеера не
    открывался), а буфер AudioOut доигрывал и звук пропадал.
  - В `third_party/fatfs/ffconf.h` включён `FF_FS_REENTRANT 1`
    (`FF_FS_TIMEOUT 1000`), в `src/sd_fs.c` реализованы
    `ff_mutex_create/delete/take/give` на FreeRTOS-мьютексе с
    наследованием приоритета (по одному на том `FF_VOLUMES`). Все
    операции FatFs теперь сериализуются между MainTask и AudioOut;
    `tools/test_mp3.py` PASS (MP3 44.1 кГц stereo, 48 кГц выход,
    ~440.7 Гц, без HardFault), `test_persistence.py` и
    `test_shutdown.py` PASS. Требуется проверка на реальном железе:
    старт MP3 больше не должен замораживать MainTask/плеер после
    опустошения буфера.
- **Превью и сборки.** Превью:
  `assets/previews/stages/ui-fixes-0440.png` (Settings RGB/BGR до/после,
  браузер после смены темы). Сборки: T90026 `build-usb-t90026` XIP
  1095548 Б, FIRM crc16 `0x6652` (loadCrc `0xda23`); touch
  `build-usb-touch` XIP 1101788 Б, FIRM crc16 `0x4613` (loadCrc
  `0x4e7f`); RAM block 3904 Б. В сборке также входят исправления
  0.43.0–0.43.3 (PSMP-калибровка, Settings → SHUTDOWN, USB/MP3/UI).
  Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK (лог
  `logs/flash-usb-0440-t90026.stdout` и `.out`). Ждём проверки
  на железе: тема браузера, RGB/BGR и отсутствие зависания плеера при
  старте MP3.

## 0.43.3 — 2026-12-21

- **Сохранение калибровки кнопок на реальном железе (PSMP/NV).**
  - `src/flash_nor.c` переведён в загружаемую в RAM секцию
    `.text.ram_flash` (`0x00804E00..0x00805014`): WREN/RDSR, erase,
    page program и ограниченный опрос WIP выполняются из RAM с
    запрещёнными прерываниями. Раньше код исполнялся из XIP и во время
    `vTaskDelay` уступал планировщику, а реальный P25Q16 не обслуживает
    XIP-выборку во время erase/program; из-за этого запись PSMP не
    доживала до перезагрузки, хотя модель эмулятора проходила.
  - Статус и 256-байтный буфер программирования размещены в постоянной
    внутренней SRAM; в `+0x1C` всегда передаётся валидный RAM-указатель
    (включая command-only WREN/RDSR). Планировщик во время flash-операции
    не вызывается.
  - В эмуляторе `tools/test_persistence.py` PASS: свежая PSMP → BCAL v2
    flags=1 → reboot `[KEYCAL] loaded ... first_run_done=1`, повторная
    калибровка не запрашивается; NV bright=70/volume=23 и зеркало
    `settings.ini` также переживают reboot. Проверка на реальном железе
    требует прошивки этой сборки.
- **Settings → SHUTDOWN на кнопочном T90026.**
  - Кнопка SHUTDOWN получила обработчик `LV_EVENT_CLICKED`: при
    `focus_enabled()` (кнопочная навигация) короткое нажатие Play/Pause
    на выбранной строке вызывает `power_off()`; сенсорный путь с
    удержанием 1 с сохранён.
  - `power_off()` приведён к аппаратной последовательности выключения
    SL6801/YP3: сохраняются NV и `settings.ini`, вызывается
    `board_panel_power_enable()`, backlight=0, затем RAM-резидентная
    `.ram_power` последовательность (`0x00805014..0x00805364`):
    очистка key timers PMU[0x24], `clocks_down` (селекторы, делители,
    PLL), `CPLD[0x60]=1`, `CPLD[0xD8] &= ~0x6`, PMU[0x00] state=0,
    маскирование NVIC/SysTick, `CPLD[0x80]=0xBFF00001`, PMU[0x21] →
    `P+0xB0/P+0xB8`, `CPLD[0xD0]` биты 0 и 3, PMU[0x00] bit3, затем WFI.
    Раньше код лишь снимал бит 1 в `CPLD[0xD8]` и парковался в
    `vTaskDelay`, не армя PMU-секвенсор.
  - При загрузке добавлена `board_power_prepare_shutdown()` (до включения
    подсветки в `panel_power_init()`): тайминги секвенсора PMU/CPLD
    (`board_clock_dividers_init` с ожиданием измерения медленного
    генератора до 20 мс), стоковые порты `CPLD[0xAC/A4/BC]`,
    `PMU[0x20]=0x2F`, `PMU[0x24]` (long-reset 8 с + key timers),
    `PMU[0x00]` (state=run, bit3, сохранение reason bit0).
  - В эмуляторе T90026 `tools/test_shutdown.py` PASS (фокус на SHUTDOWN →
    Play/Pause → `[SETTINGS] shutdown (activate)`, `[POWER] shutdown
    requested`, `PMU off arm: ... P80=0xBFF00001 ... WFI`); трасса MMIO
    подтверждает запись PMU/CPLD-регистров. Touch-сборка собирается и
    проходит boot-smoke (`[UI] main screen ready`, без ошибок).
  - Превью: `assets/previews/stages/ui-fixes-0433.png`.
  - Сборки: T90026 `build-usb-t90026` XIP 1092556 Б, FIRM crc16
    `0x63dd` (loadCrc `0xf8ea`); touch `build-usb-touch` XIP 1098772 Б,
    FIRM crc16 `0xeb70` (loadCrc `0xd70b`). В этой сборке также входят
    все исправления 0.43.0–0.43.2. Прошита на T90026 1654784 Б
    `D000:1A1000`, 101 VERIFY OK (лог
    `logs/flash-usb-0433-t90026.stdout` и `.out`). Ждём
    проверки на железе: после перезагрузки больше нет экрана калибровки,
    Settings → SHUTDOWN выключает устройство.

## 0.43.2 — 2026-12-21

- **Общее время трека на полосе прогресса.** В строке времени теперь
  показывается `текущее/общее` (`0:02/0:30`) тем же пиксельным шрифтом 3×5;
  добавлен светлый глиф `/` (`pixfont_lt_slash.png`), строка расширена до
  `999:59/999:59`. Если длительность неизвестна, показывает только текущее
  время.

## 0.43.1 — 2026-12-21

- **MP3: быстрый старт, ровное воспроизведение и переключение треков.**
  - `audio_mp3_open()` больше не сканирует весь файл через
    `drmp3_get_pcm_frame_count()` при отсутствии Xing/Info-заголовка:
    длительность оценивается по средней скорости потока в трёх точках,
    открытие занимает ~0.17 с вместо зависания (MP3 без Xing 4 с → оценка
    4048 мс).
  - В `audio_out.c` тяжёлый float-ресурсор SpeexDSP 44.1→48 кГц заменён
    линейным интерполятором 16.16 с очередью на 2048 стереокадров;
    задача `AudioOut` поднята выше `MainTask` (приоритет 3), чтобы декодер
    успевал заполнять 21-мс блок DMA во время отрисовки LVGL.
  - `audio_out_stop()` ждёт фактической остановки рабочей задачи (до 2 с)
    вместо прежних 60 мс и только потом освобождает audio-буферы; вместе с
    `audio_close()` это исключает чтение декодера/буферов после
    освобождения при переключении на другой файл и белый шум. Проверено:
    `tools/test_mp3.py` (440.5 Гц, 48 кГц stereo, без HardFault) и переход
    440 Гц → 880 Гц (440 Гц в начале, 880 Гц в конце, без шума).
- **UI плеера и экран выключения.**
  - На полосе прогресса отображается время текущего трека в том же 3×5
    пиксельном шрифте, что нижняя строка кассеты (светлые глифы с тёмной
    тенью: `pixfont_lt_*`, добавлен colon); у названия трека на кассете
    появилась копия-тень со сдвигом 1 px.
  - Короткие/шаблонные названия (`01`, `track 1`, `song 2`, …) получают
    префикс папки: `Album - 01`.
  - Удержание Play/Pause 1 с открывает настройки плеера, продолжающееся
    удержание до 2 с закрывает их и гасит экран (`KEY_ID_POWER_HOLD`);
    после пробуждения открытая панель настроек не остаётся.
  - С экрана настроек плеера убраны горизонтальная и вертикальная полосы
    прокрутки (overlay и sheet не scrollable, scrollbar OFF; подпись
    `PLAYER` убрана, чтобы содержимое помещалось без прокрутки).
  - При выключенном экране остановлены обе LVGL-анимации (фон и кассета),
    `lv_timer_handler()` не вызывается, обновления виджетов от батареи
    отложены; проверено: `[POWER] UI suspended: running animations=0`,
    сырой framebuffer за 1 с не меняется, после wake анимации
    возобновляются и панель настроек закрыта.
- **USB на реальном железе: clock gate / clock tree / PMU / PHY.**
  - В `rcc_peripheral_enable_usb()` добавлена стоковая последовательность
    T90026 0xD65220: `gate_enable(0x23)`, задержка 2000, `clk_enable(9)`,
    `clk_set_parent(0x12, 9)`, `clk_enable(0x12)`, RMW-биты PMU
    `SYS_POWER` bit0 и bit6; `usb_msc_init()` вызывает её, настраивает
    USB-пины (0x0001BF90/0x0001B790) и включает PHY RMW-битом
    `PHY300 |= 0x1000`.  Инициализация картридера и сброс PHY переведены
    на RMW (сохраняется бит PHY enable).  См. `docs/clock-gates.md`.
  - Эмулятор по-прежнему проходит `tools/test_usb_msc.py`; проверка на
    железе требует прошивки.

## 0.43.0 — 2026-12-20

- **USB Mass Storage в порту (MUSB `0x40040000` + BOT/SCSI).**
  - Новый USB-контроллер (EP0 control, EP1 bulk IN `0x81`/OUT `0x01`,
    `POWER.SOFTCONN`, `INTRUSB` SOF/RESET, `FRAME` как heartbeat хоста)
    и стек USB Mass Storage Bulk-Only Transport / SCSI transparent:
    `TEST UNIT READY`, `REQUEST SENSE`, `INQUIRY`, `READ CAPACITY(10)`,
    `READ(10)`, `WRITE(10)`, `MODE SENSE`, `SYNCHRONIZE CACHE`,
    `START STOP UNIT`. Дескрипторы/строки совпадают со стоковым
    T90026 (`301a:2801`, `SMTLINK CARDREADER 1.00`, 64-байтные EP1).
  - При подключении PC (SOF-кадры) показывается экран **USB
    CONNECTION** (без лишней подписи) с двумя кнопками: **Files** /
    **Charge only** (RU: **Файлы** / **Только зарядка**). **Charge only**
    программно отключает `SOFTCONN` и возвращает прежний экран;
    повторное подключение после VBUS-цикла снова показывает вопрос.
    **Files** размонтирует FatFs, переподключает USB и показывает
    заблокированный экран с красной USB-иконкой (`USB CONNECTED` /
    `Data transfer` / `Do not disconnect`): клавиши и касания не меняют
    экран и не управляют плеером.
  - При отключении USB (host detach/VBUS off) определяется по остановке
    `FRAME`, выполняется `sd_fs_reconnect()` — SD-карта заново
    инициализируется и монтируется FatFs, после чего возвращается
    главный экран; браузер снова видит файлы карты.
  - Добавлены `src/usb_msc.c`, `include/usb_msc.h`, `src/usb_ui.c`,
    `include/usb_ui.h`, `include/sd_disk.h`, `sd_fs_unmount()/
    sd_fs_reconnect()`, иконка `assets/images/usb_icon.png`, переводы
    EN/RU; `usb_msc`/`usb_ui` подключены в `Makefile`.
  - Проверено в эмуляторе (T90026 + touch, эмулятор 0.78.1):
    enumeration `301a:2801` EP `81/01` maxp 64; `INQUIRY`, `CAPACITY`
    (`0003ffff00000200`), `TESTUNIT`, `READ 0 1` (совпадает с
    `sd.img`), `WRITE 200000` + `READ 200000 1` (readback и прямой
    образ совпадают); блокировка экрана при нажатии/касании; после
    `USB HOST OFF` карта перемонтирована, браузер показывает 10
    записей. RU-подписи проверены. Добавлен сквозной
    `tools/test_usb_msc.py`; стресс 60 SCSI-команд подряд проходит без
    рассинхронизации BOT после исправления EP1 `TXCSR.TXPKTRDY` (bit 0,
    эмулятор 0.78.1). Превью:
    `assets/previews/stages/usb-msc-0430.png`.
    Сборки: T90026 `build-usb-t90026` XIP 1089284 Б, FIRM crc16
    `0x4170`; touch `build-usb-touch` XIP 1095500 Б, FIRM crc16
    `0x482f`. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
    (`logs/flash-usb-0430-t90026.stdout` и `.out`).

- **Проверка MP3 (`dr_mp3`) end-to-end.** Встроенный `src/audio_mp3.c`
  (FatFs callbacks, длительность, seek, audio s16) проверен на реальном
  MP3 440 Гц stereo 44.1 кГц / 4 с через браузер → плеер → `audio_out`:
  `[AUDIO] open ... rate=44100 ch=2 frames=176400 dur=4000 ms`,
  `[OUT] start 44100 Hz, 2 ch -> 48000 Hz stereo`; захваченный audio —
  48 кГц stereo, ненулевой, тон 440.1 Гц, без HardFault. Добавлен
  `tools/test_mp3.py`; превью:
  `assets/previews/stages/mp3-playback-0430.png`.

## 0.42.3 — 2026-12-20

- **Фокус браузера и исправление зависания при входе в папку.**
  - При открытии браузера, входе в папку и возврате фокус сразу ставится
    на первую строку списка, а если строк нет (пустая папка/нет аудио) —
    на кнопку **Back**. Добавлены `focus_select_obj()` и
    `browser_focus_initial()`; перед пересборкой строк старый фокус
    снимается (`focus_clear`), а раскладка обновляется
    (`lv_obj_update_layout`) до выбора строки.
  - Это устраняет обращение к уже удалённой строке LVGL при следующем
    нажатии: вход в папку/пустую папку и выход из неё больше не приводят
    к HardFault/зависанию (`[FOCUS]` по удалённому объекту давал
    `[ERR] unexpected exception`).
- **Яркость/громкость в Settings без задержки ~1 с.**
  - Зеркальные записи `0:/settings.ini` больше не выполняются синхронно
    внутри каждого шага: изменения копятся в RAM-очереди и пишутся одним
    пакетом при выключении экрана/питания (`settings_flush()`/`settings_tick()`).
    Текст и значение в Settings и OSD обновляются сразу; NV-коммит
    остаётся отложенным (~1.5 с).
  - На загрузке NV теперь приоритетнее `settings.ini` (INI остаётся
    fallback для ключей без NV-записи), поэтому устаревший INI-файл на
    карте не откатывает свежие значения после перезагрузки.
- **Сохранение калибровки кнопок и настроек в PSMP/NV.**
  - `flash_nor.c` теперь выполняет стоковую последовательность SPI NOR:
    `WREN` (`0x80A08106`) → чтение статуса (`0x80E08505`) до `WEL` (bit1)
    → erase (`0x84A09120`) / page program (`0x84A09502`) → чтение статуса
    до окончания `WIP` (bit0). Без `WREN` реальная Puya P25Q16 молча
    игнорировала erase/program, поэтому PSMP-запись калибровки и NV не
    сохранялись; прежняя модель эмулятора этого не проверяла.
  - В эмуляторе (0.77.2) добавлены latch `WEL` и command-only чтение
    статуса/JEDEC; program/erase без `WEL` игнорируются так же, как на
    железе. Старая сборка 0.42.2 в новой модели получает
    `[KEYCAL] PSMP readback mismatch`.
- **Проверки в эмуляторе.** Добавлен `tools/test_persistence.py`:
  первый запуск → калибровка кнопок → BCAL v2 flags=1 в PSMP → reboot без
  повторного запроса; bright=70 / volume=23 в NV, `settings.ini`
  появляется только после blank-экрана, значения переживают reboot,
  устаревший INI не перекрывает NV. Touch-профиль: первый запуск
  keycal+touchcal, обе записи переживают reboot. Браузер: вход в
  `/Audio Books`, вложенную папку, пустую `/record` и выход без
  `[ERR]`/`HANG`. Превью: `assets/previews/stages/ui-fixes-0423.png`.
  Сборки: T90026 `build-full-ui11-t90026` XIP 1073476 Б, FIRM crc16
  `0x984c`; touch `build-full-touch` XIP 1079716 Б, FIRM crc16 `0xa28b`.
  Не прошивалось.

## 0.42.2 — 2026-12-20

- **Анимация кассеты только во время проигрывания.** `player_init()`
  больше не запускает `lv_animimg` сразу: до старта воспроизведения
  показывается статичный первый кадр; `cassette_set_anim(1)` включает
  вращение катушек только в play/resume, а pause/stop/конец очереди
  останавливают анимацию и возвращают первый кадр.
  - Эмулятор T90026: разница кадра в области кассеты за 0,45 с при
    воспроизведении — 285 пикселей (катушки вращаются), на паузе за
    0,55 с — 0 пикселей (полный кадр идентичен), после resume — снова
    282 пикселя. Превью: `assets/previews/stages/ui-fixes-0422.png`.
  - Сборки: T90026 `build-full-ui10-t90026` XIP 1072348 Б, FIRM crc16
    `0x5f3f`; touch `build-full-touch` XIP 1078572 Б, FIRM crc16 `0x2567`.
  - Прошито на T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK:
    первые 62 чанка (`0xD000..0x105000`) записаны за первый проход,
    затем USB-порт завис на `0x105000` (LIBUSB_ERROR_IO); после
    переподключения устройства оставшиеся 39 чанков
    (`0x105000..0x1A1000`) записаны и проверены. Лог:
    `logs/flash-full-ui10-t90026.out` и
    `logs/flash-full-ui10-t90026-part2.out`.

## 0.42.1 — 2026-12-20

- **Кнопочный плеер без транспортных кнопок, нейтральный SETTINGS и
  выравнивание строк браузера.**
  - На кнопочном T90026 скрыты нижние кнопки перемотки prev/next; от
    нижнего ряда остаётся только центральная иконка play/pause как
    индикатор состояния воспроизведения (не кликабельная). Touch-сборка
    сохраняет обе строки кнопок.
  - В листе настроек плеера кнопка глобальных **SETTINGS** больше не
    выделяется цветной рамкой (`accent2`) — обычная рамка как у остальных
    строк; контекстная кнопка **BROWSER/HOME/BACK** остаётся акцентной.
  - В списке браузера содержимое строки (иконка и название) вертикально
    центрировано: 6 px зазора строки разделены по 3 px сверху и снизу,
    поэтому 2 px рамка фокуса больше не касается текста и иконки.
  - Проверено в эмуляторе T90026 (EN/RU) и touch: плеер с одним
    индикатором, лист без выделения SETTINGS, выделенная строка Music /
    Test tone по центру (текст y29..38 при внутренней области y27..40).
    Превью: `assets/previews/stages/ui-fixes-0421.png`.
    Сборки: T90026 `build-full-ui9-t90026` XIP 1072340 Б, FIRM crc16
    `0xcf7a`; touch `build-full-touch` XIP 1078572 Б, FIRM crc16
    `0x2deb`. Не прошивалось.

## 0.42.0 — 2026-12-20

- **Новая кассета, равные иконки, кнопочный плеер и перемотка.**
  - Обработано приложенное изображение кассеты
    (`assets/sources/player_cassette_new_src.jpg`): чёрный фон вырезан в
    альфу (flood-fill), арт обрезан (856x566), из него собран 10-кадровый
    лист 5x2 (242x160, вращение катушек) через
    `tools/process_player_cassette.py`; `player_cassette_blank.png` и
    `player_cassette.png` обновлены. Оверлеи в плеере подогнаны под новую
    разметку: заголовок по центру верхней этикетки (`18,41 92x12`),
    бейдж `FOLDER/PLAYLIST` на нижней полосе.
  - Главный экран: папка, play/resume и шестерёнка теперь одинаковые
    пластины 24x24 (папка сгенерирована `tools/make_folder_icon.py`),
    одинаковый padding 5 px (фокус-бокс 34x34) и общее выравнивание по
    низу; средняя кнопка больше не выглядит крупнее/выше, рамки фокуса
    равноудалены.
  - Кнопочный (не тач) плеер T90026: верхний ряд кнопок (назад, скорость,
    шестерёнка) скрыт. Их функции перенесены в лист настроек плеера,
    открываемый удержанием Play/Pause 1 с (повторное удержание закрывает):
    добавлены переключатель **SPEED** (1.0x..3.0x, скрыт в Music mode) и
    контекстная кнопка **HOME / BROWSER / BACK** (домой/в браузер/назад
    в зависимости от того, откуда открыт плеер). Лист стал корнем фокуса,
    короткое нажатие Play/Pause активирует выбранный пункт. Touch-сборка
    сохраняет верхний ряд и открывает лист по шестерёнке.
  - Перемотка в кнопочном плеере: короткое нажатие Left/Right — ±10 с;
    частые повторные нажатия в ту же сторону ускоряют шаг (+20, +30 с...),
    с ограничением по длине трека; удержание 0.8 с переключает
    предыдущий/следующий трек. Позиция обновляет прогресс-бар, `last.pos`
    и декодер.
  - Добавлены переводы EN/RU: `SPEED`/`СКОРОСТЬ`, `HOME`/`ДОМОЙ`,
    `BROWSER`/`БРАУЗЕР`, `BACK`/`НАЗАД`.
  - Проверено в эмуляторе T90026 и touch (EN/RU): главный экран с тремя
    равными иконками и фокусом, новая кассета и заголовок/бейдж, лист
    плеера (SPEED 1.0x→1.5x, BROWSER/HOME, возврат в браузер/домой),
    RU-подписи, перемотка +10/+20 с, удержание prev/next. Превью:
    `assets/previews/stages/ui-fixes-0420.png`.
    Сборки: T90026 `build-full-ui8-t90026` XIP 1072308 Б, FIRM crc16
    `0x888f`; touch `build-full-touch` XIP 1078572 Б, FIRM crc16
    `0xfad4`. Не прошивалось.

## 0.41.0 — 2026-12-20

- **Настройки, дефолты, OSD, калибровка и фокус.**
  - Селектор размера шрифта скрыт в Settings
    (`SETTINGS_SHOW_FONT_SELECTOR 0`, все слоты сейчас на Mini Pixel-7).
    Пункты Settings переставлены по частоте использования: BRIGHTNESS,
    VOLUME, CLOCK, LANGUAGE, THEME, BACKGROUND, SORT, DEFAULT MODE,
    SCREENSAVER/TIMEOUT/IDLE OFF/IDLE TIME, TOUCH, BUTTONS, DEBUG,
    POWER, VERSION.
  - Дефолты применяются только при отсутствии сохранённого значения в
    NV / `0:/settings.ini`: громкость **20 %** (было принудительно 1 %
    на каждый boot — сброс удалён), яркость **60 %**. Сохранённые
    значения восстанавливаются как есть.
  - `RND` больше не переводится в Settings и в оверлее плеера; префикс
    `VOL`/`ГРОМК.` в OSD заменён иконкой динамика
    (`LV_SYMBOL_VOLUME_MID` из fallback Montserrat 14) + число.
  - Экран калибровки кнопок сокращён до `PRESS:` / `НАЖМИТЕ:` и текущего
    направления; нижняя подсказка `REPEAT: SETTINGS > BUTTONS` удалена.
  - На главном экране увеличены фокус-боксы иконок (padding 8 px для
    папки/шестерёнки, 5 px для play/resume) — рамка фокуса больше не
    сливается с иконкой, центры иконок сохранены.
  - Вертикальная навигация фокуса удерживается в текущей колонке: в
    Clock `+` вниз/вверх ведёт на `+` (без ухода влево к `-` или Back),
    плюс циклически. Остальные экраны сохраняют пространственную
    навигацию.
  - Проверено в эмуляторе T90026 (EN/RU) и touch-сборке: свежий boot
    60 %/20 %, сохранённые 70 %/21 % после перезагрузки, старая
    сохранённая громкость 1 % уважается; EN/RU Settings, RND, Keycal,
    OSD, Clock (фокус `+`), Player/лист, resume-фокус главного экрана.
    Превью: `assets/previews/stages/ui-fixes-0410.png`.
    Сборки: T90026 `build-full-ui7-t90026` XIP 1068840 Б, FIRM crc16
    `0x04cb`; touch `build-full-touch` XIP 1075632 Б, FIRM crc16
    `0xbf15`. Не прошивалось.

## 0.40.5 — 2026-12-20

- **Переход на Mini Pixel-7 + выравнивание заголовков экранов.**
  Все `ui_font_9/10/12/14/16` перегенерированы в 1 bpp из Mini Pixel-7
  (родной размер 15 pt = 20 px, Latin + кириллица + `№`); шрифт добавлен
  в `assets/fonts/`, `tools/gen_ui_font.sh` и README обновлены.
  Заголовки экранов (Settings, Clock, Keycal, Touchcal, Browser, Tools,
  Summary) теперь центрируются по вертикали относительно иконки/плашки
  и по горизонтали по центру экрана (`LV_SIZE_CONTENT` по высоте,
  flex-grow/равные боковые слоты; в Touchcal скрытая кнопка «назад»
  сохраняет слот для центрирования при первом запуске).
  Проверено в эмуляторе EN/RU; превью:
  `assets/previews/stages/ui-fixes-0405.png`.
  Сборки 0.40.5: T90026 `build-full-ui6-t90026` XIP 1069368 Б, FIRM
  crc16 `0x604e`; touch `build-full-touch` XIP 1076160 Б, FIRM crc16
  `0x1b0d`. Прошивка не выполнялась.

## 0.40.4 — 2026-12-20

- **Кнопки с переносом текста растут по высоте.** В подменю браузера
  кнопка теперь имеет высоту по содержимому (`LV_SIZE_CONTENT`,
  минимум 24 px, вертикальные отступы 4 px): если подпись переносится
  на две строки (например, при широком шрифте), вторая строка не
  обрезается, а кнопка становится выше; иконка остаётся по центру
  справа. Проверено в эмуляторе: обычные EN/RU подменю (Tessella)
  выглядят как прежде, тест с переносом `Настройки` (DejaVu 1 bpp)
  показывает выросшую кнопку. Превью:
  `assets/previews/stages/ui-fixes-0404.png`.
  Сборки 0.40.4: T90026 `build-full-ui5c-t90026` XIP 1081528 Б, FIRM
  crc16 `0xba94`; touch `build-full-touch` XIP 1088320 Б, FIRM crc16
  `0x781e`. Прошивка не выполнялась.

## 0.40.3 — 2026-12-20

- **Заголовок браузера переименован в `uSD`.** В корне браузера вместо
  `SD CARD` / `SD КАРТА` теперь показывается `uSD` в обоих языках;
  названия папок/файлов и остальные строки не менялись. Проверено в
  эмуляторе на EN/RU (список, подменю). Превью:
  `assets/previews/stages/ui-fixes-0403.png`.
  Сборки 0.40.3: T90026 `build-full-ui5b-t90026` XIP 1081464 Б, FIRM
  crc16 `0x9a99`; touch `build-full-touch` XIP 1088256 Б, FIRM crc16
  `0x2812`. Прошивка не выполнялась.

## 0.40.2 — 2026-12-20

- **Пиксельный шрифт заменён на Tessella (1 bpp, без сглаживания и
  хинтинга).** Light Pixel-7 на реальном экране выглядел слишком жирным
  и искажал `S`/`M`; Tessella даёт чистые 1 px штрихи, читаемые `S`/`M`
  и кириллицу на пиксельной сетке. В `assets/fonts/` добавлены
  `Tessella10/12/14-cyrillic.ttf` и `OFL.txt` (SIL OFL 1.1).
  Слоты: `ui_font_9/10` ← Tessella10 (12 px em), `ui_font_12` ←
  Tessella12, `ui_font_14` ← Tessella14, `ui_font_16` ← Tessella14
  (14 px em). `tools/gen_ui_font.sh` и README обновлены.
  Проверено в эмуляторе на EN/RU: Settings, CLOCK, Browser/подменю,
  Player/оверлей, OSD, Keycal, Touchcal, Summary, Tools. Превью:
  `assets/previews/stages/ui-fixes-0402.png`.
  Сборки 0.40.2: T90026 `build-full-ui5-t90026` XIP 1081504 Б, FIRM
  crc16 `0xd534`; touch `build-full-touch` XIP 1088288 Б, FIRM crc16
  `0x1ddc`. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
  (`logs/flash-full-ui5-t90026.out`). Ждём проверки на железе:
  читаемость `S`/`M`, тонкие штрихи без жирности, кириллица.

## 0.40.1 — 2026-12-19

- **Подменю браузера: иконки справа, текст слева.** В кнопках подменю
  иконки (`Home`/`Settings`/`Info`) выровнены по правому краю кнопки,
  подписи — по левому (включая `Закрыть`); ширина кнопок 104 px и
  отступы подменю сохранены, текст не пересекается с иконкой и не
  растягивается до скроллбара. Проверено в эмуляторе на EN/RU,
  включая фокус `Info` и примечание с прокруткой. Превью:
  `assets/previews/stages/ui-fixes-0401.png`.
  Сборки 0.40.1: T90026 `build-full-ui4b-t90026` XIP 1070504 Б, FIRM
  crc16 `0x33b7`; touch `build-full-touch` XIP 1077296 Б, FIRM crc16
  `0x32db`. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
  (`logs/flash-full-ui4b-t90026.out`). Ждём проверки на железе:
  иконки справа, текст слева, подписи не обрезаны.

## 0.40.0 — 2026-12-19

- **Выбор языка интерфейса (English / Русский) и переводы.**
  В Settings добавлена строка **LANGUAGE** (English / Русский),
  сохраняется в NV (`lang`) и зеркалится в `0:/settings.ini`
  (`language=0/1`). Добавлен слой `i18n.c/h`: переведены Settings,
  CLOCK, браузер, подменю, плеер (включая бейдж на кассете —
  добавлены кириллические 3×5 глифы в `tools/make_pixel_font.py`),
  оверлей настроек плеера, OSD громкости/маршрута, summary,
  калибровка кнопок и сенсора; имена файлов/папок, форматы и
  технические строки экрана Tools оставлены как есть. Длинные
  подписи Settings переносятся по ширине (`РЕЖИМ ПО УМОЛЧАНИЮ`).
- **Кнопки подменю браузера с иконками.** Иконка выровнена по левому
  краю кнопки, текст центрирован; исходная ширина кнопок 104 px и
  отступы подменю восстановлены (ничего не растягивается до
  скроллбара, текст «Настройки» помещается целиком).
  Проверено в эмуляторе на EN/RU: Settings, CLOCK, Browser/подменю,
  Player/оверлей, OSD, Keycal, Touchcal, Summary, Tools. Превью:
  `assets/previews/stages/ui-fixes-0400.png`.
  Сборки 0.40.0: T90026 `build-full-ui4-t90026` XIP 1070488 Б, FIRM
  crc16 `0x8651`; touch `build-full-touch` XIP 1077280 Б, FIRM crc16
  `0xef41`. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
  (`logs/flash-full-ui4-t90026.out`). Ждём проверки на железе:
  переключение языка и сохранение после перезагрузки, перевод экранов,
  центрирование кнопок подменю, кириллица на бейдже плеера.

## 0.39.1 — 2026-12-19

- **Шрифт интерфейса переведён на пиксельную сетку без сглаживания.**
  Все `ui_font_9/10/12/14/16` перегенерированы в `--bpp 1` (1-битные
  глифы, без anti-aliasing) из пиксельного Light Pixel-7; слоты
  9/10/12/14/16 используют размеры 8/9/10/12/14 px, чтобы сохранить
  прежние метрики строк и ширины элементов. Добавлены кириллица и `№`,
  символы `LV_SYMBOL_*` по-прежнему берутся из fallback Montserrat 14.
  `tools/gen_ui_font.sh` обновлён под новую схему. Проверено в
  эмуляторе на Settings/CLOCK/Tools/браузере и подменю: текст чёткий,
  без серых пикселей сглаживания, сетка 2×2 и экран часов не обрезаются.
  Превью: `assets/previews/stages/ui-fixes-0391.png`.
  Сборки 0.39.1: T90026 `build-full-ui3-t90026` XIP 1065152 Б, FIRM
  crc16 `0xd773`; touch `build-full-touch` XIP 1071936 Б, FIRM crc16
  `0xfe23`. Прошита T90026 1654784 Б `D000:1A1000`, 101 VERIFY OK
  (`logs/flash-full-ui3-t90026.out`).

## 0.39.0 — 2026-12-19

- **T90026: пакет исправлений UI, SD/exFAT, звука с SD и экран часов.**
  - **Обводка фокуса:** рисуется внутри кнопки (`outline_pad=-1`), поэтому
    не обрезается краями экрана/скролл-области и не склеивает вертикально
    соседние кнопки; при переносе фокуса добавлен отступ 4 px, чтобы
    кнопки (например, `CALIBRATE`) не подрезались у края.
  - **Навигация в меню:** Up/Down идут по строкам/пунктам пространственно
    (2×2 шрифты и сетка фонов работают по строкам/колонкам), Left/Right
    двигаются внутри строки; добавлен `focus_move_right()` (раньше Right в
    меню ничего не делал). Left без объекта слева по-прежнему делает Back.
  - **Шрифты:** кнопки 2×2, каждая показывает образец «Aa 10/12/14/16»
    своим реальным шрифтом.
  - **Память экранов:** фокус запоминается для main/Settings/Tools/Clock;
    возврат из Tools/Clock в Settings сохраняет скролл и фокус Settings,
    возврат в main — курсор main; новый вызов Settings сбрасывает скролл
    наверх и забывает фокус.
  - **Tools:** экран построен flex-колонкой на всю высоту (body
    `flex_grow=1`), статусная метка скрыта при пустом тексте и занимает
    место только при результате — чёрной неиспользуемой зоны внизу нет.
  - **Подменю браузера:** при отсутствии скролла кнопки центрируются по
    экрану (и по горизонтали, и по вертикали); при появлении заметки
    меню становится прокручиваемым, кнопки уходят левее скроллбара.
    Пустая заметка скрыта и не фокусируется; непустая доступна фокусом.
  - **SD/exFAT:** в FatFs включён `FF_FS_EXFAT=1` — карта T90026 в exFAT
    теперь монтируется (проверено на чистом exFAT-образе, `[BROWSE] /
    entries=1`), FAT32 по-прежнему монтируется и показывает файлы. При
    ошибке монтирования в лог пишется `[SD] mount failed fr=...`.
  - **Звук с SD:** проверено воспроизведение `Music/Test tone.mp3` (440 Гц,
    44100 Гц, mono 16 бит, 30 с) из браузера: `[MP3] open`, `[OUT] start`,
    `[PLAYER] open`; захват audio не пустой (peak > 0).
  - **Экран часов:** Settings → `CLOCK` показывает текущее `HH:MM` и
    открывает экран настройки часов: строки HOURS/MINUTES с кнопками
    `-`/`+`, изменения сразу пишутся в CPLD RTC (`rtc_datetime_set`,
    секунды обнуляются, дата/день недели сохраняются), Back возвращает в
    Settings на прежнее место. Добавлены `rtc_datetime_get()` и
    `src/clock_ui.c`.
  - Проверено в эмуляторе: смена шрифта 14→10 без зависания, фокус/обводка
    на шрифтовой сетке (Right/Left/Down), калибровка кнопок полностью
    видна, Tools на весь экран + возврат с сохранением скролла/фокуса,
    курсор main после Settings, список SD, центрированное подменю, заметка
    и её фокус, воспроизведение тона с SD, exFAT-карта. Превью:
    `assets/previews/stages/ui-fixes-0390.png`.
  - Сборки 0.39.0: T90026 `build-full-ui2-t90026` XIP 1106744 Б, FIRM
    crc16 `0x3468`; touch `build-full-touch` XIP 1113528 Б, FIRM crc16
    `0x1ac6`.

## 0.38.1 — 2026-12-19

- **T90026: исправлено медленное мигание подсветки (~0,5 с).**
  Единственная дельта от 0.38.0: `rcc_peripheral_enable_pwm()` передавал
  в ROM `clk_set_parent(0x27, ...)` логический аргумент стоковой обёртки
  `0x10` вместо ID источника `0x0A` (24 МГц OSC). Из-за этого в
  `0x400800F4` выставлялся бит4 и PWM3 работал не от 24 МГц: при
  `period=48000` (500 Гц) получался видимый период ~0,5 с. Теперь
  последовательность записи `0x0F4` совпадает со стоком (`0x00`, затем
  `0x01`), PWM3 идёт от 24 МГц; профильные константы T90026 и регулировка
  яркости оставлены как в 0.38.0. Проверено в эмуляторе: трасса PWM/clock
  совпадает со стоком, яркость 60%→70% меняет duty. Сборки 0.38.1:
  T90026 `build-full-pwmclk-t90026` XIP 1099224 Б, FIRM crc16 `0x8de4`;
  touch `build-full-touch` XIP 1106320 Б, FIRM crc16 `0x58de`.

## 0.38.0 — 2026-12-19

- **UI/железо T90026: исправления по 17 пунктам первого запуска.**
  - Фокус в меню теперь меняет фон кнопки (в дополнение к акцентной
    рамке), а выбранный вариант (например, размер шрифта) заливается
    акцентом. `focus_set_root()` ограничивает обход подменю.
  - Исправлено зависание при смене шрифта: пересборка экрана очищает
    фокус, сначала уходит с удаляемого активного экрана и только потом
    удаляет/строит `settings`. Settings всегда открывается сверху.
  - Шрифт/тема/фон: превью фонов в настройках — готовые миниатюры
    28×20 (вместо неработавшего `lv_img_set_zoom`), плитки фокусируемы.
  - Кнопка питания: после `LONG` сбрасывается состояние удержания (если
    PMU не присылает release), следующий короткий/длинный press снова
    будит экран; долгое нажатие на выключенном экране включает его.
  - PSMP/NV: `flash_nor.c` повторяет стоковую последовательность
    контроллера (`+0x08=0x00010005`, бит 26 в `+0x10`, очистка ack,
    задержки завершения program/erase) — калибровка кнопок сохраняется
    между перезагрузками.
  - Яркость: возвращена реальная регулировка PWM3 (профильные константы
    T90026 `0x989D00C4/0x0000DCA7/0x00D401B8`), громкость из Settings
    применяется к `audio_out`.
  - Браузер: сообщения об ошибках с переносом строк и центрированием,
    прокруткой; подменю изолировано от списка, кнопки уже и левее
    скроллбара, заметка «No track opened yet» переносится и доступна
    фокусом.
  - Навигация влево: сначала ищет выделяемый объект слева на экране и
    только при его отсутствии идёт Back. Tools возвращается по Back/Left
    на Settings сверху, кнопки не перекрываются скроллбаром, нижняя
    панель статуса прозрачна.
  - Проверено в эмуляторе: смена шрифта 14→10 без зависания, фон фокуса
    и выбранного шрифта, миниатюры bg1..4, яркость 60%→70% в QOM,
    калибровка+перезагрузка без повторного запроса, long-power→off и
    короткий→wake, левая навигация font12→font10→Back, браузерное
    подменю (фокус только Home/Settings/Info/Close/note), Tools Back и
    верхний скролл Settings. Превью:
    `assets/previews/stages/ui-fixes-0380.png`.
  - Сборки 0.38.0: `build-full-ui-t90026` (XIP 1099224 Б, FIRM crc16
    `0x442a`) и `build-full-touch` (XIP 1106320 Б, FIRM crc16 `0xe31d`).

## 0.37.2 — 2026-12-19

- **T90026: возврат к значениям рабочего FreeRTOS-теста для подсветки.**
  Отменены PWM3-константы из стоковой трассы: снова используются значения
  проверенного `build-dbvol-t90026` — `0x98C100C4 / 0x0000F517 /
  0x00D40160`, `0x9C=0`. Для профиля T90026 при включённой подсветке
  выставляется 100% (`PLAYER_BACKLIGHT_ONLY_100`), как в рабочем тесте;
  0% остаётся выключением. Остальные подсистемы (регистры, SD, звук,
  кнопки, тач) остаются на значениях из удачных тестов.

## 0.37.1 — 2026-12-19

- **T90026: стабильная подсветка (PWM3 profile constants).** При яркости
  ниже 100% подсветка/экран мигали: `backlight.c` использовал конфигурацию
  PWM3 от T90158 (`0x98C100C4/0x0000F517/0x00D40160`). В стоковом T90026
  (`yp3_2.0.43`, трасса эмулятора) значения другие —
  `0x989D00C4/0x0000DCA7/0x00D401B8`. Константы вынесены в
  `player_t90026.h` (`PLAYER_PWM_CFG*`), старый дефолт оставлен для
  T90158.
  - Сборка `build-full-pwm-t90026` (0.37.1): XIP 1093936 Б, FIRM crc16
    `0x0e22`; прошита 1654784 Б `0xD000:0x1A1000`, 101 VERIFY OK.

## 0.37.0 — 2026-12-19

- **T90026: упрощённые кнопки-стрелки и громкость на главном/плеере.**
  - У T90026 нет отдельных кнопок VOL+/VOL−: это четыре стрелки
    (`UP/DOWN` на KADC, `LEFT/RIGHT` на GPIO3.12) плюс POWER/OK. Порог
    `keys_t90026.h` теперь отображает `UP=0x25`, `DOWN=0x45`,
    `LEFT=0x42`, `RIGHT=0x43`; калибровка первого запуска и Settings →
    BUTTONS для профиля T90026 запрашивает `UP`, `DOWN`, `LEFT`, `RIGHT`.
  - На главном экране и экране плеера `UP`/`DOWN` регулируют громкость
    (шаг 1, OSD `VOL N`); в меню они двигают фокус вверх/вниз и громкость
    не меняют. На главном экране `LEFT`/`RIGHT` переключают горизонтальные
    значки; в меню `LEFT` работает как Back.
  - Запись PSMP `BCAL` поднята до версии 2 (v1 игнорируется), чтобы
    несовместимые старые раскладки T90026 не применялись.
  - Проверено в эмуляторе: калибровка UP→DOWN→LEFT→RIGHT → main;
    `UP` даёт `VOL 2`/`VOL 3`, `DOWN` возвращает `VOL 1`; `LEFT/RIGHT`
    двигают фокус по горизонтальным значкам; в браузере `UP/DOWN` только
    навигация, `LEFT` — назад; после перезапуска запись PSMP загружается
    и калибровка пропускается. Превью:
    `assets/previews/stages/t90026-dpad-volume.png`.
  - Сборки 0.37.0: `build-full-dpad-t90026` (XIP 1093936 Б, FIRM crc16
    `0x52d2`, прошита 1654784 Б `0xD000:0x1A1000`, 101 VERIFY OK) и
    `build-full-touch` (XIP 1101344 Б, FIRM crc16 `0xebd6`).

## 0.36.0 — 2026-12-19

- **Этап 136: production-порт T90026, первичная калибровка кнопок/тача и PSMP.**
  - Production-сборка основного UI для T90026 (`PLAYER=t90026`, GC9106,
    key-only) с интегрированными аудио-исправлениями: младшие 12 бит
    `C_CHx_CLK = 0xFFF`, `C_PA_POWER = 0` для T90026 (`CODEC_PA_POWER_ZERO`
    в `player_t90026.h`), стоковая dB-кривая громкости `0..100` в
    `audio_out.c`, старт `V:1`.
  - **Первый запуск:** если в PSMP нет флага первого запуска, открывается
    экран **BUTTONS** с последовательным запросом `VOL+`, `VOL-`, `UP`,
    `DOWN`; коды `{logical, source, keycode}` сохраняются в PSMP (последний
    4 КиБ сектор `0x1FF000`, magic `BCAL`, CRC32) и сразу применяются в
    `keys.c`. После кнопок, если тач-панель определилась, открывается
    существующий экран калибровки тача (без Back); после завершения
    ставится флаг первого запуска.
  - В Settings → **BUTTONS → CALIBRATE** добавлена кнопка повторной
    калибровки кнопок (как для TOUCH); после сохранения экран возвращается
    в настройки.
  - `keys.c` получил runtime-таблицу привязок и режим raw capture;
    `focus.c` теперь обходит элементы в скроллящихся контейнерах
    (`scroll_to_view_recursive`) и не переставляет дочерние виджеты при
    выборе, поэтому нижние пункты Settings доступны с 5-кнопочной
    навигации.
  - Проверено в эмуляторе: полный проход first-run на T90026 (4 кнопки →
    main, повторный запуск пропускает калибровку), на touch-профиле
    (4 кнопки → touch-калибровка → DONE → main), переназначение кнопок
    (свап кодов даёт новое действие), Settings → BUTTONS → CALIBRATE →
    возврат. Превью: `assets/previews/stages/keycal-onboarding.png`.
  - Сборки 0.36.0: `build-full-t90026` (XIP 1093768 Б, FIRM crc16
    `0xb101`) и `build-full-touch` (XIP 1101288 Б, FIRM crc16 `0xa2be`).

## 0.35.0 — 2026-12-05

- **Этап 60: порт на LVGL 8.3.11 (та же ветка, что в стоковой `gui8`).**
  В `third_party/lvgl8` добавлен LVGL 8.3.11; конфиг
  `config/lvgl8/lv_conf.h` (16-битный цвет, 72 КиБ пул по адресу
  `0x00805C00`, тик от FreeRTOS через `lv_tick_custom.h`).
  Сборка: `make LVGL8=1 PANEL=gc9106 BUILD_DIR=build-lvgl8-gc`.
- Драйверы переведены на v8 API: `lv_disp_drv_t`/`lv_disp_draw_buf_t`
  с `full_refresh`, `lv_indev_drv_t`; UI — на `lv_scr_act/lv_scr_load`,
  `lv_img_*`, `lv_btn_*`, `lv_obj_clear_flag`, `lv_txt_get_width`,
  `lv_event_send`, `lv_anim_del` и т.д.
- `tools/gen_images.py` умеет `LVGL8=1`: `lv_img_dsc_t`,
  `LV_IMG_CF_TRUE_COLOR`, для альфы — interleaved RGB565+A8.
- `linker.ld`: `.xip_text` жёстко привязан к `XIP_ORIGIN`; иначе v8-
  раскладка начинала секцию с `0xC0F480`, `xip.bin` терял 0x50 байт
  паддинга и образ при загрузке сдвигался (чёрный экран/цикл).
- Проверено в эмуляторе: главный экран порта (игуана, папка/настройки)
  совпадает с v9-эталоном; превью
  `assets/previews/stages/lvgl8_port_main_2026-12-05.png`.

# Changelog

Формат версии: `major.minor.patch` (см. `include/version.h`).
`minor` — завершённый этап/новая возможность, `patch` — исправление,
`major` — несовместимое изменение (формат SD-настроек, API, раскладка).

## 0.33.0 — 2026-12-04

- **Этап 57: меню TOOLS и дамп со второго ядра.** Settings → DEBUG →
  **TOOLS** открывает отдельный экран с read-only дампами в `/DUMP`:
  `DUMP ROM` (mask ROM `0x0..0x5BFFF`), `DUMP FLASH` (полные 2 МиБ через
  XIP), `CPU1 BANK` (`0x400000..0x4FFFFF`), `CPU1 META` (векторы
  `0x30000600` и RAM `0x400100`), `CPU1 DUMP` и `DUMP ALL`.
- **CPU1 DUMP**: маленький позиционно-независимый payload копируется в
  свободное верхнее окно SRAM, в `0x30000600` пишется вектор контекста 2,
  второе ядро отвечает через общий блок и отдаёт `rom_cpu1.bin` +
  `bank_cpu1.bin` (ROM и банк глазами CPU1). Обмен по 4 КиБ через
  `WFE`/`SEV`, без busy-loop; если ядро не ответило — таймаут 2 с и
  обычная прошивка продолжает работу.
- ROM-дамп уменьшен до реальных `0x5C000`: окно `0x5C000..0x5FFFF`
  использует ROM-аллокатор, из-за него два дампа одного чипа отличались.
- Эмулятор: контекст-блок `0x30000600` теперь общий для CPU0/CPU1, а
  запаркованный CPU1 просыпается на нестандартный вектор (модель
  отсутствующего hardware release); stock-профиль не меняется.

## 0.34.0 — 2026-11-15

- **Этап 58**: определение тачскрина по chip id CST816x (0xA8) и режим
  входа AUTO/ON/OFF в настройках (`touch_mode` в `[touch]`). Без панели
  (или принудительно OFF) включается 5-кнопочная навигация: тач-индев не
  создаётся, на главном по умолчанию выбран пункт «папка».
- Прошивка второго плеера (5 кнопок, без тача) собрана на его стоковом
  дампе и записана в диапазон 0xE000..0x1FC000 (загрузчик и PSMP не
  тронуты), блоки проверены по CRC.

## 0.33.0 — 2026-11-15

- **Этап 57**: управление кнопками для плеера без тачскрина (5 кнопок:
  Forward/Backward/Play-Pause/M/V). Фокус-навигация по кликабельным
  элементам экрана с обводкой, Play активирует выбранное, на главном по
  умолчанию выбрана папка; на плеере Play — play/pause, долгое удержание
  открывает настройки книги; Vol+ в меню работает как «назад», в
  остальных местах Vol± — громкость.

## 0.32.1 — 2026-11-15

- Фоновое переключение трека больше не выдёргивает экран плеера: при
  авто-переходе (конец трека, NEXT/PREV) экран не переключается, если
  пользователь в браузере/настройках.
- Ожидание DMA кадра ограничено коротким спин-циклом (эмулятор снова
  работает на полной частоте кадров).
- `tools/screens.py`: тестовые треки удлинены до 30 с (фоновое
  воспроизведение не перескакивает посреди сценария), медленные drag'и
  (`drag_slow`) для воспроизводимого скролла в калибратор.

## 0.32.0 — 2026-11-15

- **Этап 56**: таймер сна из шита плеера теперь виден на главном экране —
  под часами идёт обратный отсчёт `☾ MM:SS` (пиксельный шрифт, новый
  глиф луны), обновляется раз в секунду и скрывается, когда таймер
  выключен или сработал.

## 0.31.0 — 2026-11-15

- Исправлено: при 100 % заряда показывалось `00 %` (у сотен не было
  картинки).
- Кассета: на паузе анимация выключается, остаётся первый кадр; при
  воспроизведении крутится снова.
- Анимация игуаны на главном замедлена в 3 раза (~1.3 fps).
- `panel_flush_full()` ждёт завершения DMA кадра — устраняет мерцание
  (игуана/кнопки пропадали), когда LVGL успевал перерисовать буфер.
- Back из плеера возвращает в браузер или на главный экран (если плеер
  открыт кнопкой play/pause с главного).
- Шестерёнка в плеере: шит **SLEEP** (15/30/45/60 мин), **BACKGND**
  (RND/BG1..4/BLACK), **SETTINGS** вместо заглушки «Settings: TODO».

## 0.30.0 — 2026-11-15

- **Этап 54**: переключение трека на ходу. Пока играет один файл, из
  браузера или сводки можно выбрать другой (в другой папке или
  плейлисте): позиция уходящего трека сохраняется по правилам книги
  (`позиция − 10 с`, иначе 0), для music-папки — не сохраняется, новый
  трек стартует сразу. PLAY в сводке папки/плейлиста работает так же.
- `audio_seek_ms()` продолжает счётчик позиции от цели seek, поэтому
  `last.pos` и полоса прогресса совпадают с реальной позицией.

## 0.29.0 — 2026-11-15

- **Этап 53**: плеер работает в фоне — выход из экрана плеера не
  останавливает трек, кнопка на главном меняется на **pause**, пока идёт
  воспроизведение, и открывает гуи плеера при нажатии; play снимает
  паузу. Треки переключаются сами по концу потока (M3U или папка), даже
  без открытого гуи; на последнем — стоп и очистка `last.global`.
- Пауза реализована в выводе: DMA идёт тишиной, декодер стоит.
- Полоса прогресса плеера следует реальной позиции декодера.

## 0.28.0 — 2026-11-15

- **Этап 52**: пауза в режиме книги сохраняет позицию минус 10 секунд
  (если прослушано больше 10 с), иначе `0:00` — при возврате к книге
  последние секунды переслушиваются. В режиме Music пауза позицию не
  трогает.

## 0.27.1 — 2026-11-15

- Бейдж `FOLDER/PLAYLIST i/N` на кассете: к пиксельному тексту добавлена
  1 px лавандовая тень (`0xC2,0x9A,0xE4`) — на светлой полосе тёмная
  тень не читалась, magenta и белая выглядели как неон.

## 0.27.0 — 2026-11-15

- **Этап 51**: калибровка тача. В глобальных настройках появилась секция
  **TOUCH** (CALIBRATE / RESET), калибратор показывает 4 цели по очереди
  и по ним считает коэффициенты аффинного преобразования на ось (Q10).
- Коэффициенты сохраняются в `[touch]` файла `0:/settings.ini`
  (`touch_cal`, `touch_ax/bx/ay/by`), применяются драйвером CST816D
  сразу и после перезагрузки; RESET возвращает штатное отображение.

## 0.26.0 — 2026-11-15

- **Этап 50**: на главном экране часы переехали в левый верхний угол,
  справа показывается заряд батареи (3x5 пиксельные цифры + `%`) и
  молния, пока подключён кабель.
- `src/battery.c`: PMU `0x2E` → мВ → проценты по стоковой таблице
  (0xD47300, шкала 0..365); заряд обновляется раз в минуту вместе с
  часами, событие vbus in/out (`0x30`) обрабатывается сразу.
- `src/pmu.c`: протокол CPLD/PMU вынесен из `keys.c` в общий модуль.
- Новые глифы `main_clock_percent`, `main_battery_bolt`.

## 0.25.4 — 2026-11-15

- Главный экран: папка и шестерёнка — просто иконки без плашек
  (кликабельные `lv_label`), центры прежние, клик-зона +8 px, нажатие
  приглушает иконку.

## 0.25.3 — 2026-11-15

- Главный экран: кнопка resume — сам спрайт play, без подложки-кнопки
  (как PLAY в сводке); клик-зона +4 px, нажатие приглушает спрайт.

## 0.25.2 — 2026-11-15

- **Этап 49.5**: полный stock-инициализатор кодека `src/codec.c`.
  Клоки (`0x40009100` + таблица 512 Б), rate code 7 (48 кГц), stereo,
  9-битные громкости `0x40009138/58/78` = `0x1FF` (громкость остаётся
  софт-gain, как в оригинале), DAC `0x40009200`/`0x40009208`,
  power-sequencer каналов и PA `0x40009020` (0 при наушниках).
  `codec_init()` на старте, `codec_open()`/`codec_close()` — при
  открытии/закрытии трека, `codec_route()` — по джеку.

## 0.25.1 — 2026-11-15

- Сбор банков для CPU1 выделен из этапа 46 в отдельный документ
  **`PLAN_BANKS.md`**: какие регионы (`0x00400000`+2 МиБ, high-alias
  `0x01000000`+2 МиБ, векторы `0x30000600`, RAM `0x00400100`) и в каком
  порядке снимать **до** запуска второго ядра.

## 0.25.0 — 2026-11-15

- **Вывод звука** (этап 49): декодер → speed-ступень → ресемплинг в
  48 кГц → stereo int16 → generic DMA ch0 → codec `0x4000910C`, как в
  стоковом `audio0`. Громкость применяется как gain, моно дублируется в
  стерео, задача `AudioOut` работает отдельно от UI.
- Проверено в эмуляторе с файловым audio-chardev: захвачен тон 440 Гц,
  пик 9599 при громкости 80%, потерь 1,7% (квантование модели).

## 0.24.0 — 2026-11-15

- **Глобальный lastpos и кнопка resume** (этап 48): `0:/last.global`
  хранит тип (папка/плейлист), режим, позицию, папку, плейлист и файл;
  пишется при открытии/seek/закрытии и читается на старте.
- На главном экране между папкой и настройками появилась кнопка **play**
  (спрайт плеера); она видна только когда запись есть, и резюмирует
  файл/трек плейлиста в сохранённом режиме.
- Стоп в конце папки или плейлиста (NEXT на последнем) удаляет
  `last.global` — кнопка исчезает.

## 0.23.0 — 2026-11-15

- **Суммарные LENGTH и SIZE в сводке** (этап 47): для папки считаются
  только аудиофайлы верхнего уровня (без подпапок), для плейлиста —
  только его треки. Пока значения считаются, поверх сводки показывается
  оверлей **LOADING...**.
- Длительность берётся из дешёвой MP3-оценки, иначе открывается декодер;
  если формат неизвестен, сумма помечается `~`.

## 0.22.0 — 2026-11-15

- **DUMP ROM в настройках** (этап 46): раздел DEBUG → кнопка DUMP ROM
  пишет на SD `0:/DUMP/rom_00000000.bin` (mask ROM, 384 КиБ) и
  `0:/DUMP/bank_00400000.bin` (банк CPU1, 384 КиБ) чанками по 4 КиБ;
  под кнопкой показывается результат и время.
- Запуск задачи на CPU1 для дампа «изнутри» второго ядра пока
  невозможен: банк-код отсутствует, CPU1 уходит в HardFault
  (`emulator/docs/bank-00400000.md` §7); кнопка честно пишет причину в
  лог и дампит CPU0-видимое окно.

## 0.21.2 — 2026-11-15

- План канарейки SRAM на железе вынесен из `PLAN.md` в отдельный
  `PLAN_CANARY.md` (окна LVGL/верхнее/heap, `make CANARY=1`, сценарий,
  критерии PASS/FAIL). В основном плане остался указатель.

## 0.21.1 — 2026-11-15

- Из меню браузера убран **Test write**: запись `settings.ini` уже
  работает сама (её использует смена режима папки), а пункт был
  диагностическим. В меню остались **Home, Settings, Info, Close**.

## 0.21.0 — 2026-11-15

- **Скорость в режиме Music** (этап 45): в Music (override папки или
  DEFAULT MODE) кнопка скорости скрыта, сохранённая скорость не
  применяется — трек играет на 1.0×. В Book кнопка видна и `speed=`
  из `settings.ini` работает.
- Исправлено: скорость применялась до `audio_open()` и терялась;
  теперь DSP-ступень настраивается сразу после открытия кодека.

## 0.20.0 — 2026-11-15

- **Скорость проигрывания** (этап 44): Sonic (Apache-2.0) для 1.5× и
  2.0× (без изменения тона) и SpeexDSP resampler (BSD-3) для 2.5× и
  3.0×; кнопка в шапке плеера переключает 1.0 → 1.5 → 2.0 → 2.5 → 3.0 →
  1.0, значение хранится в `settings.ini` папки.
- DSP-ступень встроена в общий `audio_read_s16()`, так что скорость
  применяется ко всем кодекам; буферы из RTOS-heap, без утечек.
- Boot-selftest (по флагу) подтвердил сжатие потока: 44 100 кадров →
  29 080 (1.5×), 21 807 (2.0×), 17 640 (2.5×), 14 700 (3.0×).

## 0.19.0 — 2026-11-15

- **DEFAULT MODE в настройках** (этап 43): глобальный переключатель
  Audiobook / Music подписан явно (`DEFAULT MODE`) и работает как
  значение по умолчанию для папок/плейлистов без override.
- В режиме **Music** `last.pos` не используется при запуске трека —
  воспроизведение всегда с 0:00 (при этом сама позиция сохраняется и
  используется, если вернуться в Audiobook).

## 0.18.0 — 2026-11-15

- **Сводка плейлиста как папки** (этап 42): для `.m3u`/`.m3u8` —
  заголовок `PLAYLIST`, строки SIZE, FILES (число треков), MODE,
  RESET POS и путь; кнопка PLAY открывает плейлист, RESET POS чистит
  `last.pos` во всех папках его треков.

## 0.17.1 — 2026-11-15

- **PLAY в сводке папки**: кнопка сдвинута левее (x=92, правый край
  116) — до скроллбара (x=119) остаётся 3 px, он больше не рисуется под
  кнопкой; имя папки переносится по 84 px.

## 0.17.0 — 2026-11-15

- **RESET POS в сводке папки** (этап 41): удаляет `last.pos` (и `.bak`)
  этой папки. После сброса PLAY открывает первый аудиофайл, а треки
  начинают с 0:00.

## 0.16.1 — 2026-11-15

- **PLAY в сводке папки** — теперь квадратная кнопка 24×24 со спрайтом
  play из плеера, справа от названия папки (x=96, y=28); текстовая
  кнопка из тела сводки убрана. Имя переносится по 88 px, скроллбар
  кнопку не перекрывает.

## 0.16.0 — 2026-11-15

- **Всегда продолжаем с `last.pos`** (этап 40): файлы и треки плейлистов
  открываются с сохранённой позиции независимо от режима Music/Book.
  Music-режим больше не начинает с 0:00.
- **Правка этапа 38**: номер трека на кассете теперь тёмный
  (`0x2A1838`, как подпись на кассете) и без тени — читается на светлой
  полосе; шрифт перегенерирован (`tools/make_pixel_font.py`).

## 0.34.0 — 2026-11-15

- **Этап 58**: определение тачскрина по chip id CST816x (0xA8) и режим
  входа AUTO/ON/OFF в настройках (`touch_mode` в `[touch]`). Без панели
  (или принудительно OFF) включается 5-кнопочная навигация: тач-индев не
  создаётся, на главном по умолчанию выбран пункт «папка».
- Прошивка второго плеера (5 кнопок, без тача) собрана на его стоковом
  дампе и записана в диапазон 0xE000..0x1FC000 (загрузчик и PSMP не
  тронуты), блоки проверены по CRC.

## 0.33.0 — 2026-11-15

- **Этап 57**: управление кнопками для плеера без тачскрина (5 кнопок:
  Forward/Backward/Play-Pause/M/V). Фокус-навигация по кликабельным
  элементам экрана с обводкой, Play активирует выбранное, на главном по
  умолчанию выбрана папка; на плеере Play — play/pause, долгое удержание
  открывает настройки книги; Vol+ в меню работает как «назад», в
  остальных местах Vol± — громкость.

## 0.32.1 — 2026-11-15

- Фоновое переключение трека больше не выдёргивает экран плеера: при
  авто-переходе (конец трека, NEXT/PREV) экран не переключается, если
  пользователь в браузере/настройках.
- Ожидание DMA кадра ограничено коротким спин-циклом (эмулятор снова
  работает на полной частоте кадров).
- `tools/screens.py`: тестовые треки удлинены до 30 с (фоновое
  воспроизведение не перескакивает посреди сценария), медленные drag'и
  (`drag_slow`) для воспроизводимого скролла в калибратор.

## 0.32.0 — 2026-11-15

- **Этап 56**: таймер сна из шита плеера теперь виден на главном экране —
  под часами идёт обратный отсчёт `☾ MM:SS` (пиксельный шрифт, новый
  глиф луны), обновляется раз в секунду и скрывается, когда таймер
  выключен или сработал.

## 0.31.0 — 2026-11-15

- Исправлено: при 100 % заряда показывалось `00 %` (у сотен не было
  картинки).
- Кассета: на паузе анимация выключается, остаётся первый кадр; при
  воспроизведении крутится снова.
- Анимация игуаны на главном замедлена в 3 раза (~1.3 fps).
- `panel_flush_full()` ждёт завершения DMA кадра — устраняет мерцание
  (игуана/кнопки пропадали), когда LVGL успевал перерисовать буфер.
- Back из плеера возвращает в браузер или на главный экран (если плеер
  открыт кнопкой play/pause с главного).
- Шестерёнка в плеере: шит **SLEEP** (15/30/45/60 мин), **BACKGND**
  (RND/BG1..4/BLACK), **SETTINGS** вместо заглушки «Settings: TODO».

## 0.30.0 — 2026-11-15

- **Этап 54**: переключение трека на ходу. Пока играет один файл, из
  браузера или сводки можно выбрать другой (в другой папке или
  плейлисте): позиция уходящего трека сохраняется по правилам книги
  (`позиция − 10 с`, иначе 0), для music-папки — не сохраняется, новый
  трек стартует сразу. PLAY в сводке папки/плейлиста работает так же.
- `audio_seek_ms()` продолжает счётчик позиции от цели seek, поэтому
  `last.pos` и полоса прогресса совпадают с реальной позицией.

## 0.29.0 — 2026-11-15

- **Этап 53**: плеер работает в фоне — выход из экрана плеера не
  останавливает трек, кнопка на главном меняется на **pause**, пока идёт
  воспроизведение, и открывает гуи плеера при нажатии; play снимает
  паузу. Треки переключаются сами по концу потока (M3U или папка), даже
  без открытого гуи; на последнем — стоп и очистка `last.global`.
- Пауза реализована в выводе: DMA идёт тишиной, декодер стоит.
- Полоса прогресса плеера следует реальной позиции декодера.

## 0.28.0 — 2026-11-15

- **Этап 52**: пауза в режиме книги сохраняет позицию минус 10 секунд
  (если прослушано больше 10 с), иначе `0:00` — при возврате к книге
  последние секунды переслушиваются. В режиме Music пауза позицию не
  трогает.

## 0.27.1 — 2026-11-15

- Бейдж `FOLDER/PLAYLIST i/N` на кассете: к пиксельному тексту добавлена
  1 px лавандовая тень (`0xC2,0x9A,0xE4`) — на светлой полосе тёмная
  тень не читалась, magenta и белая выглядели как неон.

## 0.27.0 — 2026-11-15

- **Этап 51**: калибровка тача. В глобальных настройках появилась секция
  **TOUCH** (CALIBRATE / RESET), калибратор показывает 4 цели по очереди
  и по ним считает коэффициенты аффинного преобразования на ось (Q10).
- Коэффициенты сохраняются в `[touch]` файла `0:/settings.ini`
  (`touch_cal`, `touch_ax/bx/ay/by`), применяются драйвером CST816D
  сразу и после перезагрузки; RESET возвращает штатное отображение.

## 0.26.0 — 2026-11-15

- **Этап 50**: на главном экране часы переехали в левый верхний угол,
  справа показывается заряд батареи (3x5 пиксельные цифры + `%`) и
  молния, пока подключён кабель.
- `src/battery.c`: PMU `0x2E` → мВ → проценты по стоковой таблице
  (0xD47300, шкала 0..365); заряд обновляется раз в минуту вместе с
  часами, событие vbus in/out (`0x30`) обрабатывается сразу.
- `src/pmu.c`: протокол CPLD/PMU вынесен из `keys.c` в общий модуль.
- Новые глифы `main_clock_percent`, `main_battery_bolt`.

## 0.25.4 — 2026-11-15

- Главный экран: папка и шестерёнка — просто иконки без плашек
  (кликабельные `lv_label`), центры прежние, клик-зона +8 px, нажатие
  приглушает иконку.

## 0.25.3 — 2026-11-15

- Главный экран: кнопка resume — сам спрайт play, без подложки-кнопки
  (как PLAY в сводке); клик-зона +4 px, нажатие приглушает спрайт.

## 0.25.2 — 2026-11-15

- **Этап 49.5**: полный stock-инициализатор кодека `src/codec.c`.
  Клоки (`0x40009100` + таблица 512 Б), rate code 7 (48 кГц), stereo,
  9-битные громкости `0x40009138/58/78` = `0x1FF` (громкость остаётся
  софт-gain, как в оригинале), DAC `0x40009200`/`0x40009208`,
  power-sequencer каналов и PA `0x40009020` (0 при наушниках).
  `codec_init()` на старте, `codec_open()`/`codec_close()` — при
  открытии/закрытии трека, `codec_route()` — по джеку.

## 0.25.1 — 2026-11-15

- Сбор банков для CPU1 выделен из этапа 46 в отдельный документ
  **`PLAN_BANKS.md`**: какие регионы (`0x00400000`+2 МиБ, high-alias
  `0x01000000`+2 МиБ, векторы `0x30000600`, RAM `0x00400100`) и в каком
  порядке снимать **до** запуска второго ядра.

## 0.25.0 — 2026-11-15

- **Вывод звука** (этап 49): декодер → speed-ступень → ресемплинг в
  48 кГц → stereo int16 → generic DMA ch0 → codec `0x4000910C`, как в
  стоковом `audio0`. Громкость применяется как gain, моно дублируется в
  стерео, задача `AudioOut` работает отдельно от UI.
- Проверено в эмуляторе с файловым audio-chardev: захвачен тон 440 Гц,
  пик 9599 при громкости 80%, потерь 1,7% (квантование модели).

## 0.24.0 — 2026-11-15

- **Глобальный lastpos и кнопка resume** (этап 48): `0:/last.global`
  хранит тип (папка/плейлист), режим, позицию, папку, плейлист и файл;
  пишется при открытии/seek/закрытии и читается на старте.
- На главном экране между папкой и настройками появилась кнопка **play**
  (спрайт плеера); она видна только когда запись есть, и резюмирует
  файл/трек плейлиста в сохранённом режиме.
- Стоп в конце папки или плейлиста (NEXT на последнем) удаляет
  `last.global` — кнопка исчезает.

## 0.23.0 — 2026-11-15

- **Суммарные LENGTH и SIZE в сводке** (этап 47): для папки считаются
  только аудиофайлы верхнего уровня (без подпапок), для плейлиста —
  только его треки. Пока значения считаются, поверх сводки показывается
  оверлей **LOADING...**.
- Длительность берётся из дешёвой MP3-оценки, иначе открывается декодер;
  если формат неизвестен, сумма помечается `~`.

## 0.22.0 — 2026-11-15

- **DUMP ROM в настройках** (этап 46): раздел DEBUG → кнопка DUMP ROM
  пишет на SD `0:/DUMP/rom_00000000.bin` (mask ROM, 384 КиБ) и
  `0:/DUMP/bank_00400000.bin` (банк CPU1, 384 КиБ) чанками по 4 КиБ;
  под кнопкой показывается результат и время.
- Запуск задачи на CPU1 для дампа «изнутри» второго ядра пока
  невозможен: банк-код отсутствует, CPU1 уходит в HardFault
  (`emulator/docs/bank-00400000.md` §7); кнопка честно пишет причину в
  лог и дампит CPU0-видимое окно.

## 0.21.2 — 2026-11-15

- План канарейки SRAM на железе вынесен из `PLAN.md` в отдельный
  `PLAN_CANARY.md` (окна LVGL/верхнее/heap, `make CANARY=1`, сценарий,
  критерии PASS/FAIL). В основном плане остался указатель.

## 0.21.1 — 2026-11-15

- Из меню браузера убран **Test write**: запись `settings.ini` уже
  работает сама (её использует смена режима папки), а пункт был
  диагностическим. В меню остались **Home, Settings, Info, Close**.

## 0.21.0 — 2026-11-15

- **Скорость в режиме Music** (этап 45): в Music (override папки или
  DEFAULT MODE) кнопка скорости скрыта, сохранённая скорость не
  применяется — трек играет на 1.0×. В Book кнопка видна и `speed=`
  из `settings.ini` работает.
- Исправлено: скорость применялась до `audio_open()` и терялась;
  теперь DSP-ступень настраивается сразу после открытия кодека.

## 0.20.0 — 2026-11-15

- **Скорость проигрывания** (этап 44): Sonic (Apache-2.0) для 1.5× и
  2.0× (без изменения тона) и SpeexDSP resampler (BSD-3) для 2.5× и
  3.0×; кнопка в шапке плеера переключает 1.0 → 1.5 → 2.0 → 2.5 → 3.0 →
  1.0, значение хранится в `settings.ini` папки.
- DSP-ступень встроена в общий `audio_read_s16()`, так что скорость
  применяется ко всем кодекам; буферы из RTOS-heap, без утечек.
- Boot-selftest (по флагу) подтвердил сжатие потока: 44 100 кадров →
  29 080 (1.5×), 21 807 (2.0×), 17 640 (2.5×), 14 700 (3.0×).

## 0.19.0 — 2026-11-15

- **DEFAULT MODE в настройках** (этап 43): глобальный переключатель
  Audiobook / Music подписан явно (`DEFAULT MODE`) и работает как
  значение по умолчанию для папок/плейлистов без override.
- В режиме **Music** `last.pos` не используется при запуске трека —
  воспроизведение всегда с 0:00 (при этом сама позиция сохраняется и
  используется, если вернуться в Audiobook).

## 0.18.0 — 2026-11-15

- **Сводка плейлиста как папки** (этап 42): для `.m3u`/`.m3u8` —
  заголовок `PLAYLIST`, строки SIZE, FILES (число треков), MODE,
  RESET POS и путь; кнопка PLAY открывает плейлист, RESET POS чистит
  `last.pos` во всех папках его треков.

## 0.17.1 — 2026-11-15

- **PLAY в сводке папки**: кнопка сдвинута левее (x=92, правый край
  116) — до скроллбара (x=119) остаётся 3 px, он больше не рисуется под
  кнопкой; имя папки переносится по 84 px.

## 0.17.0 — 2026-11-15

- **RESET POS в сводке папки** (этап 41): удаляет `last.pos` (и `.bak`)
  этой папки. После сброса PLAY открывает первый аудиофайл, а треки
  начинают с 0:00.

## 0.16.1 — 2026-11-15

- **PLAY в сводке папки** — теперь квадратная кнопка 24×24 со спрайтом
  play из плеера, справа от названия папки (x=96, y=28); текстовая
  кнопка из тела сводки убрана. Имя переносится по 88 px, скроллбар
  кнопку не перекрывает.

## 0.16.0 — 2026-11-15

- **`last.pos` и режимы** (этап 40): Book продолжает с сохранённой
  позиции; Music начинает трек с 0:00. PLAY в сводке папки в обоих
  режимах открывает последний игравшийся файл (в Music — с нуля).
- **Исправлено**: создание `settings.ini` при смене режима папки больше
  не перезаписывает `last.pos` (раньше смена MODE обнуляла позицию).
- **Правка этапа 38**: номер трека на кассете теперь тёмный
  (`0x2A1838`, как подпись на кассете) и без тени — читается на светлой
  полосе; шрифт перегенерирован (`tools/make_pixel_font.py`).

## 0.15.0 — 2026-11-15

- **Сводка папки: FILES + PLAY** (этап 39): показывается количество
  аудиофайлов верхнего уровня; кнопка **PLAY** открывает последний
  игравшийся файл папки (`last.pos`, слот 0), иначе первый аудиофайл;
  при 0 файлов кнопка скрыта.
- **`last.pos` стал MRU**: открытие трека помечает его первым в списке
  (позиция сохраняется), закрытие плеера сохраняет текущую позицию.
- **Правка этапа 38**: номер трека на кассете поднят на 4 px
  (`BADGE_Y` 85 → 81), фон плашки убран — текст прозрачный.

## 0.14.0 — 2026-11-15

- **Номер трека переехал на кассету** (этап 38): убран бейдж `i/N`
  между кнопкой «назад» и скоростью. Новый текст рисуется пиксельным
  шрифтом 3×5 «как у часов» (`tools/make_pixel_font.py`, 38 глифов
  A-Z/0-9//), по центру кассеты (18,85,100,8), с префиксом
  `PLAYLIST` / `FOLDER` и тёмной подложкой для читаемости.
- Шрифт обновляется при открытии трека и переключении NEXT/PREV;
  без списка бейдж скрыт.

## 0.13.3 — 2026-11-15

- **Плейлисты не попадают в список папки при обычном воспроизведении**:
  `playlist_load_folder()` явно отбрасывает `.m3u`/`.m3u8`, поэтому NEXT
  с обычного файла перескакивает плейлист и открывает следующий
  аудиофайл, а в конце списка — стоп. Проверено на папке
  `A.mp3 / B playlist.m3u / C.mp3`: в списке 2 трека, A → C → стоп.

## 0.13.2 — 2026-11-15

- **Стрелка у длинных имён**: снова `LV_SYMBOL_RIGHT` (как у кнопки
  «назад»), но уменьшенный через `transform_scale` 170/256 (~66%) и
  сдвинутый на +1 px: ink 4×8, центр 59.5 совпадает с центром текста.
  Слот 6 px. Превью: `assets/previews/stages/chevron_centered.png`.

## 0.13.1 — 2026-11-15

- **Стрелка у длинных имён**: текстовый `>` шрифтом 9 (5 px вместо
  8 px у символа), `translate_y=+1` — ink-центр стрелки совпал с
  центром текста (59.5 против 56.0 раньше). Сравнение «до/после»:
  `assets/previews/stages/chevron_centered.png`.

## 0.13.0 — 2026-11-15

- **Узкая стрелка прокрутки имени** (этап 37): в браузере вместо
  текстового `>` теперь тот же символ, что у кнопки «назад»
  (`LV_SYMBOL_RIGHT`), шрифтом 9 и шириной 8 px вместо 10 px со
  шрифтом 14. Длинным именам достаётся больше места.
- Ширина/глиф/шрифт стрелки вынесены в дефайны
  (`BROWSE_CHEV_W`, `BROWSE_CHEV_GLYPH`, `BROWSE_CHEV_SMALL`), чтобы
  варианты можно было сравнивать сборкой.
## 0.12.0 — 2026-11-15

- **Меню браузера** (этап 35): пункт **Main screen** стал **Home**,
  появилась кнопка **Info** — сводка последнего открытого трека (без
  трека показывает подсказку). Меню скроллируется (5 кнопок + заметка),
  прокрутка сбрасывается при открытии, заметки прокручиваются в вид.
- **Режимы Music/Book** (этап 36): глобальная настройка **MODE** в
  Settings (по умолчанию Audiobook). В сводке папки/плейлиста — строка
  **MODE** с override (Default → Book → Music), которая хранится в
  `settings.ini` папки или в `<playlist>.m3u.mode` и перекрывает
  глобальный режим.
- **Book** продолжает воспроизведение с `last.pos`, **Music** всегда
  начинает трек с 0:00; override применяется при следующем открытии
  папки/плейлиста.

## 0.11.0 — 2026-11-15

- **SHUTDOWN по удержанию** (этап 34): кнопка в настройках больше не
  выключает устройство от случайного тапа. Нужно удержание **1 с**;
  пока палец на кнопке, подпись меняется на `HOLD 1s`, отпускание
  раньше времени отменяет выключение и пишет лог.
- `tools/screens.py`: сцена «SHUTDOWN — удержание» и поддержка
  press/release в сценариях.
## 0.10.0 — 2026-11-15

- **Сортировка файлов** (этап 33): настройка **SORT** — A-Z (по
  умолчанию, натуральная нумерация: `Track 2` раньше `Track 10`),
  Z-A и Size (крупные первыми). Папки всегда идут перед файлами.
- Браузер и список для проигрывания используют один и тот же порядок,
  поэтому NEXT/PREV идут ровно в том порядке, что виден на экране;
  порядок треков внутри `.m3u` не меняется.
- Настройка хранится в NV (`sort`) и в `settings.ini`
  (`[ui] sort=`), применяется сразу при смене.
- `tools/screens.py`: тестовая папка `/SortTest` (Track 1/2/3/10 с
  разными размерами); превью `stage33_sorting.png` с тремя режимами.

## 0.9.0 — 2026-11-15

- **Режимы проигрывания** (этап 32): открытие файла из папки строит
  список аудио этой папки (без подпапок), открытие `.m3u` — список
  плейлиста. NEXT/PREV ходят по выбранному списку.
- **Конец списка — стоп, без заворота**: на последнем треке NEXT и на
  первом PREV больше не переключают, а пишут `end of playlist/folder …:
  stop`; трек остаётся играть.
- **Бейдж `i/N`** в верхней панели плеера вместо суффикса в заголовке:
  позиция видна всегда, даже если имя трека длинное; при одном файле в
  папке бейдж скрыт.
- `tools/screens.py`: сцены «файл в папке — NEXT» и «плейлист — конец»;
  холст теперь 4 колонки (16 экранов).

## 0.8.0 — 2026-11-15

- **Плейлисты M3U/M3U8** (этап 31): парсер с BOM/CRLF, комментариями и
  относительными/абсолютными путями (`..`, `\`, `/`), потоки URL
  пропускаются; до 32 треков, 4 КиБ временный буфер из RTOS-heap.
- Браузер показывает плейлисты с иконкой списка; тап открывает первый
  трек. В плеере заголовок получает позицию `(i/N)`, аппаратные
  NEXT/PREV листают список с заворотом; обычный файл сбрасывает
  плейлист.
- `tools/screens.py`: тестовая карта получила `/Playlists` с тремя MP3 и
  `Playlist.m3u`; добавлены сцены «папка плейлистов», «трек 1» и
  «NEXT → трек 2».

## 0.7.0 — 2026-11-15

- **Выключение экрана** (этап 29): при коротком нажатии питания MainTask
  перестаёт тикать LVGL — тач не опрашивается, кадры не рисуются,
  панель держит последний кадр. Громкость меняется и сохраняется без OSD,
  prev/next игнорируются, будит только кнопка питания. Плеер при тёмном
  экране продолжает декодировать звук (аудио-движок вне LVGL).
- **Наушники** (этап 30): `src/jack.c` опрашивает бит 8 CPLD-статуса
  `0x40085098` с дебаунсом 80 мс; при наушниках маршрут переключается на
  `headphones` и динамик (PA, GPIO порт 1 пин 30) выключается — как в
  стоковом обработчике `cmd 0x204`. OSD показывает «HEADPHONES» /
  «SPEAKER». Реальное управление пином PA подключится вместе с
  аудиовыходом (18.4).
- **`tools/screens.py`**: сцены «наушники» и «экран выключен»; для
  выключенного экрана проверяется, что кадр действительно заморожен.

## 0.6.0 — 2026-11-15

- **Главный экран** (этап 28): вместо «папка + PLAY» — две кнопки:
  **папка** (браузер) и **шестерёнка** (глобальные настройки).
- **Настройки** запоминают, откуда их открыли: «назад» возвращает на
  главный экран или в браузер, а не всегда в браузер.
- **`tools/screens.py`**: автоматический прогон эмулятора и сбор
  скриншотов всех рабочих экранов (главный, браузер, меню, сводка,
  плеер, настройки, OSD) в подписанный холст
  `assets/previews/stages/screens.png`; тестовая SD-карта (с настоящим
  MP3) генерируется самим скриптом, при `LVGL ASSERT/OOM` скрипт падает.
- **LVGL pool 44 → 72 КиБ** (`0x805C00..0x817C00`): после браузера,
  сводки и плеера открытие настроек упиралось в OOM и LVGL уходил в
  assert на буфере глифа.
- **XIP расширен** до всего окна оригинального FIRM: `LENGTH 0x193C70`
  (`0xC0F430..0xDA30A0`), под код доступно ~616 КиБ вместо ~25 КиБ.

## 0.5.0 — 2026-11-15

- **Все глобальные настройки работают без SD-карты**: font, theme,
  screensaver on/timeout, player_bg переведены на NV (вместе с уже
  бывшими там brightness/volume/idle). При вставленной карте
  `0:/settings.ini` по-прежнему перекрывает NV.
- NV API: двойная буферизация секторов `0x1FA000`/`0x1FB000`, CRC32,
  дебаунс 1,5 с; проверено перезагрузкой без карты (тема Contrast,
  шрифт 16 сохраняются).

## 0.4.0 — 2026-11-15

- **Аппаратные кнопки** (KADC-лестница + PMU): VOL± (шаг 5, OSD
  «VOL n», NV/SD), prev/next, кнопка питания.
- **Питание**: короткое нажатие — подсветка off/on без сна панели;
  долгое — poweroff (NV flush, backlight 0, снятие power-hold в CPLD
  `0x400850D8`).
- **Idle shutdown**: настройки IDLE OFF On/Off и IDLE TIME 1–60 мин,
  хранение в NV; по таймауту выполняется poweroff.
- **Настройки**: добавлены VOLUME (0–100, шаг 5), IDLE OFF/TIME и
  кнопка **SHUTDOWN** (перед VERSION; VERSION остаётся последним).

## 0.3.0 — 2026-11-15

- **NV-настройки без SD-карты**: два сектора SPI NOR `0x1FA000`/
  `0x1FB000`, блоб key→u32 + CRC32, двойная буферизация; на NV переведены
  яркость и громкость.
- **Яркость подсветки**: PWM3 `0x40084080`, уровень 0..100, пункт
  BRIGHTNESS в Settings (шаг 10 %), сохранение в NV.
- **Подсветка при старте**: `backlight_set(settings_get_brightness())`
  сразу после `panel_init`, до первого кадра LVGL.

## 0.2.0 — 2026-11-15

- RTOS heap: **241 664 Б** по адресу `0x824070` (как у стока, heap_4 с
  базой из линкера), зануляется при старте; после запуска свободно
  ~232 КБ.
- Состояние кодека больше не занимает статические буферы: MP3 выделяет
  свою арену/объект из этого heap при открытии файла и освобождает при
  закрытии (проверено: free возвращается к 232 232 Б).
- Верхнее окно 40 КБ остаётся зарезервированным/проверенным канарейкой,
  но кодеками больше не используется.

## 0.1.1 — 2026-11-15

Первый версионированный релиз порта Smartlink SL6801.

### UI
- браузер: отступы 2 px, строки 16 px с зазором 6 px, одноточечные имена
  с маркером `>` и горизонтальным скроллом пальцем;
- экран-сводка по долгому нажатию: размер (рекурсивно), путь, формат,
  длительность, последняя позиция;
- экран Settings: шрифт 10/12/14/16, 4 темы (Iguana/Contrast/Ocean/Amber),
  screensaver вкл/выкл и таймаут 10–60 с, фон плеера (bg1–4/black/random);
- главный экран: пиксельные часы `ЧЧ:ММ` из CPLD RTC;
- плеер: кассета с названием (пауза 2 с в конце, плавный возврат),
  seek пальцем по прогресс-бару, сохранение позиции в `last.pos`.

### Аудио
- dr_mp3 (MP3);
- диспетчер по расширению, общий буфер состояния 39 КБ в верхнем окне
  SRAM (инициализируется при открытии файла);
- длительность и seek для всех трёх форматов; вывод audio — s16.

### Платформа и память
- RCC: PLL 384 МГц, ядро 192 МГц, AHB 32 МГц; SysTick на внешних 1 МГц;
- LVGL 9.2.2: пул 44 КБ в нижнем окне SRAM;
- канарейка верхнего окна `0x876000–0x87FFFF` — PASS в эмуляторе;
- эмулятор: дефолт REFCLK исправлен на 1 МГц, GUI передаёт
  `refclk-hz=1000000`.

### Версионирование
- версия ведётся в `include/version.h` и показывается последним пунктом
  экрана Settings.

## Known limitations

- Only T90026, T90158 and T90009 are supported and tested.
- Audio format: **MP3** only in 1.0.0.
- Bluetooth audio uses SBC over A2DP; behaviour depends on the headset.
- The in-player updater expects a full 2 MiB image; this release supplies a
  bootloader update image for the `0xD000:0x1A1000` range.
- No mask ROM, full stock flash dump or vendor SDK is included.
