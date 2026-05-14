# Reverse Engineering the NationalChip GX3001H STB

**Status:** Active — Flash dump in progress  
**Hardware:** NXTDigital CSA044120  
**Researcher:** raresight  
**Started:** April 2026

---

## Overview

This repository documents an ongoing effort to reverse engineer the NXTDigital CSA044120 cable set-top box, powered by the NationalChip GX3001H SoC. To the best of my knowledge, this is the first publicly available documentation of this chip's internals.

NXTDigital's cable service has been discontinued across large parts of India, leaving millions of these devices as functional hardware with no purpose. The goal of this project is to understand the device well enough to repurpose it — starting with gaining root shell access to the embedded Linux system.

This is a personal hardware hacking project done purely for learning. No proprietary software is distributed here.

---

## Hardware

### Device
| Field | Value |
|---|---|
| Product Name | NXTDigital CSA044120 |
| Board Silkscreen | OVT_GX3001H_SHELMINI_V1.05 |
| Board Revision | V1.05 |
| Manufactured | 2020-10-26 |

### ICs
| Component | Part | Details |
|---|---|---|
| SoC | NationalChip GX3001H | C-SKY ISA, ~300MHz |
| RAM | ESMT M14D5121632A | DDR, 64MB total |
| Flash | cFeon QH64A-104HIP | SPI NOR, 8MB |
| DVB-C Frontend | NationalChip GX1001 | Cable demodulator |
| Tuner | R836 | I2C addr 0x74 |
| Op-amp | 3PEAK TPF607A | Analog frontend |

### Memory Map (from boot log)
```
Bank 0: 0x90000000 — size 0x2300000 (35MB system RAM)
Bank 1: 0x92300000 — size 0x1D00000 (29MB video/framebuffer)
Total:  64MB
```

### Flash Layout (inferred from cmdline)
```
0x000000 — 0x080000 : Bootloader       (512KB)
0x080000 — 0x090000 : Root cramfs      (64KB)
0x2A0000 — 0x2C0000 : Data partition   (128KB)
```

### Connectors
| Port | Location | Details |
|---|---|---|
| USB 2.0 | Front panel | EHCI + OHCI both active |
| 3-pin AV | Rear | Composite video + stereo audio |
| RF In | Rear | DVB-C cable input |
| UART | Bottom of board, J7 | 3.3V logic, 115200 baud |

### UART Pads (J7, bottom of board)
```
[ GND | RX | TX | VCC ]
```
Labeled clearly in silkscreen. VCC pad is present but not required — the CP2102 is self-powered via USB.

---

## Software / Firmware

| Item | Details |
|---|---|
| Kernel | Custom NationalChip Linux |
| Middleware | goxceed v1.9.6-4+patch |
| Build date | Feb 26 2020 |
| Filesystem | cramfs (read-only, stored in SPI flash) |
| Init | Custom binary at /init — NOT standard busybox init |
| Console | ttyS0 @ 115200 baud, 8N1 |

### Boot Cmdline
```
rootloc=512k rootsize=64k dataloc=2688K datasize=128k
mem=35M videomem=16M fbmem=13M
console=ttyS0,115200 init=/init
```

---

## UART Boot Log

Captured via CP2102 USB-to-TTL adapter at 115200 baud, 8N1, no flow control.

```
X▒Xcmdline str: rootloc=512k rootsize=64k dataloc=2688K datasize=128k mem=35M videomem=16M fbmem=13M console=ttyS0,115200 init=/init .
mem_info bank[0]start:90000000, size:2300000.
mem_info bank[1]start:92300000, size:1d00000.
The whole mem size: 4000000.
wdt_init, 6131.
jedec_id=1c7017, ext_id=1c70
read tmp_status[0,1] 10,8
USB HCD: device gx-ehci, build at  10:16:21 Feb 26 2020
ehci: 0x905024ec
gx-ehci gx-ehci.0: gx EHCI
gx-ehci gx-ehci.0: new USB bus registered, assigned bus number 1
gx-ehci gx-ehci.0: irq 59, io mem 0xa090000000000000
hub 1-:1.0: USB hub found
hub 1-:1.0: 1 port detected
hub 1-:1.0: individual port power switching
hub 1-:1.0: Single TT
USB HCD: device gx-ohci, build at  10:16:22 Feb 26 2020
gx-ohci gx-ohci.0: gx OHCI
gx-ohci gx-ohci.0: new USB bus registered, assigned bus number 2
gx-ohci gx-ohci.0: irq 58, io mem 0xa0a0000000000000
goxceed vserson v1.9.6-4+patch
MPEG: date 0000.00.00 ver 0.0.0.0
[FB]:start:0x92300000, size:0x1d00000
cramfs_open() error:cramfs is readonly filesystem
can not open file /home/gx/config.ini
can not open file /home/gx/config.ini.bak
fe_profile.demod_type = 5
fe_profile.demod_i2c_id = 2
fe_profile.demod_chip_addr = 0x18
fe_profile.tuner_type = 56
fe_profile.tuner_i2c_id = 0
fe_profile.tuner_chip_addr = 0x74
DEMOD, tuner register
r836 attach... 0x905262c4
GetDmHeadInfo ----------688, i:0, 0xaf50104, 0x9134, 0x10000, 0x5b045720
GetDmHeadInfo ----------688, i:1, 0xaf50105, 0x2040b, 0x30000, 0x558e66e
GetDmHeadInfo ----------688, i:2, 0xaf50106, 0x8354, 0x10000, 0xcc12d27a
[FB]:start:0x12300000, size:0x1d00000
framebuffer phys = 92300000, mmap = 0x92300000, size = 30408704, mgr = 0x92300000
DVB: initialising frontend (Nationalchip GX1001 DVB-C)...
the 0x0030A200 start reg 7283
r836_init success
[gx1001]fre:330000000,symbol_rate:6900000,qam= 3
r836_set_params fre = 330000000
set inversion tuner type = 56
gx1001_get_equ error val = 0x0
[HOTPLUG] PLUG_IN: /dev/usb0, 1 partition
[HOTPLUG] add device /dev/usb0
[HOTPLUG] add partition /mnt/usb01
```

