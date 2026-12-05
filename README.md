<div align="center">

# 📱 Xiaomi Mi 6 (`sagit`) — Native Fedora Linux

**Development Day 15 · December 5, 2026**

[![OS](https://img.shields.io/badge/OS-Fedora_Linux_45_ARM64-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)](https://fedoraproject.org/)
[![Desktop](https://img.shields.io/badge/Desktop-KDE_Plasma_6.8.1_Wayland-1D99F3?style=for-the-badge&logo=kde&logoColor=white)](https://kde.org/)
[![Kernel](https://img.shields.io/badge/Kernel-6.0.0--sagit--fedora-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.kernel.org/)
[![GPU](https://img.shields.io/badge/GPU-Adreno_540_%7C_Mesa_Freedreno-EC1C24?style=for-the-badge&logo=qualcomm&logoColor=white)](https://docs.mesa3d.org/drivers/freedreno.html)
[![USB-C](https://img.shields.io/badge/USB--C_OTG-5.059V_VBUS_Verified-2EA44F?style=for-the-badge&logo=usb&logoColor=white)](#5-native-usb-c-dual-role--powered-otg)
[![Status](https://img.shields.io/badge/Status-Active_Development_(Slower_Pace)-orange?style=for-the-badge)](#development-pace--personal-note)

*Transforming the 2017 Xiaomi Mi 6 (`MSM8998`) into a bare-metal, hardware-accelerated ARM64 Linux pocket computer—no Android HALs, no Halium, no `libhybris`, no chroots.*

<br>

<img src="docs/images/kmscube-sagit.jpg" alt="Xiaomi Mi 6 running hardware-accelerated 3D rendering on native Fedora Linux" width="440">

</div>

---

## Development Pace & Personal Note

> **Project Pacing Update — School Restart & Burnout Recovery:**
>
> Days of non-stop kernel debugging, DSP reverse engineering, register-level hardware flight recording, and late-night experimentation pushed my mental state to the absolute edge—the deep research grind genuinely almost destroyed me.
>
> With school starting back up, **development is intentionally slowing down** so I can get real sleep and reset instead of pulling all-nighters through school nights. The project is **not** abandoned or cancelled; updates, kernel cleanups, and upstream collaboration will simply move at a healthier, sustainable pace.

---

## Table of Contents

- [1. Overall Project Status & Architecture](#1-overall-project-status--architecture)
- [2. Comprehensive Hardware Compatibility Matrix](#2-comprehensive-hardware-compatibility-matrix)
- [3. Device & Software Stack Specifications](#3-device--software-stack-specifications)
- [4. Boot Chain & Partition Architecture](#4-boot-chain--partition-architecture)
- [5. Native USB-C Dual-Role & Powered OTG](#5-native-usb-c-dual-role--powered-otg)
- [6. Graphics & Kernel Bring-Up (Adreno 540 / FD540)](#6-graphics--kernel-bring-up-adreno-540--fd540)
- [7. Audio Subsystem — Bring-Up & The TFA9888 Blocker](#7-audio-subsystem--bring-up--the-tfa9888-blocker)
- [8. Deep Diagnostic Infrastructure & Telemetry Findings](#8-deep-diagnostic-infrastructure--telemetry-findings)
- [9. Dirac C1 Reverse-Engineering Project](#9-dirac-c1-reverse-engineering-project)
- [10. The EasyEffects & PipeWire Experiment](#10-the-easyeffects--pipewire-experiment)
- [11. Intermittent Amplifier Probe Bug (`GPIO100`)](#11-intermittent-amplifier-probe-bug-gpio100)
- [12. Battery Telemetry & Charging](#12-battery-telemetry--charging)
- [13. Wireless, Bluetooth & Qualcomm Remote Processors](#13-wireless-bluetooth--qualcomm-remote-processors)
- [14. Upstream Collaboration (TFA2 & Haptics)](#14-upstream-collaboration-tfa2--haptics)
- [15. Proposed Future Open-Source Audio Architecture](#15-proposed-future-open-source-audio-architecture)
- [16. GRUB Boot Profiles & Preserved Artifacts](#16-grub-boot-profiles--preserved-artifacts)
- [17. Development Roadmap](#17-development-roadmap)
- [18. Development Timeline (Days 1–15)](#18-development-timeline-days-115)

---

## 1. Overall Project Status & Architecture

The Xiaomi Mi 6 (`sagit`) has been converted from a legacy Android smartphone into a standalone ARM64 Linux system capable of booting and running a full, hardware-accelerated **KDE Plasma Wayland** desktop environment directly on bare metal.

Unlike container-based or Android-kernel hybrid ports (such as Halium or Ubuntu Touch), this port boots an upstream-style Linux kernel via **EDK2 UEFI**, mounts a native **EXT4** root partition on internal **UFS** storage, and drives display, GPU, USB-C dual-role power/data switching, sensors, audio, and wireless hardware directly through Linux kernel drivers and Mesa.

As of **Day 15**, the project has achieved a major hardware milestone with **native, Linux-controlled USB-C dual-role switching and 5 V VBUS OTG power generation**, allowing the handset to charge normally, dynamically switch into powered USB host mode to drive an unpowered hub and keyboard, and return cleanly to charging without rebooting.

---

## 2. Comprehensive Hardware Compatibility Matrix

| Legend | Meaning |
| :--- | :--- |
| ✅ **Working** | Verified functional and reproducible in desktop boots |
| 🟡 **Partial / Unstable** | Functional, but exhibits intermittent faults, missing tuning, or incomplete edge cases |
| ⚪ **Unfinished / Unverified** | Not yet implemented, wired in Device Tree, or thoroughly tested |

### ✅ Working Subsystems

| Subsystem | Component / Driver | Notes & Verification Status |
| :--- | :--- | :--- |
| **Native ARM64 Boot** | `EDK2 UEFI` → `rEFInd` → `GRUB` | Reliable cold boot and reboot chain with multi-profile GRUB menu |
| **Internal Storage** | Qualcomm UFS Host (`ufshcd-qcom`) | Native EXT4 root filesystem + FAT32 EFI System Partition |
| **CPU & Memory** | 8× Kryo 280 (`MSM8998`) + 6 GB LPDDR4X | All 8 cores online; symmetric multiprocessing operational |
| **3D GPU Acceleration** | Adreno 540 (`msm` DRM + `Mesa Freedreno FD540`) | Verified via `kmscube` and full KWin Wayland compositor acceleration |
| **Internal Display** | JDI 1080 × 1920 LCD (`MIPI DSI0`) | Native DRM/KMS scanout (`DSI-1`) and working backlight brightness control |
| **Desktop Environment** | KDE Plasma 6.8.1 (Wayland) | Full desktop shell running natively on ARM64 Fedora 45 |
| **Touchscreen** | Capacitive Touch Controller | Responsive multi-touch input with automatic coordinate matrix rotation |
| **Accelerometer** | InvenSense `ICM20690` (`IIO`) | Verified sensor readout and native KDE automatic screen orientation |
| **Hardware Buttons** | `gpio-keys` / PMIC Keys | Power button, Volume Up, and Volume Down verified |
| **USB-C Dual-Role & OTG** | `DWC3` + `xHCI` + `PMI8998` + `SMB1381` | Automatic sink/source role switching, `5.059 V` VBUS generation, hub & keyboard verified |
| **USB Gadget Networking** | USB Ethernet (`ECM`) & Serial (`ACM`) | Authenticated SSH over USB and serial console verified |
| **Battery Telemetry** | Custom `sagit_pmi8998_monitor.ko` | Live percentage, voltage, current, and temperature exposed to UPower/KDE |
| **Basic USB Charging** | Qualcomm `PMI8998` | Verified net positive battery current at ~500 mA (5 V input) and post-OTG restoration |
| **Bluetooth** | Qualcomm `WCN3990` (`hci_qca`) | Firmware loaded (`crbtfw21.tlv` / `crnv21.bin`); basic pairing/connectivity verified |
| **Userspace DSP** | `PipeWire` + `EasyEffects 8.2.8` + `LSP 1.2.37` | 19/19 LV2 plugins installed offline; real-time EQ, compression, and limiting active |

### 🟡 Partially Working / Unstable Subsystems

| Subsystem | Component / Driver | Current Limitation / Active Blocker |
| :--- | :--- | :--- |
| **Wi-Fi Networking** | Qualcomm `WCN3990` (`ath10k_snoc`) | Connects on 2.4 GHz & 5 GHz with internet access, but suffers firmware crashes under load |
| **Stereo Loudspeakers** | NXP `TFA9888` (`AAC` variant, `Quat MI2S`) | Clean stereo playback demonstrated, but trips right-channel protection (`ACKDMG`) during sustained play |
| **Amplifier Probe** | `sagit-tfa9888` (`GPIO100` check) | Intermittent `-ENODEV` failure during boot if `GPIO100` does not confirm AAC variant |
| **GPU Clock Scaling** | Adreno 540 `devfreq` | Capped conservatively up to 414 MHz; higher OPPs and regulator scaling require qualification |
| **Fast Charging** | `PMI8998` + `SMB1381` Parallel Charger | Standard 500 mA wall/PC charging works; QC3.0 fast charging and secondary branch scaling unfinished |
| **Remote Processors** | `ADSP`, `SLPI`, `MPSS` (`remoteproc`) | Boot and serve userspace daemons (`pd-mapper`, `rmtfs`), but occasional modem watchdog resets occur |

### ⚪ Unfinished or Unverified Subsystems

| Subsystem | Target Component | Planned Path / Status |
| :--- | :--- | :--- |
| **USB-C Extended Features** | Opposite Orientation, USB3, PD, Docking | Reverse-orientation test, flash drives/mice, simultaneous charging+host, and USB3 SuperSpeed pending |
| **Vibration / Haptics** | `PMI8998` Haptics | Planned adaptation of upstream `PMI8998` haptics driver for `MSM8998` |
| **Fingerprint & Home Key** | Front Capacitive Sensor | Not yet wired or enabled in kernel/userspace |
| **Cameras** | Rear Dual Sony IMX386/S5K3M3 & Front | `CAMSS` / ISP pipeline not yet configured |
| **Microphones** | `WCD9335` ADC / DMICs | Capture path not yet physically qualified |
| **Cellular Voice & Data** | `MPSS` Modem + `ModemManager` | Not yet tested with active SIM card |
| **Deep System Suspend** | `PSCI` / `RPM` Power Collapse | Suspend/resume power states require tuning and validation |

---

## 3. Device & Software Stack Specifications

| Layer | Specification |
| :--- | :--- |
| **Device Model** | Xiaomi Mi 6 (`2017 Flagship`) |
| **Board Codename** | `sagit` |
| **System-on-Chip** | Qualcomm Snapdragon 835 (`MSM8998`, 10 nm FinFET) |
| **CPU Architecture** | Octa-core ARMv8-A Kryo 280 (4× 2.45 GHz + 4× 1.90 GHz) |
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

## 4. Boot Chain & Partition Architecture

The Xiaomi Mi 6 boots native Fedora without modifying the stock Qualcomm bootloader chain (`XBL`/`ABL`), using an EDK2 UEFI payload flashed to the boot partition to initialize hardware and hand control to standard Linux bootloaders.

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

## 5. Native USB-C Dual-Role & Powered OTG

After **~7 days** of focused development and **22 numbered experimental revisions**, the Xiaomi Mi 6 has achieved **physically verified native USB-C dual-role switching and powered USB OTG** under Fedora Linux—eliminating the need for separate fixed-host and fixed-peripheral kernels.

### Verified OTG Metrics

| Metric | Verified Result | Notes |
| :--- | :--- | :--- |
| **VBUS Output Voltage** | **`5.059 V`** | Measured via onboard `RRADC` nominal scaling |
| **Peripheral Power Draw** | **`0.5 W`** (~100 mA @ 5 V) | Measured externally via USB power meter during hub + keyboard operation |
| **USB Signaling Speed** | **`480 Mbps` (USB 2.0)** | High-Speed `DWC3` / `xHCI` host enumeration |
| **Reported OTG Faults** | **`0`** | Zero overcurrent or boost shutdown faults across full cycle |
| **Role Transition Cycle** | `Wall Charge` → `OTG Host` → `PC Charge/SSH` | Completed seamlessly within a single boot without rebooting |

### Complete USB Functionality Status

| Functionality | Status | Notes |
| :--- | :--- | :--- |
| **USB2 PHY & Qualcomm `DWC3` Controller** | ✅ Working | Full host and peripheral controller operation |
| **Native 5 V VBUS Boost Generation** | ✅ Working | Controlled directly by Linux `PMI8998` boost driver |
| **Automatic Attachment & Role Switching** | ✅ Working | Hardware CC detection coordinates power & data roles |
| **USB Keyboard & Unpowered USB Hub** | ✅ Working | Enumerated (`1a40:0801` hub + `04d9:1603` keyboard) and usable in KDE |
| **Normal Wall Charging & Post-OTG Restore** | ✅ Working | Verified charging before OTG and restoration via PC after disconnect |
| **Automatic VBUS Shutdown** | ✅ Working | Safely disables 5 V boost immediately upon peripheral unplug |
| **USB Networking (`ECM`) & Serial (`ACM`)** | ✅ Working | Authenticated SSH over USB and serial console operational |
| **Primary (`PMI8998`) & Secondary (`SMB1381`) Interlocks** | ✅ Working | Charger paths isolated safely prior to boost activation |
| **OTG Hardware Fault Handling** | 🟡 Implemented | Fault latching active; broader load validation pending |
| **USB Flash Drives & Mice** | ⚪ Untested | Ordinary storage and pointing devices pending physical test |
| **Opposite USB-C Connector Orientation** | ⚪ Untested | Reversed CC orientation needs physical verification on new driver |
| **Maximum VBUS Current / USB PD / Quick Charge** | ⚪ Unverified | Currently advertises standard USB Default current (`1.5 A` converter limit) |
| **Simultaneous Charging + USB Host (Docking)** | ⚪ Unfinished | Accessory charger / dock mode not yet implemented |
| **USB 3.0 SuperSpeed & DisplayPort Alt-Mode** | ⚪ Unfinished | Currently operates as a 5 V USB 2.0 dual-role implementation |

### Multi-Chip USB Architecture

On `MSM8998`, `DWC3` only handles USB data signaling—supplying 5 V to external peripherals requires coordinating the PMIC boost converter and dual charging paths:

```text
┌───────────────────┐     ┌──────────────────────┐     ┌───────────────────────┐
│ Linux Role Switch │────▶│ PMI8998 PMIC / Boost │────▶│ USB-C VBUS (5.059 V)  │
│ (CC Detection)    │     │ & Type-C State Logic │     │ & CC1/CC2 Pins        │
└─────────┬─────────┘     └──────────┬───────────┘     └───────────┬───────────┘
          │                          │                             │
          ▼                          ▼                             ▼
┌───────────────────┐     ┌──────────────────────┐     ┌───────────────────────┐
│ MSM8998 DWC3/xHCI │     │ SMB1381 Parallel Chg │     │ RRADC / TADC Sensors  │
│ (USB2 480 Mbps)   │     │ (Interlock & Path)   │     │ (Fresh VBUS Checks)   │
└───────────────────┘     └──────────────────────┘     └───────────────────────┘
```

### Why OTG Originally Failed & How V1–V22 Led to the Fix

1. **Host Mode Without VBUS Control (`V1–V9`):** Forcing `DWC3` into host mode enabled `xHCI` data lines without starting the `PMI8998` 5 V boost converter.
2. **Inherited EDK2 Boost State (`V17`):** Disassembling EDK2 binaries revealed firmware code capable of configuring `PMI8998` boost with a `1.5 A` current limit and leaving it active across `ExitBootServices`, explaining an early anomalous boot where an unpowered hub worked without a Linux VBUS driver.
3. **Early 250 mA Overcurrent Trips (`V10–V11`):** Early direct Linux activation attempts tripped overcurrent protection ~33 ms after startup while using an overly tight **`250 mA`** converter limit and incomplete `SMB1381` coordination.
4. **Qualification Deadlock (`V19–V22`):** Subsequent versions added strict pre-start laboratory checks (`ADC accuracy`, `reverse-current isolation`, `converter startup qualification`, `source-current capability`), resulting in `source_qualification_blockers=0f`—which prevented the driver from ever physically firing the boost converter even after virtual ARM64 tests passed.
5. **The Working Native OTG Implementation (`sagit.usb_native=1`):** Reconstructing the activation sequence from stock Xiaomi `sagit` Android kernel sources, EDK2 `MSM8998` firmware, and `PMI8998` Type-C/VBUS references resolved the deadlock:
   - Raised the `PMI8998` converter protection limit from `250 mA` to **`1500 mA`** (matching stock Android and EDK2 to handle capacitive inrush while still advertising standard USB Default current to peripherals).
   - Replaced the blocking qualification gates with direct hardware CC detection, primary/secondary charger interlock checks, fresh low-VBUS `RRADC` verification, boost startup, 5 V confirmation, and `xHCI` authorization.

### Physical Boot Timeline (`Boot ID: 5b4ede24-57b2-4f28-8570-a2352e5a7c8a`)

Boost was verified **disabled** at boot (`6.574 s`), proving the 5 V output was generated entirely by Linux:

| Boot Timestamp | Physical Event / Telemetry Reading |
| :--- | :--- |
| **`6.574 s`** | `PMI8998` boost confirmed disabled at startup |
| **`49.274 s`** | Wall charger qualified (`Sink` mode) |
| **`52.014 s`** | Battery charging confirmed |
| **`80.717 s`** | Wall charger disconnected |
| **`91.697 s`** | OTG adapter attached; fresh low-VBUS `RRADC` check passed |
| **`91.718 s`** | Linux issued `PMI8998` boost enable command |
| **`91.740 s`** | Nominal **`5.059 V`** VBUS measured (+22 ms) |
| **`91.900 s`** | `DWC3` / `xHCI` host controller verified active |
| **`92.883 s`** | USB hub (`1a40:0801`) & keyboard (`04d9:1603`) bound to HID and usable in KDE |
| **`175.630 s`** | Hub and keyboard disconnected |
| **`176.179 s`** | Boost disabled and charging path restored |
| **`274.382 s`** | Connected to PC; charging and USB networking (`ECM`/SSH) restored |
| **`352.040 s`** | Session completed with **0** reported OTG faults |

*(Validation suite: **50/50** module ABI checks, **102/102** host link cases, and **112/112** ADC transaction cases passed.)*

---

## 6. Graphics & Kernel Bring-Up (Adreno 540 / FD540)

Achieving hardware-accelerated 3D rendering on the Adreno 540 was the defining technical milestone of early bring-up. Initial boots suffered from immediate black screens, silent kernel panics, deferred driver probes, missing clock dependencies, and GPU ringbuffer stalls.

### Root Causes Diagnosed & Fixed

1. **EFI Framebuffer to Native DRM/KMS Handover:**
   - Configured GRUB to explicitly pass the patched `MSM8998` Device Tree Blob (`dtb`) rather than relying on incomplete UEFI ACPI tables.
   - Resolved panel power-rail and `MIPI DSI0` sequencing so `simpledrm` cleanly hands display scanout over to Qualcomm's native `DPU`/`MDSS` controller (`DSI-1`).
2. **Qualcomm Clock Controller (`GCC` & `GPUCC`) Initialization:**
   - Corrected clock gating and droop-detector register setup in `gpucc-msm8998` so the Adreno 540 core clock (`gfx3d`) powers up reliably without hanging the bus.
3. **Adreno A5xx Power Management & Preemption Sequencing:**
   - Ordered `RBBM` software resets inside `a5xx_pm_resume()` *before* `devfreq` frequency resumption to eliminate boot-time register corruption.
   - Serialized preemption triggers and fixed ringbuffer emptiness checks to stop spurious GPU hangs.
4. **Ringbuffer Read-Pointer (`RPTR`) Shadow-Address Fix:**
   - Fixed initialization order in the `msm` DRM ringbuffer setup so shadow memory is mapped *before* calculating `rptr_addr`, completely eliminating `iova=00000000` SMMU write faults.

### Quantitative Rendering Verification

- **18 / 18** automated offscreen Mesa/Freedreno rendering stages passed with **zero** `IOVA=0x00000000` SMMU faults.
- **131** exact framebuffer pixel-readback checks and **66** native GPU fence completions verified.
- **On-Screen Presentation:** Progressed from offscreen triangle draws to physical 600-frame `kmscube` rendering (~30 FPS) and full **KWin Wayland** hardware compositing.

**Remaining Graphics Work:** Safely qualify higher GPU operating performance points (currently capped at **414 MHz** while regulator voltage scaling is verified), tune `devfreq` ramp thresholds, and eliminate remaining KWin window-drag micro-stutter.

---

## 7. Audio Subsystem — Bring-Up & The TFA9888 Blocker

Digital audio routing through the Qualcomm ADSP and physical stereo playback through both internal speakers are working, **but sustained playback remains blocked by a recurring right-channel speaker-protection shutdown**.

### Hardware Audio Signal Path

```text
┌───────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│ Linux User Apps   │────▶│ PipeWire / WirePlumb │────▶│ ALSA MultiMedia1    │
└───────────────────┘     └──────────────────────┘     └──────────┬──────────┘
                                                                  │
┌─────────────────────────────────────────────────────────────────┘
▼
┌───────────────────┐     ┌──────────────────────┐     ┌─────────────────────┐
│ Qualcomm ADSP     │────▶│ Quaternary MI2S      │────▶│ NXP TFA9888 (0x34)  │
│ (Q6ASM / APR)     │     │ 48 kHz · Stereo ·16b │     │ AAC music_dual DSP  │
└───────────────────┘     └──────────────────────┘     └──────────┬──────────┘
                                                                  │
                                           ┌──────────────────────┴──────────────────────┐
                                           ▼                                             ▼
                               ┌───────────────────────┐                     ┌───────────────────────┐
                               │ Slot 0: Top Earpiece  │                     │ Slot 1: Bottom Spkr   │
                               │ Status: No fault flag │                     │ Status: Trips ACKDMG  │
                               └───────────────────────┘                     └───────────────────────┘
```

### Complete Audio Bring-Up & Experiment Log

| Phase / Experiment | Configuration / Method | Observed Result |
| :--- | :--- | :--- |
| **ADSP & `WCD9335` Bring-Up** | Enabled `SLIMbus NGD`, `BAM`, `Q6ASM` frontends, and clocks | Digital ALSA & PipeWire playback established |
| **Amplifier Identification** | Probed I2C `1-0034` (`rev 0x2c88`) + `GPIO100` check | Identified **AAC** dual-speaker hardware variant |
| **Factory Firmware & Calibration** | Loaded `tfa98xx_aac.cnt` (`music_dual`) + preserved `Re0` | Clean initialization without overwriting calibration |
| **Startup & Standby Sequencing** | Fixed CoolFlux DSP clock checks and reset timing | First physical test tones & KDE sounds audible |
| **Amplifier Gain Sweeps** | Tested `0 dB` (factory), `-15.5 dB`, `-24 dB`, and `-60 dB` | Right-channel protection (`ACKDMG`) still triggers at all gains |
| **Recovery Driver Experiment** | Automated muted cold-restart state machine (35/35 sims passed) | Introduced audible `"trrrrr"` buzz from extra I2C polling; retired |
| **Deep Diagnostics Flight Recorder** | Rolling 64-entry hardware + 24-entry CoolFlux DSP ring buffers | Captured exact pre-fault register & DSP state |
| **Android ACDB Static Audit** | Compared `Forte_Speaker_cal.acdb` & workspace files | Confirmed MI2S clocks, slot map, and `Re0` match Android |
| **Dirac C1 Reverse Engineering** | Reconstructed 100-tap FIR + 80 IIR sections in PipeWire | Offline validation passed; physical protection trip persists |
| **Earpiece-Only Isolation** | Muted right channel / isolated left earpiece | Muted tests passed; audible mono isolation unqualified |
| **Discrete Frequency Sweeps** | Played 5 isolated frequency test MP3s | All 5 isolated frequency tests completed |
| **EasyEffects + LSP Offline Stack** | Installed `EasyEffects 8.2.8` + `19/19` LV2 plugins | Achieved ~60 s clean playback at ~50% system / ~20% media volume |

### Anatomy of the Shutdown Event

During playback, the TFA9888 hardware status registers report:

```text
SPKS     — General speaker error indication
SPKSR    — Right-channel speaker error indication (Bottom Loudspeaker)
ISTSPKS  — Interrupt status: speaker error latched
ACKDMG   — CoolFlux DSP speaker-damage acknowledgement
```

Upon detecting these flags, the Linux driver executes a protective shutdown sequence:

```text
sagit-tfa9888 1-0034: playback fault latched: shutting down amplifier
sagit-tfa9888 1-0034: powerdown verified
```

Once latched, the driver rejects further playback preparation (`-EIO`) until the next reboot to protect the hardware.

---

## 8. Deep Diagnostic Infrastructure & Telemetry Findings

To eliminate guesswork, a custom **kernel flight recorder** and **historical boot scanner** were built directly into the diagnostic kernel profile:

- **Historical Journal Scanner:** Correlates boot IDs, GPIO probe states, ALSA card registration, gain changes, and fault flags across boot history (identifying live `SPKS` events in 12 of 37 historical boots).
- **Zero-Overhead Hardware Flight Recorder:** Captures a rolling **64-record ring buffer** reusing existing register polls (status, clock lock, TDM/MI2S routing, gain, `VDDD`/`VBAT` supply, temperature, and fault flags) without adding I2C bus contention.
- **Enhanced CoolFlux DSP Collector:** Captures **24 rolling DSP telemetry frames** covering estimated voice-coil temperature, estimated diaphragm excursion, limiter gain, limiter envelope, and three proprietary damage-estimator words.

### Latest Captured Pre-Fault Telemetry (`-60 dB` Protection Event at `99.353 s`)

| Telemetry Metric | Measured Value | Factory Model Reference | Interpretation |
| :--- | :--- | :--- | :--- |
| **Reported Amplifier Gain** | `-60 dB` | `0 dB` nominal max | Fault occurs even at minimum digital gain |
| **Estimated Voice-Coil Temp** | `41.25` (model units) | `90.0` thermal limit | **Not sustained thermal overheating** |
| **Estimated Speaker Excursion** | `~0.00` (near zero) | `1.00` excursion limit | **Not sustained over-excursion** |
| **CoolFlux Limiter Gain** | `Unity (1.0)` | Active attenuation `< 1.0` | Limiter did not detect sustained overload |
| **CoolFlux Limiter Envelope** | Changed in final sample | Dynamic envelope | Shifted `126 ms` before fault assertion |
| **Damage-Estimator Words** | `0, 0, 0` (all 5 reads) | Non-zero on accumulation | No gradual damage accumulation visible before trip |
| **Audio Clock & MI2S Routing** | `Locked / Stable` | Nominal | No sustained clock drop prior to fault |
| **PipeWire Error Counter** | `0` (unchanged) | Nominal | Userspace audio pipeline remained healthy |

---

## 9. Dirac C1 Reverse-Engineering Project

A major portion of audio research was dedicated to dissecting Xiaomi's proprietary Android audio stack (`dirac_resource.dar`, `dirac_resource.so`, `libdirac-capiv2.so`, and Qualcomm `ACDB` calibration databases) to see if upstream frequency shaping protected the speaker on Android.

- Extracted and reconstructed candidate **Xiaomi C1** speaker compensation curves consisting of:
  - **100-tap linear-phase FIR filters** per channel
  - **10 parallel recursive IIR biquad sections** per channel (**80 total sections** across 44.1 kHz and 48 kHz variants, all verified mathematically stable inside the unit circle)
  - Separate left (earpiece) and right (bottom speaker) tuning profiles paired with a stereo lookahead limiter
- Deployed natively on the Mi 6 inside PipeWire. While the TFA9888 still tripped `ACKDMG`, the reconstructed C1 profile provides an accurate acoustic baseline once amplifier reliability is solved.

---

## 10. The EasyEffects & PipeWire Experiment

To test real-time filtering, dynamic compression, and volume thresholds without manually editing complex PipeWire filter graphs for every tweak, **EasyEffects** was installed completely offline (working around Wi-Fi instability):

- **Installed Stack:** `EasyEffects 8.2.8` + `Linux Studio Plugins (LSP) 1.2.37` + **19 / 19** required LV2 plugins verified.
- **Experimental `Sagit V1` Preset:**
  - **High-Pass Filter:** `300 Hz` (removes sub-bass excursion load)
  - **Downward Compressor:** `4:1` ratio · `-20 dB` threshold · `10 ms` attack · `150 ms` release · `0 dB` makeup
  - **Brickwall Limiter:** `-6 dB` ceiling · `0 dB` output gain · Automatic Level disabled

### Observed Playback Breakthrough

During physical testing with `Sagit V1` active and media player volume at ~20%:
- At **~50% system volume**, the Mi 6 played clean stereo music continuously for **~60 seconds**.
- Shortly after raising system volume to **~60%**, the right-channel protection tripped and shut down the amplifier.

---

## 11. Intermittent Amplifier Probe Bug (`GPIO100`)

During EasyEffects testing, PipeWire temporarily showed only virtual dummy audio devices, initially appearing as if userspace audio packages had broken the driver. Kernel logs revealed an unrelated hardware-probe race condition:

```text
sagit-tfa9888 1-0034: error -ENODEV: GPIO100 does not confirm AAC
```

On the Xiaomi Mi 6, `GPIO100` distinguishes between **AAC** and **Goertek** speaker assemblies at boot. Occasionally during cold boot or warm reboot, `GPIO100` does not read the expected AAC logic level at the exact millisecond the I2C driver probes, causing `sagit-tfa9888` to abort before registering the ALSA sound card. Rebooting restores normal detection.

---

## 12. Battery Telemetry & Charging

- **Custom Battery Telemetry (`sagit_pmi8998_monitor.ko`):** Because mainline `qcom-fg` failed on this board (`Couldn't read CHG base address from dt`), a dedicated read-only kernel module was developed to poll `PMI8998` fuel-gauge registers safely without touching non-volatile battery calibration. KDE Plasma and `UPower` now display live **state of charge (%), battery voltage, current draw/charge rate, and thermistor temperature**.
- **Verified Charging:** Confirmed net positive charging current (`~500 mA` @ `5 V` USB input) with rising battery percentage, as well as seamless charging restoration after exiting USB OTG host mode.

---

## 13. Wireless, Bluetooth & Qualcomm Remote Processors

- **Wi-Fi (`WCN3990` / `ath10k_snoc`):** Associates on both **2.4 GHz** and **5 GHz** bands and passes internet traffic, but intermittent firmware crashes and throughput stalls still occur during large downloads.
- **Qualcomm Userspace Services:** All core remote-processor support daemons are installed, enabled, and running under `systemd`:

| Daemon | Role | Status |
| :--- | :--- | :--- |
| `diag-router` | Qualcomm diagnostic router | ✅ Active |
| `pd-mapper` | Protection Domain service locator (`ADSP` / `SLPI` / `MPSS`) | ✅ Active |
| `rmtfs` | Remote Filesystem service for modem EFS partitions | ✅ Active |
| `tqftpserv` | TFTP firmware transfer server for Qualcomm subsystems | ✅ Active |

- **Bluetooth:** Uncompressed QCA firmware blobs (`crbtfw21.tlv` and `crnv21.bin`) are deployed; basic pairing works, with audio profile endurance testing still ahead.

---

## 14. Upstream Collaboration (TFA2 & Haptics)

While researching alternatives to closed CoolFlux DSP protection blobs, an upstream Linux effort for next-generation **NXP TFA2** smart amplifiers was identified. Contacting Linux kernel developer **David Heidelberg** yielded an encouraging breakthrough:

- **TFA9888 Upstream Interest:** Confirmed that the `TFA9888` belongs to the TFA2 generation and is a valid candidate for open-source driver support:
  > *"Oh sure, it's TFA2 gen, so definitely."*
  > *"I loved Xiaomi Mi6, my favorite phone, good luck I wish to you!"*
- **Open-Source Speaker Protection:** Highlighted that running an open-source TFA2 driver safely requires userspace thermal/excursion protection modeled after Asahi Linux's `speakersafetyd`.
- **Bonus Haptics Lead:** Encouraged upstreaming existing `sagit` hardware fixes and pointed to his existing **`PMI8998` haptics driver** as a direct reference for bringing up vibration on `MSM8998`.

---

## 15. Proposed Future Open-Source Audio Architecture

Instead of relying indefinitely on proprietary CoolFlux firmware or risking speaker damage by bypassing protection, the long-term architectural goal is a fully open-source Linux audio and speaker-safety pipeline:

```text
┌───────────────────┐     ┌──────────────────────┐     ┌───────────────────────────┐
│ Linux User Apps   │────▶│ PipeWire / WirePlumb │────▶│ EasyEffects / C1 Tuning   │
└───────────────────┘     └──────────────────────┘     └─────────────┬─────────────┘
                                                                     │
┌────────────────────────────────────────────────────────────────────┘
▼
┌────────────────────────────────────────┐     ┌───────────────────────────────────┐
│ Open-Source TFA2 Linux Kernel Driver   │────▶│ NXP TFA9888 Smart Amplifier       │
│ (Future TFA9888 Support)               │     │ Dual-Channel Output               │
└───────────────────┬────────────────────┘     └─────────────────┬─────────────────┘
                    │ V/I Feedback & Power Controls              │
                    ▼                                            ▼
┌────────────────────────────────────────┐     ┌───────────────────────────────────┐
│ speakersafetyd (Userspace Protection)  │     │ Earpiece + Bottom Loudspeaker     │
│ Calibrated Thermal & Excursion Model   │     │ Safe, Sustained Stereo Playback   │
└────────────────────────────────────────┘     └───────────────────────────────────┘
```

### Upstream Reference Repositories

- [Asahi Linux `speakersafetyd`](https://github.com/asahilinux/speakersafetyd) — Open-source userspace speaker protection daemon
- [NXP `tfa98xx` Reference Driver Source](https://github.com/nxpsw/tfa98xx) — Reference register and DSP initialization code
- [EDK2 MSM8998 Porting Reference](https://github.com/edk2-porting/edk2-msm) — Qualcomm MSM8998 UEFI firmware reference

---

## 16. GRUB Boot Profiles & Preserved Artifacts

The device maintains an isolated multi-boot GRUB menu with a 5-second default timeout so experimental kernel or audio changes never risk breaking the daily desktop environment:

| GRUB Menu Entry | Purpose |
| :--- | :--- |
| **1. Fedora Linux - Xiaomi Mi 6 - KDE Plasma** *(Default)* | Stable daily driver desktop with standard `sagit-tfa9888` driver |
| **2. USB-C Native OTG Trial (`sagit.usb_native=1`)** | Verified dual-role USB-C & `5.059 V` VBUS boost boot profile |
| **3. Fedora Linux - Xiaomi Mi 6 - KDE Plasma - Audio Deep Diagnostics** | Isolated kernel/module build with 64-entry HW + 24-entry DSP flight recorders |
| **4. KDE Plasma - Speaker Disabled** | Boots full KDE desktop with internal speaker amplifier powered down |
| **5. KDE Plasma - Hardware Development Tests / Console Recovery** | Sandbox testing & text-mode recovery environment |

All golden audio baselines, USB OTG physical receipts (`PHYSICAL_RESULT.md`), historical boot journals, decoded hardware flight-recorder dumps, ABI verification checks, and DTB backups are archived under `~/Downloads/mi6-clean/`.

---

## 17. Development Roadmap

- [ ] **Preserve & Tag Baseline:** Lock in current working kernel images, DTBs, native USB OTG modules, firmware blobs, GRUB entries, and diagnostic archives.
- [ ] **Expand USB-C Validation:** Test opposite USB-C connector orientation, original wall-charger restoration after host mode, USB mice/flash drives, repeated role-switching cycles, `SMB1381` fast charging, docking, and USB 3.0 SuperSpeed feasibility.
- [ ] **Resolve Audio Reliability:** Collaborate on open-source `TFA2`/`TFA9888` support, evaluate `speakersafetyd` integration, qualify calibrated V/I sense feedback, and fix the intermittent `GPIO100` AAC probe bug.
- [ ] **Bring Up Vibration & Haptics:** Port and test David Heidelberg's `PMI8998` haptics driver on `MSM8998`.
- [ ] **Stabilize Wi-Fi & Modem:** Debug `WCN3990` (`ath10k_snoc`) firmware crashes and `MPSS` watchdog resets.
- [ ] **Clean Up Kernel Patchset:** Organize out-of-tree patches, strip temporary debug hooks, and document board-specific DT changes.
- [ ] **Benchmark & Tune Power/Performance:** Profile UnixBench, GPU clocks (`>414 MHz`), boot time, thermals, idle power draw, and deep suspend.
- [ ] **Mobile KDE Plasma Polish:** Optimize touch targets, virtual keyboard integration, and scaling for comfortable daily use on a 5.15-inch screen.
- [ ] **Contribute Upstream:** Submit clean, reproducible `sagit` and `MSM8998` patches to mainline Linux.

---

## 18. Development Timeline (Days 1–15)

- **Days 1–9 — *Core Kernel, GPU & Desktop Bring-Up*:**
  Progressed from black screens, SMMU faults, and failed boots to a hardware-accelerated Fedora 45 KDE Plasma Wayland desktop with working Adreno 540 graphics (`FD540`), touchscreen, Wi-Fi, custom `PMI8998` battery telemetry, and `ICM20690` automatic screen rotation.
- **Days 10–11 — *Audio Diagnostics & Dirac C1 Reverse Engineering*:**
  Built 64-row hardware and 24-row CoolFlux DSP flight recorders, audited Android `ACDB` files, reconstructed 100-tap FIR and 80 IIR Dirac C1 filters, and deployed native PipeWire filter chains.
- **Day 12 — *EasyEffects & Upstream TFA2 Outreach*:**
  Deployed `EasyEffects 8.2.8` and `19/19` LV2 plugins offline, isolated the intermittent `GPIO100` probe failure, and established contact with Linux kernel developer David Heidelberg regarding upstream `TFA9888` and `PMI8998` haptics support.
- **Days 13–15 — *Native USB-C Dual-Role & Powered OTG Breakthrough*:**
  Iterated through 22 revisions to coordinate `DWC3`, `xHCI`, `PMI8998`, `SMB1381`, and `RRADC`, achieving physically verified **`5.059 V` VBUS generation** and seamless `Wall Charge → OTG Hub/Keyboard → PC Charge/SSH` role switching without rebooting.
