# Recovery & Unbricking Guide

This guide covers disaster recovery, factory resets, bare-metal flashing, and unbricking procedures for the **Creality Nebula Pad** and **Ender-3 V3 KE**.

> [!IMPORTANT]
> Installing RosetteOS is a **destructive operation** that replaces the stock operating system and overwrites Creality data. Because stock CrealityOS is overwritten, returning to factory stock firmware requires performing a bare-metal recovery flash using the Ingenic USB Cloner tool as detailed below.

---

## Recovery Scenarios Overview

| Scenario | Recommended Recovery Method |
| :--- | :--- |
| **Reset to Fresh Factory Defaults (Touchscreen UI)** | [1. GuppyScreen Factory Reset](#1-guppyscreen-factory-reset) |
| **Reset to Fresh Factory Defaults (SSH / Terminal)** | [2. CLI Factory Reset (`rosetteos-factory-reset`)](#2-cli-factory-reset) |
| **Emergency Headless Reset (No Screen or Network)** | [3. Emergency USB Factory Reset](#3-emergency-usb-factory-reset) |
| **Device is Bricked / Will Not Boot / Black Screen** | [4. Ingenic USB Cloner Bare-Metal Flashing](#4-ingenic-usb-cloner-bare-metal-flashing) |
| **Completely Restore Factory Stock CrealityOS** | [5. Restoring Factory Stock CrealityOS](#5-restoring-factory-stock-crealityos) |

---

## 1. GuppyScreen Factory Reset

If you want to clear all user configurations, Wi-Fi networks, print history, calibration meshes, and installed apps, you can perform a full factory reset directly from the GuppyScreen touchscreen interface:

### Step-by-Step Instructions

1. On the GuppyScreen home screen, tap the **Settings** icon (gear) in the navigation bar.
2. Scroll to the bottom of the **System Settings** / **System Info** panel.
3. Tap the red button labelled **"Factory Reset Printer"**.

### Safety Safeguards

Before presenting the confirmation modal, GuppyScreen checks hardware state:
* **Print In Progress Safeguard**: If a 3D print is active or paused, the action is blocked with an alert:
  > *Cannot factory reset printer while a 3D print job is active or paused. Please finish or cancel the print first.*
* **Thermal Safety Safeguard**: If heaters are actively heating or residual temperatures exceed safe thresholds (hotend > 60°C or heated bed > 55°C), the action is blocked:
  > *Cannot factory reset printer while heaters are active or cooling. Please turn off heaters and wait for cooldown.*

### Confirmation & Execution

Once the safety guards pass, an alert dialog appears:

```text
Factory Reset Printer?

This will erase all print files, saved Wi-Fi
networks, Klipper settings, and calibration.
Your printer will restart with factory defaults.

This cannot be undone.
```

* Tap **Cancel** to abort.
* Tap **Reset Everything** (red button) to execute the reset.

### What the Reset Does

When confirmed, RosetteOS executes the following automated pipeline:
1. Stops all user-facing services (`guppyscreen`, `klipper`, `moonraker`, `webcam`, `wpa_supplicant`).
2. Clears external non-volatile configs living outside `/usr/data`:
   * Wipes the onboard I2C EEPROM Power-Loss Recovery (PLR) journal (`/sys/bus/i2c/devices/2-0050/eeprom`) with zeroes.
   * Cleans and formats the stock Creality overlay partition (`/dev/mmcblk0p9`) if present.
   * Re-verifies the active OTA boot marker (`/dev/mmcblk0p1`) to guarantee clean boot into the current RosetteOS system slot.
   * Clears transient runtime state and Dropbear SSH host keys.
3. Disables all swap tiers (zram & eMMC swapfile).
4. Unmounts all active bind mounts and the user data partition (`/usr/data`).
5. Formats the data partition (`/dev/mmcblk0p10`, ext4 label `userdata`).
6. Syncs storage and reboots the printer into fresh factory-default RosetteOS first-boot provisioning.

---

## 2. CLI Factory Reset

For users logged into the printer via SSH or serial console, RosetteOS provides the `rosetteos-factory-reset` utility:

```bash
ssh root@<printer-ip>
rosetteos-factory-reset
```

### Options & Flags

| Flag | Description |
| :--- | :--- |
| `-h`, `--help` | Show usage options and descriptions. |
| `-y`, `--yes`, `--confirm` | Run non-interactively without prompt (required in non-interactive shell scripts). |
| `-f`, `--force` | Bypass active print and thermal safety guards (e.g. if recovering from a failed thermistor). |

### Examples

* **Interactive Reset**:
  ```bash
  rosetteos-factory-reset
  # Prompts: Are you sure you want to proceed? [y/N]:
  ```
* **Non-Interactive Automated Reset**:
  ```bash
  rosetteos-factory-reset --confirm
  ```
* **Emergency Forced Reset (Ignoring Thermals/Printing)**:
  ```bash
  rosetteos-factory-reset --confirm --force
  ```

---

## 3. Emergency USB Factory Reset

If the touchscreen is unresponsive or black, Wi-Fi credentials have changed, and SSH is not accessible, you can perform a headless factory reset using a USB flash drive:

1. Format any standard USB flash drive as **FAT32** on your computer.
2. In the root directory of the USB drive, create an empty file named exactly:
   ```text
   emergency_factory_reset
   ```
   *(On Windows, ensure file extensions are visible so it is not saved as `emergency_factory_reset.txt`).*
3. Safely eject the USB drive from your computer.
4. Plug the USB drive into one of the USB ports on the Nebula Pad or printer.
5. Power on or reboot the printer.
6. During early boot initialization (`rcS`), the factory reset service automatically:
   * Detects the flag file.
   * Renames the flag to `emergency_factory_reset.old` so it does not trigger repeatedly.
   * Unmounts the USB drive safely.
   * Executes the full factory reset and reboots into virgin first-boot state.
7. Once the printer restarts with the initial setup screen, you can unplug the USB drive.

---

## 4. Ingenic USB Cloner (Bare-Metal Flashing)

If the device will not boot at all (black screen, boot loop, or corrupted U-Boot/eMMC partition table), you can flash RosetteOS directly to bare metal using the **Ingenic USB Cloner** utility over USB in low-level **Mask-ROM recovery mode**.

### Requirements

* Windows or Linux PC with the **Ingenic USB Cloner** tool installed.
* USB-C data cable connected from your PC to the Nebula Pad's side USB-C port.
* The RosetteOS recovery package (`.ingenic`) from the [RosetteOS Releases](https://github.com/RosetteOS/RosetteOS/releases).

---

### Step 1: Entering Mask-ROM Recovery Mode

The Ingenic X2000 SoC features a hardware-level Mask-ROM bootloader that executes before anything on the eMMC:

1. **Power off** the printer and Nebula Pad completely.
2. Connect the USB-C cable between your computer and the Nebula Pad.
3. Locate the two physical hardware buttons on the side of the Nebula Pad (**Boot** and **Reset**).
4. **Hold down both buttons** simultaneously.
5. While holding both buttons, power on the device (or apply USB power).
6. After **3 seconds**, release the **Reset** button first, then release the **Boot** button.
7. Verify the device is detected in Mask-ROM mode:
   - **Linux**: Run `lsusb`. You should see:
     ```text
     ID a108:eaef Ingenic Semiconductor Co.,Ltd Ingenic USB BOOT DEVICE
     ```
   - **Windows**: Open **Device Manager**. Under USB controllers or Ports, you should see the Ingenic USB Boot device.

---

### Step 2: Flashing with Ingenic USB Cloner

1. Open the **Ingenic USB Cloner** application on your PC.
2. Load the RosetteOS `.ingenic` recovery package (`RosetteOS-<version>.ingenic` or `Ender-3_V3_KE_1.1.0.12-<tag>.ingenic`).
3. Click **Start / Download** in the Cloner utility.
4. The tool will initialize the DDR memory, repartition the eMMC storage, and flash the bootloader (including the custom RosetteOS `zero.bin` boot logo), kernel, and root filesystem images.
5. Once the progress bar reaches **100% (Complete)**:
   - Disconnect the USB-C cable.
   - Power cycle the printer.
6. The Nebula Pad will boot cleanly into RosetteOS.

---

## 5. Restoring Factory Stock CrealityOS

Because installing RosetteOS overwrites stock Creality data, returning to factory stock firmware requires reflashing the factory firmware images:

1. Download an official stock Creality recovery cloner package (`.ingenic`) or stock firmware image.
2. Put the Nebula Pad into **Mask-ROM recovery mode** using the button sequence described above.
3. Open the Ingenic USB Cloner tool and load the stock `.ingenic` package.
4. Execute the flash process to repartition the eMMC and write the factory stock bootloader, kernel, and rootfs.
5. Power cycle the printer to boot back into factory stock CrealityOS.
