# Changelog

## [v0.0.4]

### Added

- Nothing.

### Changed

- Nothing.

### Fixed

- OGG from CHDtoOGG default `-q 8`: grow decode arena to ~224 KiB (was ~168)
  so Vorbis setup fits; CD-RAM stays FULL via LUT8 bonus + exram/save.

### Install

**Core**

- Copy `pce.bin` **and** `pce.xip` to `/cores/` on the SD card.
- HuCard ROMs: `/roms/pce/*.pce`
- SuperGrafx: `/roms/sgx/*.sgx` or `*.pce`
- CD-ROM² cue: `/roms/pcecd/<game>/<game>.cue` (+ `.bin`/`.ogg`)
- CD-ROM² CHD: `/roms/pcecd/<game>/<game>.chd`
- System Card (CD): `/bios/pce/syscard3.pce` or `syscard3.bin`

The release archive contains the ready-to-copy SD layout
(`cores/pce.bin` + `cores/pce.xip`).
