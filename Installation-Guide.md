# RosetteOS Installation Guide

This guide covers installing **RosetteOS** onto your device for the first time.

> [!NOTE]
> If your printer is **already running RosetteOS**, do not follow this guide. Use the streamlined atomic update process detailed in **[Updating Firmware](Updating-Firmware)** (SWUpdate `.swu`).

---

## Installation Methods Overview

| Method | Best For | Requirements | Disassembly Required? |
| :--- | :--- | :--- | :--- |
| **[Method 1: Stock USB OTA (.img)](#method-1-stock-crealityos-usb-ota-update-recommended)** *(Recommended)* | Normal first-time installation from stock CrealityOS | USB Flash Drive | **No** (Zero disassembly) |
| **[Method 2: Ingenic USB Cloner (.ingenic)](#method-2-ingenic-usb-cloner-bare-metal--unbricking)** | Bare-metal recovery or unbricking a non-booting device (see **[Recovery & Unbricking](Recovery-and-Unbricking)**) | PC + USB-C Cable + Ingenic Cloner | **No** (Button combination) |

---

## Method 1: Stock CrealityOS USB OTA Update (Recommended)

The Stock USB OTA method packages RosetteOS into Creality's native container format. It installs RosetteOS directly onto **Slot 2 (B)** of the internal eMMC while leaving the factory stock CrealityOS system untouched on **Slot 1 (A)**.

### 1. Prerequisites & USB Drive Preparation

1. **Hardware Supported**:
   - Creality Ender-3 V3 KE (Target: `F005`)
   - Creality Nebula Smart Kit / Nebula Pad (Target: `NEBULA`)
2. **USB Flash Drive Format**:
   - Must be formatted as **FAT32** with an **MBR** (Master Boot Record) partition table.
   - *Do not use exFAT, NTFS, or GPT partition schemes; the stock Creality kernel will not reliably detect them.*
3. **Firmware File**:
   - Download the latest `.img` release for your hardware from the [RosetteOS Releases](https://github.com/RosetteOS/RosetteOS/releases) page:
     - **Ender-3 V3 KE**: `Ender-3_V3_KE_F005_ota_img_V<version>.img`
     - **Nebula Pad**: `NEBULA_ota_img_V<version>.img`
   - Copy the `.img` file directly to the **root directory** of your USB drive (e.g. `D:\NEBULA_ota_img_V1.1.0.34.img`). Do **not** place it inside a folder.

---

### 2. Flashing Procedure via Touchscreen

1. Insert the prepared USB flash drive into the front USB port of the Nebula Pad or printer.
2. Turn on the printer and let the stock Creality interface load.
3. On the touchscreen:
   - Navigate to **Settings** ($\text{gear icon}$) $\rightarrow$ **Firmware Update** $\rightarrow$ **Local Update**.
4. The system will detect the `.img` package on your USB drive. Select it and tap **Update Now**.
5. The stock updater will unpack and write RosetteOS into Slot 2 (`kernel2`, `rootfs2`, `rtos2`), point the internal boot marker to `ota:kernel2`, and automatically reboot.
6. **First Boot**:
   - The display will transition into the Linux 6.6 boot splash and launch **GuppyScreen**.
   - On this first boot, RosetteOS seeds initial persistent data under `/usr/data/rosetteos/` and starts Klipper, Moonraker, and web services.

> [!TIP]
> After first boot completes, proceed to the **[First Boot & Setup](First-Boot-and-Setup)** guide to connect Wi-Fi and open Mainsail / Fluidd.

---

### 3. Troubleshooting Stock USB Flashing

* **"No firmware found" / "No local update available"**:
  - Verify your USB drive is formatted as **FAT32** with **MBR**, not GPT.
  - Verify the `.img` file is in the root directory of the drive.
  - Ensure the file name follows the required format containing `ota_img_V` (e.g., `NEBULA_ota_img_V1.1.0.34.img`).
* **"Current version is newest"**:
  - The stock Creality updater refuses packages with version numbers lower than or equal to the currently installed stock firmware version. Always use the newest release package (e.g. version `1.1.0.34` or higher).
* **"Update Failed" immediately after tapping Update**:
  - Ensure the USB drive is healthy and not corrupted. Re-format the drive and re-copy the firmware file.

---

### 4. Non-Destructive Dual-Slot Safety

Because RosetteOS installs to Slot 2, your factory stock CrealityOS system remains preserved on Slot 1:
* **Storage Isolation**: RosetteOS files reside in `/usr/data/rosetteos/`, leaving stock files untouched.
* **Returning to Stock**: If you ever need to return to stock CrealityOS, you can point the boot marker back to Slot 1 from an SSH terminal:
  ```bash
  echo -n "ota:kernel" > /dev/mmcblk0p1 && sync && reboot
  ```

---

## Method 2: Ingenic USB Cloner (Bare-Metal / Unbricking)

If your device will not boot into stock CrealityOS or has a corrupted partition table, use the **Ingenic USB Cloner** utility over USB in low-level Mask-ROM recovery mode.

> [!TIP]
> For complete instructions on unbricking, slot restoration, and emergency recovery, see the dedicated **[Recovery & Unbricking](Recovery-and-Unbricking)** guide.

### 1. Requirements

* Windows or Linux PC with the Ingenic USB Cloner tool installed.
* USB-C data cable connected from your PC to the Nebula Pad's side USB-C port.
* The recovery package (`.ingenic`) from the [RosetteOS Recovery](https://github.com/RosetteOS/Recovery/releases) releases.

### 2. Entering Mask-ROM Recovery Mode

1. Power off the printer / Nebula Pad completely.
2. Connect the USB-C cable between the Nebula Pad and your computer.
3. Hold down both physical hardware buttons on the Nebula Pad.
4. While holding the buttons, power on the device (or apply USB power).
5. After 3 seconds, release the **Reset** button first, then release the **Boot** button.
6. The Ingenic X2000 SoC is now in Mask-ROM mode:
   - On Linux, `lsusb` will display:
     ```text
     ID a108:eaef Ingenic Semiconductor Co.,Ltd Ingenic USB BOOT DEVICE
     ```
   - On Windows, Device Manager will show the Ingenic USB Boot device.

### 3. Flashing the Package

1. Launch the Ingenic USB Cloner tool on your PC.
2. Load the `.ingenic` recovery package:
   - **Dual-Slot Package**: Flashes stock to Slot 1 and RosetteOS to Slot 2 with `ota:kernel2` active.
   - **Slot 1 Replacement Package**: Directly flashes RosetteOS to Slot 1.
3. Click **Start / Download** in the tool.
4. Once flashing reaches 100% and reports complete, disconnect the USB cable and power cycle the printer.

---

## Next Steps

Once RosetteOS boots to the touchscreen interface:
* Continue to **[First Boot & Setup](First-Boot-and-Setup)** for network connectivity and web UI configuration.
* Review **[Printer Profiles](Printer-Profiles)** to verify your printer model configuration.
