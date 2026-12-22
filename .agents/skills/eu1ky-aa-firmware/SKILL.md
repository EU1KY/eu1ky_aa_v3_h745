---
name: eu1ky-aa-firmware
description: Conventions, edge cases, and reference notes for working on the EU1KY Antenna Analyzer V3 firmware (STM32H745I-DISCO, dual-core, C99, Makefile build). Use when modifying, reviewing, or debugging code in this repository.
---

# EU1KY Antenna Analyzer V3 — working notes

## What this project is

Standalone antenna/RF impedance analyzer firmware for the STM32H745I-DISCO board.
Dual-core STM32H745: **all application logic runs on Cortex-M7** (`src/cm7/`);
the Cortex-M4 firmware (`src/cm4/`) only sleeps (STOP mode via HSEM 0) and is a
placeholder for a planned web interface. Language: embedded C99. License: WTFPL.

## Build

- Toolchain: `arm-none-eabi-gcc` >= 12.3 on PATH, GNU make, Python 3 with `intelhex`.
- `make -j4` — Release build (default). `make -j4 debug` — Debug (`-O0 -DUSE_FULL_ASSERT`).
  `make clean`, `make flash` (STM32_Programmer_CLI over SWD).
- **The build must finish with zero warnings** (`-Wall` is on). Treat new warnings as errors.
- `make gen` regenerates `src/common/build_timestamp.h` on every build — generated,
  gitignored, never edit by hand.
- `hexmerge.py` merges CM4.hex + CM7.hex into `out/<Target>/bin/fw_image.bin`; it fails
  on hosts missing the `intelhex` module — that is an environment issue, not a code error.
- **No wildcard globbing**: when adding a `.c` file, add it to `SRCM7` (or `SRCM4`) in the Makefile.
- No test suite; CI only compiles. Verification = clean build + on-hardware exercise
  (boot logo, panoramic SWR, OSL calibration, config persistence on eMMC).
- Useful extra check when reviewing: compile analyzer modules with `-Wextra -fsyntax-only`
  using the include list from the Makefile (lines ~77-105) and the CM7 defines
  (`-DSTM32H745xx -DUSE_STM32H745I_DISCO -DCORE_CM7 -DARM_MATH_CM7`). Expect false
  positives in files gated on `FS_ENABLED`/`USBD_ENABLED` if you don't pass those defines.

## Code conventions

- K&R braces, `CamelCase` functions/types, `UPPER_SNAKE_CASE` macros/enums/config params.
- Fixed-width types from `<stdint.h>`; frequencies are `uint32_t` in Hz.
- Config is accessed only via `CFG_GetParam()` / `CFG_SetParam()` (`analyzer/config/`).
  Float parameters are stored bit-cast into `uint32_t` (see the strict-aliasing
  pragmas in `dsp.c`/`config.c`).
- UI = "window" modules under `analyzer/window/`, dispatched from `mainwnd.c`.
  New screens follow that pattern and use the LCD/touch layer in `analyzer/lcd/`
  and the `TEXTBOX_t` widget framework (`textbox.c`) or `HITRECT` tables (`hit.c`).
- `src/drivers/` is third-party vendor code (HAL, CMSIS, BSP) — do not edit.
- Heap is backed by external SDRAM (`src/cm7/src/sdram_heap.c`, `SDRH_malloc`).
- Line endings: LF everywhere, enforced by `.gitattributes` (`* text=auto eol=lf`).

## Architecture cheat sheet

- `analyzer/dsp/dsp.c` — measurement core: samples the WM8994 audio codec over SAI
  (512 samples @ 48 kHz, bin 107 ≈ 10031 Hz IF), Blackman window, CMSIS RFFT,
  outlier filtering (`DSP_FilterArray`), computes Z from magnitude/phase ratios.
- `analyzer/gen/gen.c` — synthesizer dispatch table by `CFG_PARAM_SYNTH_TYPE`.
  Drivers: Si5351 (I2C via touchscreen IO expander), ADF4350 (SPI2), ADF4351
  and Si5338A (**stubs, empty functions** — selecting them silently yields no RF).
