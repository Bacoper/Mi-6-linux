<div align="center">

# 📱 Xiaomi Mi 6 (`sagit`) — Native Fedora Linux

**Development Day 16 · December 6, 2026**

[![OS](https://img.shields.io/badge/OS-Fedora_Linux_45_ARM64-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)](https://fedoraproject.org/)
[![Desktop](https://img.shields.io/badge/Desktop-KDE_Plasma_6.8.1_Wayland-1D99F3?style=for-the-badge&logo=kde&logoColor=white)](https://kde.org/)
[![Kernel](https://img.shields.io/badge/Kernel-6.0.0--sagit--fedora-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.kernel.org/)
[![GPU](https://img.shields.io/badge/GPU-Adreno_540_%7C_Mesa_Freedreno-EC1C24?style=for-the-badge&logo=qualcomm&logoColor=white)](https://docs.mesa3d.org/drivers/freedreno.html)
[![USB-C](https://img.shields.io/badge/USB--C-Docking_%26_5.059V_OTG_Working-2EA44F?style=for-the-badge&logo=usb&logoColor=white)](#6-usb-c-dual-role-powered-otg--docking)
[![Audio](https://img.shields.io/badge/Audio-TFA9888_CoolFlux_Bypass-9B59B6?style=for-the-badge&logo=pipewire&logoColor=white)](#8-audio-subsystem--coolflux-bypass-breakthrough)
[![Status](https://img.shields.io/badge/Status-Active_Development_(Slower_Pace)-orange?style=for-the-badge)](#development-pace--personal-note)

*Transforming the 2017 Xiaomi Mi 6 (`MSM8998`) into a bare-metal, hardware-accelerated, dockable ARM64 Linux pocket computer—no Android HALs, no Halium, no `libhybris`, no chroots.*

<br>

<img src="docs/images/kmscube-sagit.jpg" alt="Xiaomi Mi 6 running hardware-accelerated 3D rendering on native Fedora Linux" width="440">

</div>

---

## Development Pace & Personal Note

> **Project Pacing Update — School Restart & Burnout Recovery:**
>
> Over two weeks of non-stop kernel debugging, DSP reverse engineering, register-level hardware flight recording, and late-night experimentation pushed my mental state to the absolute edge—the deep research grind genuinely almost destroyed me.
>
> With school starting back up, **development is intentionally slowing down** so I can get real sleep and reset instead of pulling all-nighters through school nights. The project is **not** abandoned or cancelled; updates, kernel cleanups, and upstream collaboration will simply move at a healthier, sustainable pace.

---

## Table of Contents

- [1. Executive Summary & Architectural Overview](#1-executive-summary--architectural-overview)
- [2. Overall Subsystem Progress](#2-overall-subsystem-progress)
- [3. Complete Hardware Status Tables](#3-complete-hardware-status-tables)
  - [3.1 Boot & Operating System](#31-boot--operating-system)
  - [3.2 CPU, GPU & Display](#32-cpu-gpu--display)
  - [3.3 Audio Subsystem](#33-audio-subsystem)
  - [3.4 USB-C & Charging](#34-usb-c--charging)
  - [3.5 Wireless & Modem](#35-wireless--modem)
  - [3.6 Sensors & Physical Hardware](#36-sensors--physical-hardware)
  - [3.7 Video & Cameras](#37-video--cameras)
  - [3.8 Power Management & Desktop Usability](#38-power-management--desktop-usability)
- [4. Hardware & Software Stack Specifications](#4-hardware--software-stack-specifications)
- [5. Boot Chain & Partition Architecture](#5-boot-chain--partition-architecture)
- [6. USB-C Dual-Role, Powered OTG & Docking](#6-usb-c-dual-role-powered-otg--docking)
- [7. Graphics & Kernel Bring-Up (Adreno 540 / FD540)](#7-graphics--kernel-bring-up-adreno-540--fd540)
- [8. Audio Subsystem — CoolFlux Bypass Breakthrough](#8-audio-subsystem--coolflux-bypass-breakthrough)
- [9. Deep Diagnostic Infrastructure & Telemetry Findings](#9-deep-diagnostic-infrastructure--telemetry-findings)
- [10. Dirac C1 Reverse Engineering & EasyEffects DSP](#10-dirac-c1-reverse-engineering--easyeffects-dsp)
- [11. Battery Telemetry, Wireless & Qualcomm Daemons](#11-battery-telemetry-wireless--qualcomm-daemons)
- [12. Upstream Collaboration (TFA2 & PMI8998 Haptics)](#12-upstream-collaboration-tfa2--pmi8998-haptics)
- [13. GRUB Boot Profiles & Preserved Artifacts](#13-grub-boot-profiles--preserved-artifacts)
- [14. Next Development Priorities](#14-next-development-priorities)
- [15. Complete Development Timeline (Days 1–16)](#15-complete-development-timeline-days-116)

---

## 1. Executive Summary & Architectural Overview

The **Xiaomi Mi 6 (`sagit`)** has progressed far beyond an initial kernel-boot experiment and now operates as a **native, hardware-accelerated, dockable ARM64 Linux computer** running **Fedora Linux 45** and **KDE Plasma 6.8.1 (Wayland)** directly on bare metal.

Unlike hybrid or container-based mobile Linux systems (such as Halium or Ubuntu Touch), this installation uses zero Android vendor blobs or `libhybris` translation layers. Instead, it boots via **EDK2 UEFI** and **GRUB2** into a custom-patched **`6.0.0-sagit-fedora`** Linux kernel that mounts a native **EXT4** root filesystem on internal **UFS** storage and drives the GPU, display panel, USB-C dual-role controller, charging ICs, sensors, audio codec, smart amplifier, and wireless chipset directly through Linux subsystems.

### Major Milestones Reached as of Day 16 (December 6, 2026)

1. **Dockable USB-C Dual-Role & Powered OTG:** Verified `5.059 V` VBUS boost output, automatic USB-C orientation handling, USB keyboards, USB mice, unpowered hubs, **powered USB-C docking with simultaneous charging in host mode**, automatic VBUS power handoff, and SSH/networking over USB (`CDC ECM`).
2. **CoolFlux Audio Bypass Breakthrough:** Bypassed the proprietary CoolFlux DSP protection routine that previously triggered false right-channel shutdowns (`ACKDMG`), eliminating unwanted amplifier shutdowns while implementing stereo channel processing, high-pass filtering, and PCM amplitude protection in userspace. Bluetooth audio is also verified working.
3. **Hardware-Accelerated Desktop & Sensors:** Full **Adreno 540 (`Mesa Freedreno FD540`)** OpenGL compositing, touchscreen input, and **InvenSense `ICM20690`** automatic screen rotation are operational daily.

> **Important Note on Remaining Hardware:** Many unverified features (gyroscope, compass, ambient light sensor, cellular telephony, GPS, and Qualcomm Venus hardware video decode) are **untested rather than confirmed broken**—several may only require firmware placement, Device Tree wiring, or existing driver configuration rather than writing new drivers from scratch.

---

## 2. Overall Subsystem Progress

*Subjective engineering completion estimates by subsystem as of December 6, 2026 (not a raw pinout/hardware coverage count):*

| Subsystem | Progress | Visual Bar | Current Engineering State |
| :--- | :---: | :--- | :--- |
| **Boot & Operating System** | **95%** | `███████████████████░` | EDK2 → rEFInd → GRUB → Fedora ARM64 UFS boot rock-solid; SELinux enforcing disabled |
| **USB-C & Charging** | **95%** | `███████████████████░` | Powered OTG, USB-C docking, simultaneous host+charge, orientation, and ECM SSH working |
| **Display & Graphics** | **85%** | `█████████████████░░░` | Adreno 540 OpenGL, DRM/KMS, DSI panel, touch, and KDE compositing working; DVFS tuning left |
| **Wi-Fi & Bluetooth** | **85%** | `█████████████████░░░` | 2.4/5 GHz Wi-Fi, internet, Bluetooth, and Bluetooth audio working; occasional boot init hiccups |
| **Audio** | **70%** | `██████████████░░░░░░` | CoolFlux bypass stops shutdowns; PipeWire/ALSA/BT working; needs higher loudness & earpiece cap |
| **Sensors** | **30%** | `██████░░░░░░░░░░░░░░` | Accelerometer, auto-rotation, and power button working; gyro, compass, prox, ALS, haptics untested |
| **Power Management** | **30%** | `██████░░░░░░░░░░░░░░` | Battery operation, charging, and fuel gauge telemetry working; suspend/resume & deep sleep pending |
| **Cellular Functionality** | **20%** | `████░░░░░░░░░░░░░░░░` | `QRTR`, `diag-router`, `rmtfs`, `pd-mapper`, `tqftpserv` active; SIM, LTE, SMS, calls unverified |
| **Video Acceleration** | **5%** | `█░░░░░░░░░░░░░░░░░░░` | H.264 software playback currently failing (suspected FFmpeg codecs); Qualcomm Venus unverified |
| **Cameras** | **0%** | `░░░░░░░░░░░░░░░░░░░░` | Front, rear main, rear telephoto, ISP (`CAMSS`), and flash not yet configured |

---

## 3. Complete Hardware Status Tables

| Status Badge | Definition |
| :--- | :--- |
| 🟢 **Working** | Physically verified and operational in current builds |
| 🟡 **Partial / Experimental** | Functional with known limitations, conservative caps, or pending validation |
| 🔴 **Not Working** | Currently failing, too quiet, or disabled pending safe implementation |
| ⚪ **Unverified** | Not yet tested, configured, or wired in Device Tree / userspace |

### 3.1 Boot & Operating System

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **EDK2 UEFI** | 🟢 Working | MSM8998 UEFI firmware environment boots reliably |
| **rEFInd** | 🟢 Working | Graphical UEFI boot manager operational |
| **GRUB ARM64** | 🟢 Working | Multi-profile kernel + DTB loader |
| **Native Fedora ARM64** | 🟢 Working | Fedora 45 `aarch64` running natively on bare metal |
| **Internal UFS Storage** | 🟢 Working | EXT4 root partition & FAT32 EFI partition |
| **Kernel Module Loading** | 🟢 Working | Out-of-tree `.ko` modules load cleanly |
| **systemd** | 🟢 Working | Full service management & userspace initialization |
| **Mass Storage Mode** | 🟢 Working | USB mass storage gadget functional |
| **Reboot** | 🟢 Working | Clean software reboot cycle |
| **SELinux Enforcing** | 🟡 Currently disabled | Disabled during active bring-up |

### 3.2 CPU, GPU & Display

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **Snapdragon 835 CPU** | 🟢 Working | All 8 Kryo 280 cores active |
| **Adreno 540 GPU** | 🟢 Working | Hardware rendering initialized without SMMU faults |
| **Mesa Freedreno** | 🟢 Working | Open-source `FD540` userspace graphics stack |
| **Hardware-Accelerated OpenGL** | 🟢 Working | Verified via `kmscube` and desktop compositing |
| **DRM/KMS** | 🟢 Working | Native Qualcomm MDSS/DPU display pipeline |
| **DSI Display Panel** | 🟢 Working | 1080 × 1920 JDI LCD (`DSI-1`) |
| **Display Backlight** | 🟢 Working | Brightness adjustment functional |
| **Touchscreen** | 🟢 Working | Multi-touch input with rotation matrix sync |
| **KDE Plasma** | 🟢 Working | Full desktop environment on Wayland |
| **Desktop Compositing** | 🟢 Working | Hardware-accelerated KWin Wayland compositor |
| **Smooth Desktop Animations** | 🟡 Needs optimization | Occasional window-drag micro-stutter |
| **Dynamic GPU Frequency Scaling** | 🟡 Needs optimization | Capped conservatively; higher OPPs need qualification |
| **CPU Frequency & Power Optimization** | 🟡 Needs investigation | Big.LITTLE scheduling and governor tuning pending |
| **Vulkan / Turnip** | ⚪ Unverified | Freedreno Turnip Vulkan driver not yet tested |

### 3.3 Audio Subsystem

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **ALSA** | 🟢 Working | Qualcomm ADSP / `MultiMedia1` sound card registered |
| **PipeWire** | 🟢 Working | Primary audio server operational |
| **WirePlumber** | 🟢 Working | Session and policy manager operational |
| **Bluetooth Audio** | 🟢 Working | Wireless audio playback verified on Bluetooth speakers |
| **`TFA9888` Amplifier** | 🟢 Working in bypass | Operates cleanly when CoolFlux DSP protection is bypassed |
| **Internal Speaker Playback** | 🟡 Experimental | Plays audio without shutting down; volume currently low |
| **CoolFlux Bypass** | 🟢 Working | Prevents false right-channel `ACKDMG` shutdown trips |
| **Unwanted Amplifier Shutdown** | 🟢 Resolved in bypass testing | Amplifier stays powered across sustained playback |
| **Stereo Channel Processing** | 🟢 Implemented | Userspace stereo routing and channel balancing active |
| **High-Pass Filtering** | 🟢 Implemented | Protects small drivers from excessive sub-bass excursion |
| **PCM Amplitude Protection** | 🟢 Implemented | Userspace peak limiting active |
| **Normal Speaker Loudness** | 🔴 Currently too quiet | Output ceiling kept low for safety in bypass mode |
| **Separate Earpiece Volume Limits** | 🔴 Not implemented yet | Needs independent gain cap for the upper earpiece |
| **CoolFlux Adaptive Speaker Protection** | 🔴 Disabled in bypass | Hardware DSP protection disabled; needs independent replacement |
| **Microphone** | ⚪ Unverified | Internal DMIC / headset mic capture not yet tested |
| **3.5 mm USB-C Audio Adapter** | ⚪ Unverified | Analog/digital USB-C dongle audio untested |
| **USB Audio Devices** | ⚪ Unverified | External USB DACs/headsets untested |

> **⚠️ Audio Safety Warning:** The current internal speaker configuration is an **experimental bypass implementation**. Use carefully and avoid pushing gain ceilings until independent thermal/excursion speaker protection and per-channel output limits (especially for the upper earpiece) are validated.

### 3.4 USB-C & Charging

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **USB Peripheral Mode** | 🟢 Working | Connects cleanly to host PCs |
| **USB OTG Host Mode** | 🟢 Working | `DWC3` / `xHCI` host mode active on demand |
| **USB Keyboard** | 🟢 Working | Enumerates and types natively in KDE |
| **USB Mouse** | 🟢 Working | Pointer input verified in desktop session |
| **Unpowered USB Hubs** | 🟢 Working | Powered directly by phone's 5 V boost output |
| **Powered USB-C Docking** | 🟢 Working | Docked peripheral expansion operational |
| **Charging While in Host Mode** | 🟢 Working | Simultaneous USB host operation + battery charging verified |
| **Automatic VBUS Power Handoff** | 🟢 Working | Clean transition between sink charging and source boost |
| **USB-C Orientation Handling** | 🟢 Working | CC pin orientation detection functioning |
| **USB Networking (`CDC ECM`)** | 🟢 Working | IP networking over USB cable operational |
| **SSH Over USB** | 🟢 Working | Reliable headless/tethered shell access |
| **`PMI8998` OTG Boost Converter** | 🟢 Working | Generates nominal `5.059 V` VBUS output |
| **`SMB1381` Charger Coordination** | 🟢 Working | Parallel charger interlocks prevent reverse-current conflicts |
| **Conservative 500 mA Charging** | 🟢 Working | Safe net battery charging verified |
| **Fast Charging** | 🟡 Intentionally restricted | Held at conservative current limits pending thermal/QC validation |
| **Physical USB Mass Storage Accessories** | ⚪ Needs verification | External USB flash drives / SSDs pending test |
| **DisplayLink External Monitors** | ⚪ Untested | USB video adapters not yet tested |

### 3.5 Wireless & Modem

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **2.4 GHz Wi-Fi** | 🟢 Working | Associates and passes traffic (`WCN3990` / `ath10k_snoc`) |
| **5 GHz Wi-Fi** | 🟢 Working | High-band association and internet access working |
| **Internet Connectivity** | 🟢 Working | Package management, SSH, and browsing functional |
| **Bluetooth** | 🟢 Working | `hci_qca` controller and firmware operational |
| **Bluetooth Speakers** | 🟢 Working | Audio streaming verified |
| **Wi-Fi Boot Stability** | 🟡 Occasional initialization issues | Intermittent firmware/probe hiccups on cold boot |
| **Qualcomm Modem Firmware** | 🟡 Boots, stability needs work | `MPSS` remoteproc starts; occasional watchdog resets |
| **`QRTR` Communication** | 🟢 Operational | Qualcomm IPC Router transport active |
| **`diag-router`** | 🟢 Working | Diagnostic routing daemon running |
| **`rmtfs`** | 🟢 Working | Remote filesystem service for modem EFS active |
| **`pd-mapper`** | 🟢 Working | Protection domain mapper active |
| **`tqftpserv`** | 🟢 Working | TFTP firmware transfer service active |
| **SIM Card Detection** | ⚪ Unverified | SIM tray / UIM detection untested |
| **Mobile Data / LTE** | ⚪ Unverified | Cellular packet data untested |
| **SMS** | ⚪ Unverified | Messaging untested |
| **Cellular Calls** | ⚪ Unverified | Voice routing untested |
| **GPS / GNSS** | ⚪ Unverified | Location services untested |
| **NFC** | ⚪ Unverified | NFC controller untested |

### 3.6 Sensors & Physical Hardware

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **Accelerometer** | 🟢 Working | InvenSense `ICM20690` (`IIO`) reporting acceleration |
| **Automatic Screen Rotation** | 🟢 Working | Native KDE Wayland display + touch rotation |
| **Power Button** | 🟢 Working | Key events registered cleanly |
| **Battery Fuel Gauge Monitoring** | 🟡 Implemented, needs validation | Custom read-only `PMI8998` monitor exposes %, V, A, °C |
| **Gyroscope** | ⚪ Unverified | Angular velocity channels untested |
| **Compass** | ⚪ Unverified | Magnetometer untested |
| **Proximity Sensor** | ⚪ Unverified | Ear proximity detection untested |
| **Ambient Light Sensor** | ⚪ Unverified | Auto-brightness sensor untested |
| **Vibration Motor / Haptics** | ⚪ Unverified | Planned port of upstream `PMI8998` haptics driver |
| **Fingerprint Reader** | ⚪ Unverified | Front capacitive sensor untested |
| **Notification LED** | ⚪ Unverified | RGB/white LED control untested |
| **Thermal Sensors** | ⚪ Full functionality unverified | SoC/PMIC thermal zones need full audit |

### 3.7 Video & Cameras

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **H.264 Video Playback** | 🔴 Currently failing | Playback fails in userspace players |
| **Full FFmpeg Codec Support** | 🟡 Suspected missing packages | Likely missing Fedora patent-encumbered codec builds |
| **Qualcomm Venus Video Decoding** | ⚪ Unverified | Hardware `venus` V4L2 decoder not yet enabled/tested |
| **Qualcomm Venus Video Encoding** | ⚪ Unverified | Hardware `venus` V4L2 encoder not yet tested |
| **Hardware H.265 Decoding** | ⚪ Unverified | HEVC hardware decode untested |
| **Front Camera** | ⚪ Unverified | Sensor & `CAMSS` pipeline unconfigured |
| **Rear Main Camera** | ⚪ Unverified | Sony IMX386 pipeline unconfigured |
| **Rear Telephoto Camera** | ⚪ Unverified | Samsung S5K3M3 pipeline unconfigured |
| **Qualcomm Camera ISP** | ⚪ Unverified | `CAMSS` / CSIPHY / VFE not yet brought up |
| **Camera Flash** | ⚪ Unverified | Dual-LED flash controller untested |

### 3.8 Power Management & Desktop Usability

| Feature | Status | Notes |
| :--- | :--- | :--- |
| **Battery-Powered Operation** | 🟢 Working | Runs untethered on internal Li-Po battery |
| **USB Charging** | 🟢 Working | Charges from wall adapters, PCs, and powered docks |
| **Desktop Usability** | 🟢 Working | Full KDE Plasma desktop usable via touch or docked KB/mouse |
| **Battery Life Optimization** | 🟡 Needs work | Idle power draw not yet tuned |
| **Thermal Management Optimization** | 🟡 Needs verification | Thermal throttling profiles need qualification |
| **Mobile-Friendly KDE Interface** | 🟡 Planned | Scaling, touch targets, and on-screen keyboard layout tuning |
| **Suspend / Resume** | ⚪ Unverified | System sleep transitions untested |
| **Deep Sleep** | ⚪ Unverified | `RPM` / `PSCI` deep power collapse unverified |
| **Per-Application CPU Management** | ⚪ Planned | Resource/cgroup prioritization planned |
| **Automatic Efficiency-Core Scheduling** | ⚪ Planned | Background task pinning to silver Kryo cores planned |

---

## 4. Hardware & Software Stack Specifications

| Layer | Specification |
| :--- | :--- |
| **Device Model** | Xiaomi Mi 6 (`2017 Flagship`) |
| **Board Codename** | `sagit` |
| **System-on-Chip** | Qualcomm Snapdragon 835 (`MSM8998`, 10 nm FinFET) |
| **CPU Architecture** | Octa-core ARMv8-A Kryo 280 (4× 2.45 GHz Performance + 4× 1.90 GHz Efficiency) |
| **GPU Architecture** | Qualcomm Adreno 540 (`FD540`) |
| **Userspace Graphics** | Mesa Freedreno (`EGL` / `GLES 3.2` / `OpenGL` / `KWin Wayland`) |
| **Operating System** | Fedora Linux 45 (`aarch64` / ARM64) |
| **Kernel Version** | `6.0.0-sagit-fedora` (custom out-of-tree patched baseline) |
| **Desktop Shell** | KDE Plasma 6.8.1 on Wayland (full desktop, mobile-tuned) |
| **Bootloader Stack** | Qualcomm XBL/ABL → EDK2 UEFI → rEFInd → GRUB2 |
| **Storage Layout** | UFS 2.1 (`EXT4` Linux Root · `FAT32` EFI System Partition) |
| **USB & Charging ICs** | `DWC3` / `xHCI` + `PMI8998` (Primary/Boost) + `SMB1381` (Parallel Charger) |
| **Audio Codec & DSP** | Qualcomm `WCD9335` Codec + Hexagon `ADSP` (`Q6ASM` / `APR`) |
| **Speaker Amplifier** | NXP `TFA9888` Smart Amplifier (`rev 0x2c88`, `AAC` dual-speaker variant) |
| **Wireless Combo** | Qualcomm `WCN3990` (Wi-Fi 802.11a/b/g/n/ac + Bluetooth 5.0) |
| **PMIC & Fuel Gauge** | Qualcomm `PM8998` + `PMI8998` |
| **Inertial Sensor** | InvenSense `ICM20690` 6-Axis Accelerometer / Gyroscope |

---

## 5. Boot Chain & Partition Architecture

The Xiaomi Mi 6 boots native Fedora without altering the stock Qualcomm bootloader chain (`XBL`/`ABL`), using an EDK2 UEFI image flashed to the boot partition to initialize core hardware and pass control to standard Linux UEFI bootloaders.

```text
┌──────────────────────┐
│ Qualcomm XBL / ABL   │  Hardware initialization & fastboot interface
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ EDK2 / Tianocore     │  MSM8998 UEFI firmware environment
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ rEFInd Boot Manager  │  Graphical UEFI boot selection
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ GRUB2 (ARM64 EFI)    │  Loads vmlinuz-6.0.0-sagit-fedora, initramfs & sagit.dtb
└──────────┬───────────┘
           ▼
┌──────────────────────┐
│ Fedora Linux 45      │  Mounts UFS EXT4 rootfs → systemd → SDDM / KDE Plasma Wayland
└──────────────────────┘
```

---

## 6. USB-C Dual-Role, Powered OTG & Docking

One of the most significant breakthroughs of the project has been turning the Mi 6's USB-C port into a fully functional **dual-role power and data interface** capable of **powered USB OTG, USB-C docking, and simultaneous host mode + charging**.

### Multi-Chip USB Architecture

On `MSM8998`, `DWC3` only handles USB data signaling—supplying 5 V to external peripherals or coordinating docked power requires orchestrating the PMIC boost converter and dual charging ICs:

```text
┌───────────────────┐     ┌──────────────────────┐     ┌───────────────────────┐
│ Linux Role Switch │────▶│ PMI8998 PMIC / Boost │────▶│ USB-C VBUS (5.059 V)  │
│ (CC Orientation)  │     │ & Type-C State Logic │     │ & CC1/CC2 Pins        │
└─────────┬─────────┘     └──────────┬───────────┘     └───────────┬───────────┘
          │                          │                             │
          ▼                          ▼                             ▼
┌───────────────────┐     ┌──────────────────────┐     ┌───────────────────────┐
│ MSM8998 DWC3/xHCI │     │ SMB1381 Parallel Chg │     │ RRADC / TADC Sensors  │
│ (USB2 480 Mbps)   │     │ (Interlock & Dock)   │     │ (Fresh VBUS Checks)   │
└───────────────────┘     └──────────────────────┘     └───────────────────────┘
```

### How 22 Experimental Versions Led to Working OTG & Docking

1. **Host Mode Without VBUS Control (`V1–V9`):** Forcing `DWC3` into host mode enabled `xHCI` data lines without starting the `PMI8998` 5 V boost converter.
2. **Inherited EDK2 Boost State (`V17`):** Disassembling EDK2 binaries revealed firmware code capable of configuring `PMI8998` boost with a `1.5 A` current limit and leaving it active across `ExitBootServices`, explaining an early anomalous boot where an unpowered hub worked without a Linux VBUS driver.
3. **Early 250 mA Overcurrent Trips (`V10–V11`):** Early direct Linux activation attempts tripped overcurrent protection ~33 ms after startup while using an overly tight **`250 mA`** converter limit and incomplete `SMB1381` coordination.
4. **Qualification Deadlock (`V19–V22`):** Subsequent versions added strict pre-start checks (`source_qualification_blockers=0f`), preventing the driver from ever physically firing the boost converter despite passing virtual ARM64 tests.
5. **Working Native Implementation (`sagit.usb_native=1`):** Reconstructing the activation sequence from stock Xiaomi `sagit` Android kernel sources, EDK2 `MSM8998` firmware, and `PMI8998` Type-C/VBUS references resolved the deadlock:
   - Raised the `PMI8998` converter protection limit from `250 mA` to **`1500 mA`** to handle capacitive inrush cleanly.
   - Coordinated `PMI8998` and `SMB1381` charger interlocks with hardware CC orientation detection and fresh `RRADC` VBUS checks.
   - Verified `5.059 V` VBUS generation, unpowered hubs, USB keyboards, USB mice, powered USB-C docking with simultaneous charging, and automatic VBUS shutdown upon disconnect—with **zero OTG faults**.

---

## 7. Graphics & Kernel Bring-Up (Adreno 540 / FD540)

Achieving hardware-accelerated 3D rendering on the Adreno 540 was the defining technical milestone of early bring-up. Initial boots suffered from black screens, silent kernel panics, deferred driver probes, missing clock dependencies, and GPU ringbuffer stalls.

### Root Causes Diagnosed & Fixed

1. **EFI Framebuffer to Native DRM/KMS Handover:** Configured GRUB to explicitly pass the patched `MSM8998` Device Tree Blob (`dtb`) and sequenced panel power rails so `simpledrm` hands display scanout cleanly to Qualcomm's native `DPU`/`MDSS` controller (`DSI-1`).
2. **Qualcomm Clock Controller (`GCC` & `GPUCC`) Initialization:** Corrected clock gating and droop-detector register setup in `gpucc-msm8998` so `gfx3d` powers up without hanging the bus.
3. **Adreno A5xx Power Management & Preemption Sequencing:** Ordered `RBBM` software resets inside `a5xx_pm_resume()` *before* `devfreq` frequency resumption, serialized preemption triggers, and fixed ringbuffer emptiness checks.
4. **Ringbuffer Read-Pointer (`RPTR`) Shadow-Address Fix:** Mapped shadow memory *before* calculating `rptr_addr` in `msm` DRM, completely eliminating `iova=00000000` SMMU write faults.

### Quantitative Rendering Verification

- **18 / 18** automated offscreen Mesa/Freedreno rendering stages passed with **zero** `IOVA=0x00000000` SMMU faults.
- **131** exact framebuffer pixel-readback checks and **66** native GPU fence completions verified.
- **On-Screen Presentation:** Verified physical `kmscube` rendering and full **KWin Wayland** hardware compositing.

---

## 8. Audio Subsystem — CoolFlux Bypass Breakthrough

Audio was the longest-running hardware blocker on the Mi 6. While digital routing through Qualcomm's `ADSP` (`Q6ASM`/`APR`) and `WCD9335` worked early on, the NXP **`TFA9888`** smart amplifier (`rev 0x2c88`, `AAC` dual-speaker variant) repeatedly triggered right-channel protection shutdowns (`SPKS` / `SPKSR` / `ISTSPKS` / `ACKDMG`) during music playback—even at `-60 dB` attenuation.

### Breakthrough: CoolFlux Bypass + Userspace DSP Protection

By placing the `TFA9888` into **CoolFlux bypass mode**, the amplifier no longer relies on the proprietary CoolFlux damage estimator that was falsely tripping `ACKDMG` on the bottom loudspeaker:

- **Unwanted Amplifier Shutdowns Resolved:** Sustained playback no longer kills the amplifier mid-track.
- **Userspace Safety Chain Active:** Because CoolFlux's hardware adaptive protection is disabled in bypass mode, stereo channel processing, **high-pass filtering** (to prevent sub-bass diaphragm over-excursion), and **PCM amplitude limiting** are enforced in userspace via PipeWire/EasyEffects.
- **Bluetooth Audio Working:** Wireless audio playback to Bluetooth speakers is also verified working.
- **Remaining Audio Work:** Increase safe bottom-speaker loudness (currently conservative/quiet) while implementing **separate volume limits for the upper earpiece** so it cannot be overdriven.

---

## 9. Deep Diagnostic Infrastructure & Telemetry Findings

Before achieving CoolFlux bypass, a custom kernel diagnostic suite was built to capture exact pre-fault hardware and DSP states:

- **Historical Journal Scanner:** Correlated boot IDs, `GPIO100` probe states, ALSA card registration, and fault flags across 37 recorded boots.
- **Zero-Overhead Hardware Flight Recorder:** Rolling **64-record ring buffer** capturing amplifier status, clock lock, TDM/MI2S routing, gain, `VDDD`/`VBAT` supply, temperature, and fault flags without adding I2C bus contention.
- **Enhanced CoolFlux DSP Collector:** Rolling **24-frame DSP telemetry buffer** recording estimated voice-coil temperature (`41.25 / 90.0` limit), estimated diaphragm excursion (`~0.00`), limiter gain (`1.0`), and damage-estimator words (`0, 0, 0`)—proving the `ACKDMG` trips were not caused by actual thermal overheating or sustained physical over-excursion.

---

## 10. Dirac C1 Reverse Engineering & EasyEffects DSP

- **Dirac C1 Reconstruction:** Dissected Xiaomi's proprietary Android audio calibration (`dirac_resource.dar`, `dirac_resource.so`, `libdirac-capiv2.so`, and Qualcomm `ACDB` databases) and reconstructed candidate **Xiaomi C1** speaker compensation curves (100-tap linear-phase FIR filters + 80 mathematically verified recursive IIR biquad sections across 44.1 kHz and 48 kHz).
- **Offline EasyEffects Stack:** Deployed `EasyEffects 8.2.8` and `Linux Studio Plugins (LSP) 1.2.37` (`19/19` LV2 plugins verified offline) to provide real-time high-pass filtering, downward compression, and brickwall PCM amplitude protection.

---

## 11. Battery Telemetry, Wireless & Qualcomm Daemons

- **Battery Fuel Gauge (`sagit_pmi8998_monitor.ko`):** Custom read-only kernel module polling `PMI8998` fuel-gauge registers safely without modifying factory calibration, exposing live battery percentage, voltage, current, and temperature to KDE Plasma / `UPower`.
- **Wi-Fi (`WCN3990` / `ath10k_snoc`):** Both **2.4 GHz** and **5 GHz** bands connect and pass internet traffic, though occasional cold-boot initialization hiccups still occur.
- **Qualcomm Userspace Services:** `diag-router`, `pd-mapper`, `rmtfs`, and `tqftpserv` are installed, enabled, and running under `systemd` alongside `QRTR` IPC transport.

---

## 12. Upstream Collaboration (TFA2 & PMI8998 Haptics)

Contact with Linux kernel developer **David Heidelberg** opened a direct path toward cleaner, upstream-aligned drivers:

- **Open-Source `TFA2` / `TFA9888` Driver:** Confirmed that the `TFA9888` belongs to the TFA2 generation and is a strong candidate for open-source Linux driver support paired with userspace thermal/excursion protection modeled after Asahi Linux's `speakersafetyd`.
- **`PMI8998` Haptics Lead:** Identified his upstream `PMI8998` haptics driver as a direct reference for bringing up the vibration motor on `MSM8998`.

### Upstream Reference Repositories

- [Asahi Linux `speakersafetyd`](https://github.com/asahilinux/speakersafetyd) — Open-source userspace speaker protection daemon
- [NXP `tfa98xx` Reference Driver Source](https://github.com/nxpsw/tfa98xx) — Reference register and initialization source
- [EDK2 MSM8998 Porting Reference](https://github.com/edk2-porting/edk2-msm) — Qualcomm MSM8998 UEFI firmware reference

---

## 13. GRUB Boot Profiles & Preserved Artifacts

The device maintains an isolated multi-boot GRUB menu so experimental kernel, USB-C, or audio changes never risk breaking the daily desktop environment:

| GRUB Menu Entry | Purpose |
| :--- | :--- |
| **1. Fedora Linux - Xiaomi Mi 6 - KDE Plasma** *(Default)* | Stable daily driver desktop baseline |
| **2. USB-C Native OTG & Docking (`sagit.usb_native=1`)** | Dual-role USB-C, `5.059 V` VBUS OTG, and powered docking profile |
| **3. Fedora Linux - Xiaomi Mi 6 - KDE Plasma - Audio Deep Diagnostics** | Isolated build with 64-entry HW + 24-entry DSP flight recorders |
| **4. KDE Plasma - Speaker Disabled** | Boots full KDE desktop with internal speaker amplifier powered down |
| **5. KDE Plasma - Hardware Development Tests / Console Recovery** | Sandbox testing & text-mode recovery environment |

All golden audio baselines, USB OTG physical receipts (`PHYSICAL_RESULT.md`), historical boot journals, decoded flight-recorder dumps, and DTB backups are archived under `~/Downloads/mi6-clean/`.

---

## 14. Next Development Priorities

1. **Audio Loudness & Per-Channel Protection:** Increase bottom loudspeaker loudness safely while implementing separate volume limits for the upper earpiece and validating independent thermal/excursion speaker protection.
2. **Video Codecs (Software Playback):** Fix basic H.264 software video playback in userspace by resolving missing FFmpeg codec packages on Fedora ARM64.
3. **Qualcomm Venus Hardware Video Acceleration:** Enable and verify V4L2 `venus` hardware decoding and encoding (H.264 / H.265).
4. **Performance & Responsiveness Optimization:** Tune CPU frequency governors, efficiency-core scheduling, Adreno 540 `devfreq` OPPs, RAM usage, and KWin desktop animations.
5. **Haptics & Remaining Sensors:** Port `PMI8998` haptics and validate gyroscope, compass, proximity, ambient light, fingerprint reader, and thermal sensors.
6. **Power Management:** Implement and validate suspend/resume, deep sleep power collapse, and idle battery consumption.
7. **Cellular Functionality:** Test SIM detection, LTE mobile data, SMS, and voice calls via `MPSS` and `ModemManager`.
8. **Cameras & ISP (`CAMSS`):** Bring up the dual rear cameras, front camera, flash, and Qualcomm ISP pipeline.

---

## 15. Complete Development Timeline (Days 1–16)

- **Days 1–9 — *Core Kernel, GPU & Desktop Bring-Up*:**
  Progressed from black screens, SMMU `IOVA=0` faults, and failed boots to a hardware-accelerated Fedora 45 KDE Plasma Wayland desktop with working Adreno 540 graphics (`FD540`), touchscreen, Wi-Fi, custom `PMI8998` battery telemetry, and `ICM20690` automatic screen rotation.
- **Days 10–11 — *Audio Diagnostics & Dirac C1 Reverse Engineering*:**
  Built 64-row hardware and 24-row CoolFlux DSP flight recorders, audited Android `ACDB` files, reconstructed 100-tap FIR and 80 IIR Dirac C1 filters, and deployed native PipeWire filter chains.
- **Day 12 — *EasyEffects & Upstream TFA2 Outreach*:**
  Deployed `EasyEffects 8.2.8` and `19/19` LV2 plugins offline, isolated the intermittent `GPIO100` probe failure, and established contact with Linux kernel developer David Heidelberg regarding upstream `TFA9888` and `PMI8998` haptics support.
- **Days 13–15 — *Native USB-C Dual-Role, Powered OTG & Docking*:**
  Iterated through 22 revisions to coordinate `DWC3`, `xHCI`, `PMI8998`, `SMB1381`, and `RRADC`, achieving physically verified `5.059 V` VBUS generation, automatic orientation handling, powered USB-C docking, and simultaneous charging in host mode.
- **Day 16 — *CoolFlux Audio Bypass & Complete Subsystem Audit*:**
  Verified `TFA9888` CoolFlux bypass mode—resolving unwanted amplifier shutdowns during playback—paired with userspace stereo processing, high-pass filtering, PCM amplitude protection, and verified Bluetooth audio.
