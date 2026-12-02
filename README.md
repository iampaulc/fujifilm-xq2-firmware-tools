# Fujifilm XQ2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm XQ2** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FPUPDATE.DAT` (v1.01, 41.55 MB)
- **SHA-256**: `8ad0442f411e4a76930325bc24996e365e06a13e56def1665b6e65e1ad242860`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x680400` | `0x6d4a58` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2e025c.bin` | `0x2e025c` | 32-bit | `0xc878c0` | `0xdf2400` | 1 | `decompiled/stream_01_0x2e025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