### Boot Log Notes

- The leading `X▒X` garbage at start indicates the bootloader runs at a different baud rate before switching to 115200. All standard baud rates were tested (300 through 2000000) — none produced readable bootloader output, suggesting a non-standard or proprietary protocol.
- The bootloader has zero interactive window — no "press any key" prompt exists. Key spamming via both manual input and automated Python scripts confirmed this.
- The kernel boots directly into the goxceed middleware with no shell exposed on the UART console.
- The middleware completely locks the console — no input is accepted after boot.
- A HOTPLUG handler is active and mounts FAT32 USB storage successfully at `/mnt/usb01`.

---

## What Was Attempted

### UART Shell Access
- Manually pressing Enter/Space during boot — no effect
- Automated Python script spamming all key combinations including Ctrl+C, Escape, Break — no effect
- Automated baud rate scan across all standard rates — bootloader not readable at any standard rate
- Ctrl+C, Ctrl+\, Ctrl+Z after boot — console is locked, no input accepted

### USB Hotplug Exploitation
The HOTPLUG handler was confirmed working. FAT32 storage mounts reliably. The following files were placed on USB storage and tested — none triggered code execution:

```
gx_upgrade.bin
update.bin
gxupgrade.bin
upgrade.bin
autorun.sh
autorun
run.sh
start.sh
config.ini
home/gx/config.ini
```

The handler mounts the device but does not execute any user-supplied scripts or binaries. The exact trigger filename/format for the upgrade path remains unknown.

### SPI Flash Access
The cFeon QH64A flash chip was desoldered from the board and mounted on a CH341A programmer adapter. The CH341A is correctly detected by the system (USB-EPP/I2C CH341A in Device Manager). The chip is currently not responding to the programmer — troubleshooting in progress.

---

## Current Status

| Task | Status |
|---|---|
| UART connection | ✅ Working |
| Boot log captured | ✅ Complete |
| Bootloader interception | ❌ Not possible — no interactive prompt |
| USB code execution | ❌ Trigger filename unknown |
| Flash chip desoldered | ✅ Done |
| Flash chip read | ❌ In progress — IC not responding |
| Firmware analysis | ⏳ Pending flash read |
| Root shell | ⏳ Pending firmware modification |

---

## Tools Used

| Tool | Purpose |
|---|---|
| CP2102 USB-to-TTL adapter | UART connection |
| PuTTY | Terminal emulator |
| Python + pyserial | Automated key spam and baud rate scan |
| CH341A MinProgrammer | SPI flash read/write |
| NeoProgammer | Flash programming software |
| Multimeter | Pin identification and continuity testing |
| Soldering iron | Chip desoldering |
| FAT32 SD card + USB reader | USB hotplug testing |

---

## Open Questions

If you have experience with any of the following, contributions are welcome:

1. What filename or file format does goxceed middleware look for on USB storage to trigger an upgrade or execute code?
2. Is there a known method to get a shell on cramfs-based NationalChip devices?
3. Does anyone have a firmware dump from a GX3001H based device?
4. Is there any public documentation on the C-SKY ISA variant used in the GX3001H?
5. Does NationalChip publish any SDK or toolchain for this chip family?

---

## Repository Structure

```
/
├── README.md               — This file
├── boot_log.txt            — Full raw UART boot log
├── photos/
│   ├── board_top.jpg       — Top side of PCB
│   ├── board_bottom.jpg    — Bottom side showing UART pads
│   ├── uart_pads.jpg       — Close-up of J7 UART header
│   └── flash_chip.jpg      — cFeon QH64A close-up
└── scripts/
    └── baud_scan.py        — Automated baud rate scanner
```

---

## License

All original work in this repository (scripts, documentation, analysis) is released under the MIT License.

No proprietary firmware, binaries, or copyrighted NationalChip materials are distributed here.

---

## Contributing

Pull requests and issues are welcome. If you have worked on NationalChip hardware, goxceed middleware, C-SKY toolchains, or similar Indian cable STB hardware, please open an issue — even partial information is useful.
