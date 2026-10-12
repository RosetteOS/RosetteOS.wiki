# Welcome to the RosetteOS Wiki

**RosetteOS** is a custom, fully open-source Linux + Klipper distribution designed specifically for the **Creality Nebula Pad** hardware platform and the 3D printers powered by it.

RosetteOS completely replaces proprietary vendor firmware and binary blobs with a clean, modern, and fully auditable open-source stack: a modern **Linux 6.6 kernel**, **Buildroot rootfs**, **upstream Klipper**, **Moonraker**, and the **GuppyScreen** touchscreen interface.

---

## 🚀 Key Highlights

* **Modern Linux 6.6 Kernel**: Upgrades the Ingenic SoC from outdated vendor kernels to a modern mainline Linux 6.6 LTS kernel.
* **Upstream Klipper & Moonraker**: Runs standard, upstream Klipper releases with full Moonraker API support, compatible with Mainsail, Fluidd, and KlipperScreen/GuppyScreen.
* **Hardware Integration Extensions**: Incorporates proven host-side hardware extensions for Nebula Pad hardware:
  * `prtouch_v2`: Native strain-gauge / loadcell nozzle probing for automated bed levelling.
  * `z_compensate`: Autonomous Z-offset compensation.
  * `nebulaos_power_loss_recovery`: Robust print recovery after power loss.
* **GuppyScreen UI**: A high-performance, responsive LVGL-based touchscreen interface tailored for the Nebula Pad display and touch digitizer.
* **Modular Multi-Printer Architecture**: Designed from the ground up to support all 3D printers compatible with the Creality Nebula Smart Kit (Ender-3 V3 KE reference baseline, Ender-3 V3 SE, Ender-3 V2, Ender-3 V2 Neo, Ender-3 S1, CR-10 SE, etc.).
* **RosetteOS AppStore**: An integrated community package ecosystem allowing easy installation and management of extensions, plugins, and utilities.
* **Multiple Deployment Formats**: Verified reproducible builds packaged for every deployment scenario:
  * **Stock OTA (`.img`)**: Flash directly using Creality's native USB upgrade workflow.
  * **SWUpdate (`.swu`)**: Reliable, streaming atomic firmware updates.
  * **Ingenic Cloner (`.ingenic`)**: Low-level USB unbricking and recovery.

---

## 🗺️ Documentation Directory

### 📦 [Getting Started](Installation-Guide)
* **[Installation Guide](Installation-Guide)** — Step-by-step instructions for flashing RosetteOS via Stock OTA `.img`, SWUpdate `.swu`, or Ingenic Cloner.
* **[First Boot & Setup](First-Boot-and-Setup)** — Connecting to Wi-Fi, accessing the web interface (Mainsail/Fluidd), and first-time configuration.
* **[Updating Firmware](Updating-Firmware)** — How to safely update your running RosetteOS installation.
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
