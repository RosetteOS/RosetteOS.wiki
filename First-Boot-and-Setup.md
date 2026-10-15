# First Boot & Setup Guide

Welcome to **RosetteOS**! This guide walks you through your first boot, connecting your printer to your home Wi-Fi network, accessing the **Mainsail** web interface, verifying your printer profile, and performing initial calibrations.

---

## 🚀 Overview of the First Boot Experience

When you power on your printer after installing RosetteOS:

1. **Boot Splash & Animation**:
   - The screen illuminates with the custom RosetteOS animated vector boot splash—featuring a glowing, pulsing emblem and status progress wave.
2. **Automated System Initialization**:
   - On the very first boot, the system mounts `/usr/data` and runs the factory seed service (`S04rosetteos-factory-seed`).
   - Default printer profiles, Klipper configurations, Moonraker settings, and GuppyScreen configurations are automatically seeded into `/usr/data/rosetteos/printer_data/config/`.
   - Dropbear SSH host keys are generated.
3. **GuppyScreen Launch**:
   - The boot animation gracefully fades out, handing off the screen directly to **GuppyScreen**, the high-performance touchscreen interface.

---

## 1. Connecting to Wi-Fi

You can connect your printer to your local Wi-Fi network directly through the touchscreen interface or via headless pre-configuration:

### Method A: Touchscreen Interface (GuppyScreen)

1. On the GuppyScreen home screen, tap the **Settings** (gear) icon in the navigation bar.
2. Select **Network** / **Wi-Fi Settings**.
3. Tap **Scan** to search for nearby 2.4 GHz wireless networks.
4. Select your Wi-Fi SSID from the list.
5. Enter your WPA/WPA2 password using the on-screen virtual keyboard and tap **Connect**.
6. Once connected, GuppyScreen displays a green Wi-Fi status indicator along with your printer's newly assigned **IP address** (e.g. `192.168.1.150`).

> [!TIP]
> Make a note of this IP address. You will use it to access the web interface and SSH terminal.

---

### Method B: Headless Pre-Configuration (USB)

If you prefer to configure Wi-Fi without using the touchscreen:
1. Format a USB drive as FAT32.
2. Create a file named `wifi_credentials.txt` in the root of the USB drive with the following format:
   ```text
   ssid=YourNetworkName
   psk=YourPassword
   ```
3. Insert the USB drive into the printer and reboot. RosetteOS will import the credentials and configure `wpa_supplicant` automatically.

---

## 2. Accessing the Mainsail Web Interface

RosetteOS ships with **Mainsail** pre-installed and optimized for fast local loading.

### Connecting via Browser

From any computer, tablet, or phone on the same Wi-Fi network, open a modern web browser and navigate to:

* **mDNS Hostname**: `http://rosetteos.local`
* **Direct IP**: `http://<your-printer-ip>` (e.g. `http://192.168.1.150`)

> [!NOTE]
> mDNS resolution (`rosetteos.local`) is supported out-of-the-box on macOS, iOS, Linux, and Windows 10/11 (with Bonjour or mDNS active). If your local network does not resolve `.local` addresses, simply navigate to the printer's direct IP address.

### What You Will See

* **Dashboard**: Live temperatures for the hotend and heated bed, fan speeds, print controls, and current toolhead coordinates.
* **Webcam Feed**: If a supported USB camera is plugged in, the live video feed is automatically integrated into the dashboard via uStreamer.
* **G-code Management**: Drag-and-drop `.gcode` file uploads, print queue management, and interactive 3D G-code layer preview.
* **Klipper Console**: Interactive command-line terminal to send G-code commands, monitor calibration results, and view system status.

---

## 3. SSH Terminal Access

Full root command-line access is available over SSH via Dropbear:

```bash
ssh root@rosetteos.local
# or: ssh root@<your-printer-ip>
```

### Default Credentials

| Field | Value |
| :--- | :--- |
| **Username** | `root` |
| **Password** | `rosetteos` |
| **Port** | `22` |

> [!IMPORTANT]
> For security, we recommend changing the default root password after your initial setup by running:
> ```bash
> passwd
> ```

---

## 4. Verifying Printer Profile

RosetteOS uses a multi-printer architecture designed to support all printers compatible with the Nebula Pad. By default, the firmware initializes with the **Ender-3 V3 KE** profile.

### Checking the Active Profile

* **On GuppyScreen**: Tap **Settings** $\rightarrow$ **Printer Profile**.
* **Via SSH Console**:
  ```bash
  rosetteos-profile get
  ```

### Switching Printer Profiles

If you installed RosetteOS on an Ender-3 V3 SE, Ender-3 V2 Neo, or another supported printer:

