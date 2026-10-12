# Recovery & Unbricking Guide

This guide covers disaster recovery, bare-metal flashing, and unbricking procedures for the **Creality Nebula Pad** and **Ender-3 V3 KE**.

Whether your device fails to boot, has a corrupted partition table, or you need to perform a full factory restore, the methods below allow you to recover without replacing hardware.

---

## Recovery Options Overview

| Scenario | Recommended Recovery Method |
| :--- | :--- |
| **Printer Boots to RosetteOS or Stock Shell** | [Software Boot Marker Reversion](#1-software-boot-marker-reversion) |
| **Corrupted Config / Bad Settings** | [Resetting RosetteOS User Configuration](#2-resetting-rosetteos-configuration) |
| **Device is Bricked / Will Not Boot / Black Screen** | [Ingenic USB Cloner (Mask-ROM Mode)](#3-ingenic-usb-cloner-bare-metal-flashing) |

---

## 1. Software Boot Marker Reversion

If the printer still boots into either RosetteOS or stock CrealityOS and you have SSH or terminal access, you can switch between slots by modifying the hardware boot marker stored on `/dev/mmcblk0p1`.

### Switch Back to Stock CrealityOS (Slot 1)
From an SSH terminal:
```bash
echo -n "ota:kernel" > /dev/mmcblk0p1 && sync && reboot
```
The device will reboot directly into the factory stock CrealityOS firmware.

### Switch Back to RosetteOS (Slot 2)
From stock CrealityOS SSH:
```bash
echo -n "ota:kernel2" > /dev/mmcblk0p1 && sync && reboot
```
The device will reboot into RosetteOS.

---

## 2. Resetting RosetteOS Configuration

If RosetteOS boots but Klipper or Moonraker fails due to corrupted configuration files, you can reset your user configuration without reflashing the operating system:

1. Connect to the printer via SSH:
   ```bash
   ssh root@<printer-ip>
   ```
2. User configurations reside strictly in `/usr/data/rosetteos/printer_data/config/`.
3. To restore the default factory configurations, remove the corrupt configuration and restart the factory seed service:
   ```bash
   rm -rf /usr/data/rosetteos/printer_data/config/printer.cfg
   /etc/init.d/S04rosetteos-factory-seed restart
   ```

---

## 3. Ingenic USB Cloner (Bare-Metal Flashing)

If the device will not boot at all (black screen, boot loop, or corrupted U-Boot/eMMC partition table), you can restore it using the **Ingenic USB Cloner** utility over USB in low-level **Mask-ROM recovery mode**.

### Requirements

* Windows or Linux PC with the **Ingenic USB Cloner** tool installed.
* USB-C data cable connected from your PC to the Nebula Pad's side USB-C port.
* The recovery package (`.ingenic`) from the [RosetteOS Recovery Releases](https://github.com/RosetteOS/Recovery/releases).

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
2. Load the `.ingenic` recovery package:
   - **Dual-Slot Package** (`Ender-3_V3_KE_1.1.0.12-<tag>.ingenic`): Restores factory stock CrealityOS to Slot 1, flashes RosetteOS to Slot 2, and sets `ota:kernel2` to boot RosetteOS.
   - **Slot 1 Replacement Package**: Flashes RosetteOS directly into Slot 1.
3. Click **Start / Download** in the Cloner utility.
4. The tool will initialize the DDR memory, partition the eMMC storage, and flash the bootloader, kernel, and root filesystem images.
5. Once the progress bar reaches **100% (Complete)**:
   - Disconnect the USB-C cable.
   - Power cycle the printer.
6. The Nebula Pad will boot into RosetteOS.

---

## 4. Recovering Back to Factory Stock

If you ever wish to completely remove RosetteOS and return the Nebula Pad to factory-original condition:
1. Use Method 1 above to set the boot marker to `ota:kernel`.
2. Boot into stock CrealityOS and perform a factory reset from the stock touchscreen menu (**Settings** $\rightarrow$ **Factory Reset**).
3. Alternatively, flash an official stock Creality `.ingenic` package using the Ingenic USB Cloner tool in Mask-ROM mode.
