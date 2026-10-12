# Recovery & Unbricking Guide

This guide covers disaster recovery, bare-metal flashing, and unbricking procedures for the **Creality Nebula Pad** and **Ender-3 V3 KE**.

> [!IMPORTANT]
> Installing RosetteOS is a **destructive operation** that replaces the stock operating system and overwrites Creality data. Because stock CrealityOS is overwritten, returning to factory stock firmware requires performing a bare-metal recovery flash using the Ingenic USB Cloner tool as detailed below.

---

## Recovery Scenarios Overview

| Scenario | Recommended Recovery Method |
| :--- | :--- |
| **RosetteOS Boots, but Klipper/Moonraker Config is Corrupted** | [Resetting RosetteOS User Configuration](#1-resetting-rosetteos-configuration) |
| **Device is Bricked / Will Not Boot / Black Screen** | [Ingenic USB Cloner Bare-Metal Flashing](#2-ingenic-usb-cloner-bare-metal-flashing) |
| **Completely Restore Factory Stock CrealityOS** | [Restoring Factory Stock Firmware](#3-restoring-factory-stock-crealityos) |

---

## 1. Resetting RosetteOS Configuration

If RosetteOS boots up but Klipper or Moonraker encounters errors due to misconfigured files or bad macros, you can reset the software configuration back to clean defaults without reflashing:

1. Connect to the printer via SSH:
   ```bash
   ssh root@<printer-ip>
   ```
2. User configurations reside in `/usr/data/rosetteos/printer_data/config/`.
3. Remove the corrupted configuration file and restart the factory seed service to regenerate the default clean configuration:
   ```bash
   rm -rf /usr/data/rosetteos/printer_data/config/printer.cfg
   /etc/init.d/S04rosetteos-factory-seed restart
   ```
4. Restart Klipper and Moonraker:
   ```bash
   /etc/init.d/S55klipper restart
   /etc/init.d/S56moonraker restart
   ```

---

## 2. Ingenic USB Cloner (Bare-Metal Flashing)

If the device will not boot at all (black screen, boot loop, or corrupted U-Boot/eMMC partition table), you can flash RosetteOS directly to bare metal using the **Ingenic USB Cloner** utility over USB in low-level **Mask-ROM recovery mode**.

### Requirements

* Windows or Linux PC with the **Ingenic USB Cloner** tool installed.
* USB-C data cable connected from your PC to the Nebula Pad's side USB-C port.
* The RosetteOS recovery package (`.ingenic`) from the [RosetteOS Recovery Releases](https://github.com/RosetteOS/Recovery/releases).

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
2. Load the RosetteOS `.ingenic` recovery package (`Ender-3_V3_KE_1.1.0.12-<tag>.ingenic`).
3. Click **Start / Download** in the Cloner utility.
4. The tool will initialize the DDR memory, repartition the eMMC storage, and flash the bootloader, kernel, and root filesystem images.
5. Once the progress bar reaches **100% (Complete)**:
   - Disconnect the USB-C cable.
   - Power cycle the printer.
6. The Nebula Pad will boot into RosetteOS.

---

## 3. Restoring Factory Stock CrealityOS

Because installing RosetteOS overwrites stock Creality data, returning to factory stock firmware requires reflashing the factory firmware images:

1. Download an official stock Creality recovery cloner package (`.ingenic`) or stock firmware image.
2. Put the Nebula Pad into **Mask-ROM recovery mode** using the button sequence described above.
3. Open the Ingenic USB Cloner tool and load the stock `.ingenic` package.
4. Execute the flash process to repartition the eMMC and write the factory stock bootloader, kernel, and rootfs.
5. Power cycle the printer to boot back into factory stock CrealityOS.
