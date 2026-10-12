# RosetteOS Installation Guide

This guide covers installing **RosetteOS** onto your device from stock CrealityOS using the standard USB OTA update method.

> [!NOTE]
> * **Existing RosetteOS users**: If your printer is already running RosetteOS, do not follow this guide. Follow **[Updating Firmware](Updating-Firmware)** to install atomic updates via SWUpdate (`.swu`).
> * **Unbricking & Recovery**: If your device is bricked, will not boot into stock CrealityOS, or has a damaged partition table, follow the **[Recovery & Unbricking](Recovery-and-Unbricking)** guide to restore your device via the Ingenic USB Cloner tool.

---

## Overview

The Stock USB OTA method packages RosetteOS into Creality's native container format (`.img`). It allows a **zero-disassembly, single-USB installation** directly from the stock touchscreen interface.

* **Non-Destructive Dual-Slot Design**: Installs RosetteOS into **Slot 2 (B)** (`kernel2`, `rootfs2`, `rtos2`) while keeping your factory stock CrealityOS system completely untouched in **Slot 1 (A)**.
* **Storage Isolation**: Persistent RosetteOS data is strictly namespaced under `/usr/data/rosetteos/`.
* **Zero Disassembly**: Does not require opening the printer, pressing internal buttons, or using specialized cables.

---

## 1. Prerequisites & USB Drive Preparation

### Supported Hardware
* **Creality Ender-3 V3 KE** (Board target: `F005`)
* **Creality Nebula Smart Kit / Nebula Pad** (Board target: `NEBULA`)

### USB Flash Drive Formatting
1. Format a USB flash drive as **FAT32** with an **MBR** (Master Boot Record) partition table.
2. *Important*: Do **not** use exFAT, NTFS, or GPT partition schemes. The stock Creality Linux kernel will not reliably mount them during boot.

### Download Firmware Package
1. Head to the official [RosetteOS Releases](https://github.com/RosetteOS/RosetteOS/releases) page.
2. Download the latest `.img` file matching your hardware:
   - **Ender-3 V3 KE**: `Ender-3_V3_KE_F005_ota_img_V<version>.img`
   - **Nebula Pad**: `NEBULA_ota_img_V<version>.img`
3. Copy the `.img` file directly to the **root directory** of your USB drive (e.g. `D:\NEBULA_ota_img_V1.1.0.34.img`).
   - Do **not** place the file inside a subfolder or zip archive.

---

## 2. Flashing via Touchscreen

1. **Insert USB Drive**: Plug the USB flash drive into the front USB port of the Nebula Pad or printer.
2. **Power On**: Turn on the printer and allow the stock Creality interface to load.
3. **Open Update Menu**:
   - On the touchscreen, tap **Settings** ($\text{gear icon}$) $\rightarrow$ **Firmware Update** $\rightarrow$ **Local Update**.
4. **Select Firmware**:
   - The screen will detect the `.img` file located on your USB drive. Select it and tap **Update Now**.
5. **Flashing & Reboot**:
   - The stock updater will unpack and verify the container, write RosetteOS to Slot 2, set the boot marker to `ota:kernel2`, and automatically reboot.
6. **First Boot Initialization**:
   - The screen will display the RosetteOS Linux 6.6 boot splash and launch **GuppyScreen**.
   - On this first boot, RosetteOS seeds `/usr/data/rosetteos/` and automatically starts Klipper, Moonraker, and web services.

---

## 3. Dual-Slot Safety & Returning to Stock

Because stock CrealityOS remains untouched on Slot 1, you can safely revert back to factory firmware at any time:

### Reverting to Stock CrealityOS
Connect to the printer via SSH and point the boot marker back to Slot 1:
```bash
echo -n "ota:kernel" > /dev/mmcblk0p1 && sync && reboot
```
The printer will reboot cleanly back into stock CrealityOS.

### Returning to RosetteOS
To switch back to RosetteOS from stock CrealityOS:
```bash
echo -n "ota:kernel2" > /dev/mmcblk0p1 && sync && reboot
```

---

## 4. Troubleshooting

* **"No firmware found" / "No local update available"**:
  - Ensure the USB drive is formatted as **FAT32** with an **MBR** partition scheme.
  - Verify the `.img` file is in the root directory of the flash drive.
  - Confirm the filename strictly matches the expected pattern containing `ota_img_V` (e.g., `NEBULA_ota_img_V1.1.0.34.img`).
* **"Current version is newest"**:
  - Creality's updater blocks updates if the version in the filename is lower than or equal to the currently installed version. Always use the newest release package (e.g., version `1.1.0.34` or higher).
* **"Update Failed" immediately after confirming**:
  - The USB drive may have filesystem errors. Re-format the USB drive to FAT32 (MBR), re-download the `.img` file, and verify file integrity before re-inserting.

---

## Next Steps

Once your printer boots into RosetteOS:
* Proceed to **[First Boot & Setup](First-Boot-and-Setup)** to connect to Wi-Fi and access the Mainsail / Fluidd web interface.
* Check **[Printer Profiles](Printer-Profiles)** to verify configuration settings for your specific printer model.
