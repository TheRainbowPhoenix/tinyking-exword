# Tinyking for EX-word (Edelweiss)

- **LEFT/RIGHT**: ground walk and aim while charging.
- **SHIFT hold**: charge; release to jump; full charge auto-launches on tick 18.
  Hold SHIFT alone for a vertical jump. Air steering is disabled.
- **EXE**: recover after a hard landing, or advance speech.
- **Touch** on the central map: aim relative to the king, hold/release to
  jump, using the Python touch debounce rules. Touch outside the map is ignored.
- **EXIT/ACON**: close game assets and soft-reboot to ROM (0x80000000).

## Takeover branch

This build uses Edelweiss's `takeover` branch. CI pins the exact upstream
revision for reproducible packages. The resident loader chooses the established
1 MiB borrowed RAM arena by SDRAM size, not ROM fingerprints. No empty-RAM
scan or bulk wipe is performed. The Casio OS remains active for streaming
assets; EXIT/ACON stops the timer and closes the pack before returning to the
resident loader, which soft-reboots to ROM. Other compatible EX-word devices
may be tried, but the borrowed RAM is not an OS allocation and hardware
compatibility has not been verified. See the [upstream contract](https://github.com/TheRainbowPhoenix/Edelweiss/blob/takeover/docs/TAKEOVER.md).

To replace the previous installation, uninstall the old TKING package,
then install the whole new TKING folder, not just `main.edl`. Ensure
`tinyking.d01`, `main.edl` and `tower.pak` reside in the same
installed `_CONTENT` directory. Avoid leaving older copies installed
elsewhere while testing.

## Asset streaming

`tower.pak` is **not embedded in the ELF**. It is committed at the repository root; CMake and GitHub Actions copy it beside `main.edl` into both locale packages. CI checks that both copies exactly match the committed file and fails if the pack is missing.

- One 320×480 P4 RGB565 background (76,800 bytes + 32-byte palette) at a time.
- The current and adjacent collision rooms; the nearby 64-pixel collision band
  is recomputed only when needed.
- The six-bit/tile masks for the current weather screen, the 392-step gust
  cycle, small resident player images, current-room secret covers, and NPC
  speech pages as needed.

## Install

Install an entire generated locale folder (`build/packages/ja/TKING` or
`build/packages/cn/TKING`) using the usual EX-word add-in transfer process.
The important runtime files must end up together:

```text
TKING/_CONTENT/
  tinyking.d01      # resident Edelweiss loader
  main.edl          # native C game
  tower.pak       # external game assets (1.8 MB)
```

The `main.edl` sidecar path is resolved by Edelweiss. If the asset is absent, the game displays an
error.

**D6600 input-fix retest:** This revised loader no longer refuses all EDLs
because of stale touch-screen or keyboard state. The old `-21` launch
error came from the loader, not from any game or template code. The new
runtime only clears the event queue before and after an EDL run.
