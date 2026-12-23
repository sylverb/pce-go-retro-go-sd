# Changelog

## [v1.0.0]
Stable version release

### Added

- Nothing.

### Changed

- Nothing.

### Fixed

- Nothing.

### Install

**Core**

- Unzip the release archive onto the SD card root (`cores/pce.bin cores/pce.xip`).
- HuCard ROMs: `/roms/pce/*.pce`
- SuperGrafx: `/roms/sgx/*.sgx` or `*.pce`
- System Card (Mandatory for CD games): `/bios/pce/syscard3.pce` or `syscard3.bin`
- CD-ROM² cue: `/roms/pcecd/<game>/<game>.cue` (+ `.bin`/`.ogg`)
- CD-ROM² CHD: `/roms/pcecd/<game>/<game>.chd`
- Requires firmware whose ABI matches `SDK_VERSION` in this repository.
