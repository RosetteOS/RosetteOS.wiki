# Welcome to the RosetteOS Wiki

**RosetteOS** is a custom, fully open-source Linux + Klipper distribution designed specifically for the **Creality Nebula Pad** hardware platform and the 3D printers powered by it.

RosetteOS completely replaces proprietary vendor firmware and binary blobs with a clean, modern, and fully auditable open-source stack: a modern **Linux 6.6 kernel**, **Buildroot rootfs**, **upstream Klipper**, **Moonraker**, and the **GuppyScreen** touchscreen interface.

---

## 🚀 Key Highlights

* **Modern Linux 6.6 Kernel**: Upgrades the Ingenic SoC from outdated vendor kernels to a modern mainline Linux 6.6 LTS kernel.
* **Hardware Integration Extensions**: Incorporates host-side hardware extensions for the Nebula Pad and supported printers:
  * **Auto Z-Offset & Loadcell Probing**: Uses `[nebulaos_z_offset_probe]` (Avia HX711 24-bit ADC strain-gauge loadcell) and `[z_compensate]` to calibrate optical-vs-physical contact delta, paired with silicone wiper pad cleaning (`[nozzle_clear]`) and dual-probe coordination (`[nebulaos_probe_pair]`).
  * **Dedicated Bed Mesh Levelling**: Upstream CR-Touch / BLTouch (`[bltouch]`) provides standard Z homing and 9×9 bicubic bed mesh levelling (`[bed_mesh]`), with adaptive meshing support.
  * **Hardware-Backed Power-Loss Recovery**: `[nebulaos_power_loss_recovery]` and `[nebulaos_plr_journal]`, backed directly by Linux 6.6's in-tree `at24` / `nvmem` kernel driver writing to onboard I2C EEPROM (`/sys/bus/i2c/devices/2-0050/eeprom`).
  * **MCU Die Temperature Monitoring**: `[temperature_sensor mcu_temp]` using `nebulaos_temperature_mcu` with calibration curves for the GD32F303 Cortex-M4 MCU.
  * **Resonance Testing & Input Shaping**: Onboard SPI ADXL345 accelerometer via Linux host MCU (`[mcu rpi]`), with shaper persistence (`[calibrate_shaper_config]`) and macro shell execution (`[gcode_shell_command]`).
  * **GuppyScreen & Platform Safety**: Dynamic TMC driver management (`[tmcstatus]`, `[guppy_config_helper]`, `[guppy_module_loader]`), macro virtual pins (`[virtual_pins]`), and host API preflight verification (`[nebulaos_compat]`).
* **GuppyScreen UI**: A high-performance, responsive LVGL-based touchscreen interface tailored for the Nebula Pad display and touch digitizer.
* **Modular Multi-Printer Architecture**: Designed to support all 3D printers compatible with the Creality Nebula Smart Kit (Ender-3 V3 KE, Ender-3 V3 SE, Ender-3 V2, Ender-3 V2 Neo, Ender-3 S1, CR-10 SE, etc.).
* **RosetteOS AppStore**: An integrated community package ecosystem allowing easy installation and management of extensions, plugins, and utilities.
* **Multiple Deployment Formats**: Verified reproducible builds packaged for deployment and maintenance:
  * **Stock OTA (`.img`)**: Flash directly from stock CrealityOS using the touchscreen USB upgrade workflow.
  * **SWUpdate (`.swu`)**: Reliable, atomic OTA/USB updates for running RosetteOS systems.
  * **Ingenic Cloner (`.ingenic`)**: Low-level USB unbricking and bare-metal recovery.

---

## 🗺️ Documentation Directory

### 📦 [Getting Started](Installation-Guide)
* **[Installation Guide](Installation-Guide)** — Step-by-step instructions for flashing RosetteOS via Stock OTA `.img` or Ingenic Cloner.
* **[First Boot & Setup](First-Boot-and-Setup)** — Connecting to Wi-Fi, accessing the web interface (Mainsail/Fluidd), and first-time configuration.
* **[Updating Firmware](Updating-Firmware)** — How to safely update your running RosetteOS installation via SWUpdate (`.swu`) or Moonraker.
* **[Recovery & Unbricking](Recovery-and-Unbricking)** — Unbricking a device and restoring factory or RosetteOS firmware via the Ingenic USB Cloner tool.

### ⚙️ [Hardware & Calibration](Supported-Hardware)
* **[Supported Hardware](Supported-Hardware)** — Detailed specifications of the Creality Nebula Pad (Ingenic SoC, LCD, touchscreen controller, I/O ports).
* **[Printer Profiles](Printer-Profiles)** — Profiles for Ender-3 V3 KE, Ender-3 V3 SE, Ender-3 V2, and more.
* **[Probing & Calibration](Probing-and-Calibration)** — Calibrating PRtouch loadcells, autonomous Z-offset, bed mesh, and input shaping (ADXL345).

### 🖥️ [Software Stack](System-Architecture)
* **[System Architecture](System-Architecture)** — Deep dive into the OS stack: U-Boot, Linux 6.6, Buildroot, Klipper, Moonraker, and services.
* **[GuppyScreen UI](GuppyScreen)** — Touchscreen interface customization, calibration, and themes.
* **[AppStore Ecosystem](AppStore)** — Browsing, installing, and configuring addons from the RosetteOS AppStore.

### 🛠️ [Developer Guides](Building-from-Source)
* **[Building from Source](Building-from-Source)** — Setting up the Docker build environment, building images, and running test suites with `./build.sh`.
* **[Creating Printer Profiles](Creating-Printer-Profiles)** — Adding and testing support for new printer models.
* **[Contributing](Contributing)** — Guidelines for submitting code, documentation, and printer profiles.

---

## 🔗 Project Repositories

| Repository | Description |
| :--- | :--- |
| **[RosetteOS/RosetteOS](https://github.com/RosetteOS/RosetteOS)** | Main distribution build system, manifests, deployment packaging, and Klipper extras. |
| **[RosetteOS/System](https://github.com/RosetteOS/System)** | Kernel 6.6 tree, Buildroot base, U-Boot, and platform packages. |
| **[RosetteOS/GuppyScreen](https://github.com/RosetteOS/GuppyScreen)** | Touchscreen UI for the Nebula Pad based on LVGL. |
| **[RosetteOS/Recovery](https://github.com/RosetteOS/Recovery)** | Ingenic USB Cloner recovery packages and unbricking tools. |
| **[RosetteOS/AppStore](https://github.com/RosetteOS/AppStore)** | RosetteOS package manager repository and app catalog. |
