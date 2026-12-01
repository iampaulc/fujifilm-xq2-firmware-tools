# fujifilm-xq2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm XQ2** (`FPUPDATE.DAT`, v1.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **XQ2** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.01, 41.55 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `8ad0442f411e4a76930325bc24996e365e06a13e56def1665b6e65e1ad242860` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x680400` | `0x6d4a58` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2e025c.bin` | `0x2e025c` | 32-bit | `0xc878c0` | `0xdf2400` | 1 | `decompiled/stream_01_0x2e025c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