1. **Via GuppyScreen**:
   - Go to **Settings** $\rightarrow$ **Printer Profile**.
   - Tap your printer model from the list.
   - Confirm the switch dialog.
2. **Via Command Line**:
   ```bash
   rosetteos-profile list
   rosetteos-profile set <profile-id>
   ```
   *(Example: `rosetteos-profile set creality-ender3-v3-se`)*

RosetteOS preserves custom user calibration, macros, and configuration settings independently per profile.

---

## 5. Initial Calibrations & First Print Checks

Before starting your first print on RosetteOS, complete these initial calibration checks:

### 1. Test Axis Movement & Homing (G28)

1. Ensure the print bed and toolhead are clear of obstructions.
2. In the Mainsail interface or on GuppyScreen, tap **Home All** (`G28`).
3. Verify that the X, Y, and Z axes home smoothly without grinding or hitting mechanical limits.

### 2. Autonomous Z-Offset & Loadcell Calibration (Ender-3 V3 KE)

The Ender-3 V3 KE features a nozzle strain-gauge loadcell (Avia HX711) paired with an optical CR-Touch probe. RosetteOS includes the `[nebulaos_z_offset_probe]` and `[z_compensate]` extensions created by **Coreflake1** (NebulaOS Project):

1. Clean the nozzle tip of any hard cold plastic residue.
2. From GuppyScreen, navigate to **Calibration** $\rightarrow$ **Auto Z-Offset**, or send via Mainsail console:
   ```gcode
   Z_OFFSET_CALIBRATION
   ```
3. **Calibration Sequence**:
   * The toolhead heats to wipe temperature and cleans the nozzle against the rear silicone wiper pad (`[nozzle_clear]`).
   * The bed probes physical contact using the nozzle loadcell sensor.
   * The CR-Touch deploys and measures the optical-vs-mechanical trigger delta.
   * The calibrated offset is automatically persisted to `printer.cfg`.

### 3. Bed Mesh Levelling

1. Heat the bed to your normal printing temperature (e.g. 60°C for PLA).
2. Tap **Bed Mesh** $\rightarrow$ **Calibrate** on GuppyScreen, or run in the console:
   ```gcode
   BED_MESH_CALIBRATE
   ```
3. The CR-Touch probe will measure a high-precision 9×9 bicubic grid across the build surface.
4. Save the generated mesh profile:
   ```gcode
   SAVE_CONFIG
   ```

### 4. Input Shaping & Resonance Calibration (ADXL345)

RosetteOS supports the official Creality USB-C ADXL345 accelerometer plugged into the side port of the Nebula Pad:

1. Mount the ADXL345 accelerometer to the toolhead or print bed.
2. Connect the sensor cable to the USB-C host port on the side of the Nebula Pad.
3. In Mainsail console, execute resonance testing:
   ```gcode
   AXES_SHAPER_CALIBRATION
   ```
4. The system calculates optimal shaper frequencies (e.g. `mzv`, `ei`, `2hump_ei`) for both X and Y axes and saves the settings automatically.

---

## 6. Slicer Configuration

You can slice your 3D models using **OrcaSlicer**, **PrusaSlicer**, **Cura**, or **Bambu Studio**.

### Setting Up Direct Upload via Moonraker

1. Open your slicer's **Printer Settings**.
2. Under **Print Host / Connection**:
   * **Host Type**: `OctoPrint / Moonraker`
   * **Host URL / IP**: `http://rosetteos.local` (or `http://<printer-ip>`)
   * **API Key**: Leave blank (Moonraker allows local network access by default).
3. Click **Test** to verify connection.
4. You can now slice and click **Upload and Print** directly from your slicer!

---

## 7. Exploring the RosetteOS AppStore

RosetteOS includes an integrated package manager and AppStore:

* **On GuppyScreen**: Open **AppStore** to browse, install, and manage extensions directly from the touchscreen.
* **Via SSH Command Line**:
  ```bash
  # View available extensions
  rosetteos-app list

  # Install popular extensions
  rosetteos-app install mobileraker   # Push notifications to phone app
  rosetteos-app install spoolman      # Filament spool inventory tracking
  rosetteos-app install octoapp       # Companion plugin for OctoApp mobile client
  ```

---

## Next Steps

Now that your printer is connected and calibrated:
* Explore **[Probing & Calibration](Probing-and-Calibration)** for detailed strain-gauge tuning, PID tuning, and rotation distance checks.
* Review **[Printer Profiles](Printer-Profiles)** to learn about multi-printer switching and profile creation.
* Bookmark **[Updating Firmware](Updating-Firmware)** to learn how atomic SWUpdate updates keep your system current.