- `analyzer/osl/oslfile.c` — OSL calibration tables + hardware error correction,
  indexed by frequency with parabolic interpolation between cal points.
  All OSL math is referenced to 50 Ω (`OSL_BASE_R0`), regardless of `CFG_PARAM_R0`.
- `analyzer/window/panvswr2.c` — panoramic sweep; `measurement.c` — single-frequency
  view; `tdr.c` — TDR (256-point sweep, Kaiser window, IRFFT); `fftwnd.c` — live
  spectrum/oscilloscope; `oslcal.c` — OSL calibration UI.
- `analyzer/lcd/` — LCD primitives, fonts (fran, franbig, consbig, sdigits —
  full 256-entry tables), Smith chart renderer, lodepng/libnsbmp (third-party, don't edit).

## Edge cases and pitfalls (learned from code review)

- **Frequency 0 is special** in `DSP_Measure`: it means "measure at the last set
  frequency". Callers that compute `fstart + i*span/WWIDTH` must clamp `freq==0 → 1`
  (see `panvswr2.c`).
- **Band limits**: `BAND_FMIN` = 500 kHz (must stay a multiple of 100 kHz — OSL tables
  depend on it), `CFG_PARAM_BAND_FMAX` configurable up to `MAX_BAND_FREQ`. The OSL
  table index math breaks past the last calibration point — guards exist in
  `OSL_CorrectErr`/`OSL_CorrectG`; keep them when editing.
- `DSP_FilterArray` returns 0.0 as a "too noisy" signal when `doRetries != 0`;
  `DSP_Measure` retries up to 3 times — the retry bound guards the `goto REMEASURE`.
- `char` is unsigned on ARM GCC: font code indexes glyph tables with raw bytes ≥ 0x80
  (e.g. `\xd4` theta, `\xb0` degree sign in `measurement.c`) — intentional, the fonts
  have 256 entries.
- `vsnprintf` return value must be clamped before writing `buf[ret]` (fixed in
  `font.c`; apply the same care elsewhere).
- Several UI "constants" are really live config: `CFG_PARAM_PAN_CENTER_F` switches
  between start-frequency and center-frequency semantics — any `fstart` computation
  must honor it (pattern repeated in `panvswr2.c`, `panfreq.c`).
- Screenshot file names are 8-digit numbers + `.bmp`/`.png`; `SCREENSHOT_SelectFileName`
  scans the dir to find the next free number and `SCREENSHOT_DeleteOldest` caps at 100 files.
- `RTC_MonTxt[]` (in `main.c`) has 13 entries with index 0 = `"???"` — safe for
  invalid/zero RTC month values; keep the table size if editing.
- `Sleep()` doubles as the autosleep/uart pump hook (see `main.c`); many UI loops
  call `Sleep(0)` deliberately to keep background processing alive — don't remove
  "useless" `Sleep(0)` calls.
- `LCD_Push`/`LCD_Pop` implement a 4-deep screen stack in SDRAM for modal windows;
  every push must be balanced (see `keyboard.c`, `panfreq.c`, `screenshot.c`).
- D-Cache: the LCD framebuffer lives in SDRAM; screenshot code calls
  `SCB_CleanDCache_by_Addr` before reading pixels, and `LCD_ShowActiveLayerOnly`
  calls `SCB_CleanInvalidateDCache`. If adding DMA or framebuffer reads, mind cache
  coherence (see the NB comment in `dsp.c` about `HAL_SAI_Receive_DMA`).

## Git / workflow notes

- Bug fixes were historically committed one per commit with a descriptive message —
  follow that granularity.
- Build artifacts (`out/`, `build_timestamp.h`) are gitignored; never commit them.
- `.travis.yml` CI only compiles; keep `make -j4` warning-free.

## Reference

- Port of https://github.com/EU1KY/eu1ky_aa_v3 (originally STM32F746-Discovery).
- Original author: Yury Kuchura (EU1KY), kuchura@gmail.com.
