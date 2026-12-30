# Iguana Book — Smartlink SL6801 custom firmware v1.0.0

First stable public release: one universal image for **T90026**, **T90158**
and **T90009**.

### Highlights

- MP3 playback (the only audio format in 1.0.0), speed 1.0×–2.5×, book/music modes,
  `last.pos` resume, covers, playlists and large-folder support.
- English/Russian UI, themes, browser/summary/player/settings, button D-pad
  and touch controls, first-run calibration.
- Bluetooth A2DP/AVRCP, USB card reader, SD/FatFs, battery/clock/sleep/deep
  sleep/shutdown, on-device settings and PSMP/NV persistence.
- Fixed headphone hot-plug/pause-resume audio on all three models and button
  summary cover focus; includes four book-flow demo GIFs (RU/EN, button/touch)
  and two 6-page Iguana Book PDF guides (RU/EN).

### Download

- `firmware/smartlink-sl6801-1.0.0.bin` (update image for range
  `0xD000:0x1A1000`, 1,708,032 bytes)
- `firmware/smartlink-sl6801-1.0.0.bin.sha256`

Verify:

```bash
cd firmware
sha256sum -c smartlink-sl6801-1.0.0.bin.sha256
```

Flash only the documented range with `smartlink_flash`:

```bash
python3 flash_ranges.py --no-sudo \
    --dump /path/to/smartlink-sl6801-1.0.0.bin \
    --chunk 0x4000 --delay 0.2 --verify \
    0xD000:0x1A1000
```

The bootloader, TONE and PSMP partitions are preserved. Back up your full
2 MiB flash before flashing. See `README.md` / `README.ru.md` and
`CHANGELOG.md` for details.
