# AGENTS.md

## Project overview

This is the **EU1KY Antenna Analyzer V3**, firmware for the **STM32H745I-DISCO** discovery board.
It is a port of [eu1ky_aa_v3](https://github.com/EU1KY/eu1ky_aa_v3) (originally for the
STM32F746-Discovery) to the dual-core STM32H745. The device is a standalone antenna / RF
impedance analyzer with a 480x272 touch LCD, FFT / SWR / Smith chart / TDR measurements,
OSL calibration, and USB/UART remote-control protocols (NanoVNA and RigExpert AA protocol
emulation). Language: **C** (C99-style embedded C), license: WTFPL.

The STM32H745 is a dual-core SoC (Cortex-M7 + Cortex-M4). **All application logic currently
runs on the Cortex-M7 core**; the Cortex-M4 firmware only sleeps (waits in STOP mode via a
hardware semaphore) — it is a placeholder for a planned HTML5 web interface.

## Repository layout

- `Makefile` — the single build system for both cores (no CMake, no package manifests).
- `src/cm7/` — Cortex-M7 application (all real work):
  - `src/cm7/src/main.c` — entry point, main loop, `Sleep()` power management, RTC, FatFS mount.
  - `src/cm7/src/analyzer/` — the analyzer application, split into modules:
    - `lcd/` — LCD driver layer, fonts, bitmaps, Smith chart, touch handling, PNG (lodepng) / BMP (libnsbmp) decoders.
    - `window/` — UI screens/windows: `mainwnd.c` (main window dispatcher), panvswr2, panfreq, fftwnd, tdr, oslcal, measurement, generator, keyboard, num_keypad, screenshot.
    - `dsp/` — DSP / measurement math (uses CMSIS-DSP RFFT).
    - `gen/` — RF signal generator drivers: Si5351, Si5338A, ADF4350, ADF4351 (selected per hardware config via `gen.c`).
    - `osl/` — OSL (open-short-load) calibration and file handling.
    - `config/` — persistent device configuration (`CFG_GetParam` / `CFG_SetParam` API).
  - `src/cm7/src/uartcomm/` — UART/USB remote control: `shell.c` (command shell), `nanovna.c`, `rigexpert.c` (protocol handlers), `fifo.c`, `aauart.c`.
  - `src/cm7/src/FatFs/` — FatFs filesystem (onboard eMMC storage).
  - `src/cm7/src/USBD/` — USB device stack, MSC (mass storage) class.
  - `src/cm7/inc/` — headers, incl. `stm32h7xx_hal_conf.h` (HAL configuration).
- `src/cm4/` — minimal Cortex-M4 placeholder firmware (sleeps, waits on HSEM 0).
- `src/common/` — code shared by both cores: `system_stm32h7xx.c`, `build_timestamp.c/.h` (generated).
- `src/sys/` — linker scripts (`STM32H745XIHx_FLASH_CM7.ld`, `..._CM4.ld`), startup assembly (`startup_stm32h745xx.s`), newlib `syscalls.c`.
- `src/drivers/` — vendor code: STM32H7xx HAL driver, CMSIS (incl. CMSIS-DSP), and the STM32H745I-Discovery BSP (LCD, touchscreen FT5336, audio WM8994, eMMC, SDRAM, IO expander). Treat this as third-party; avoid editing.
- `gen_timestamp.sh` / `gen_timestamp.bat` — generate `src/common/build_timestamp.h` with build time and git revision.
- `hexmerge.py` — merges CM4.hex and CM7.hex into a single flashable `fw_image.bin` (requires the Python `intelhex` module).
- `h745.code-workspace` — VS Code workspace; `h745.ebp` — EmBitz IDE project (Windows debugging with EBlink as GDB server).
- `out/Release/`, `out/Debug/` — build output (gitignored), final artifacts `out/<Target>/bin/fw_image.bin`, plus `bin/cm7/CM7.hex` and `bin/cm4/CM4.hex`.

## Build and test commands

Prerequisites: GNU ARM embedded toolchain `arm-none-eabi-gcc` version 12.3 or newer on PATH,
GNU make, Python 3 with `intelhex` module (`python -m pip install intelhex --user`), and git.

```sh
make -j4          # Release build (-Os -DRELEASE), default target
make -j4 debug    # Debug build (-O0 -DDEBUG -DUSE_FULL_ASSERT)
make clean        # remove out/ and the generated build_timestamp.h
make flash        # flash both cores via STM32CubeProgrammer (STM32_Programmer_CLI over SWD)
make flashdbg     # flash Debug build
```

Notes on the build:

- Build artifacts: `out/Release|Debug/obj` (objects), `out/Release|Debug/bin/{cm7/CM7.hex, cm4/CM4.hex, fw_image.bin}`.
- `make gen` regenerates `src/common/build_timestamp.h` (git revision + UTC timestamp) on every build; this file is gitignored/generated — do not edit it by hand.
- **The build must finish with no errors and no warnings** (`-Wall` is enabled).
- There is **no test suite**: CI (`.travis.yml`) only compiles the firmware. Testing is manual, on hardware.
- Flashing without the CLI also works: drag-and-drop `fw_image.bin` onto the ST-Link virtual USB drive.

## Code style guidelines

- Embedded C99, compiled with `-Wall`; use the fixed-width types from `<stdint.h>`.
- Follow the existing style: K&R braces, `CamelCase` for functions and types, `UPPER_SNAKE_CASE`
  for macros, enums, and config parameters (e.g. `CFG_PARAM_LOWPWR_TIME`).
- Configuration is accessed via `CFG_GetParam()` / `CFG_SetParam()` (`src/cm7/src/analyzer/config/`).
- UI is organized as "window" modules under `analyzer/window/`, dispatched from `mainwnd.c`;
  new screens should follow that pattern and use the LCD/touch layer in `analyzer/lcd/`.
- The full source file list lives in the Makefile (`SRCM7` / `SRCM4` variables). **When adding a
  new `.c` file, you must add it to `SRCM7` (or `SRCM4`) in the Makefile** — there is no wildcard globbing.
- The CM7 and CM4 cores are built with different defines/flags (`CORE_CM7`/`CORE_CM4`,
  `ARM_MATH_CM7`/`ARM_MATH_CM4`); code in `src/common/` must compile for both.
- Heap is backed by external SDRAM (`src/cm7/src/sdram_heap.c`).

## Testing instructions

There are no automated tests. Verification is:

1. `make -j4` completes with zero warnings/errors.
2. Flash to the board (`make flash`) and exercise the device: boot logo, main window,
   sweep/panoramic SWR, OSL calibration, configuration persistence on eMMC.

## Security considerations

- The USB MSC class exposes the onboard eMMC as mass storage; the UART shell and protocol
  emulations are unauthenticated debug interfaces — assume physical access implies full control.
- No network stack is present in the current firmware.
- Do not commit credentials or generated artifacts (`out/`, `build_timestamp.h`).

## Miscellaneous conventions

- Build timestamps and the git revision are embedded at build time via `gen_timestamp.sh`
  (gitignored output `src/common/build_timestamp.h`).
- Frequency values are in Hz as `uint32_t`; a boot splash image can be provided as a 480x272
  `logo.png` in the `/aa/` directory on the eMMC.
- Communication language of the project (code comments, README) is English.
