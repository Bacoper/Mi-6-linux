<div align="center">

# 📱 Xiaomi Mi 6 (`sagit`) — Native Fedora Linux

**Season 2 · Episode 3: The Upstream Alliance · Day 12 (December 1, 2026)**

[![OS](https://img.shields.io/badge/OS-Fedora_Linux_45_ARM64-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)](https://fedoraproject.org/)
[![Desktop](https://img.shields.io/badge/Desktop-KDE_Plasma_6.8.1_Wayland-1D99F3?style=for-the-badge&logo=kde&logoColor=white)](https://kde.org/)
[![Kernel](https://img.shields.io/badge/Kernel-6.0.0--sagit--fedora-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.kernel.org/)
[![GPU](https://img.shields.io/badge/GPU-Adreno_540_%7C_Mesa_Freedreno-EC1C24?style=for-the-badge&logo=qualcomm&logoColor=white)](https://docs.mesa3d.org/drivers/freedreno.html)
[![Boot](https://img.shields.io/badge/Boot-EDK2_UEFI_%E2%86%92_rEFInd_%E2%86%92_GRUB-6E40C9?style=for-the-badge)](https://github.com/tianocore/edk2)
[![Status](https://img.shields.io/badge/Status-Active_Development_(Slower_Pace)-orange?style=for-the-badge)](#development-pace--personal-note)

*Transforming the 2017 Xiaomi Mi 6 (`MSM8998`) into a bare-metal, hardware-accelerated ARM64 Linux pocket computer—no Android HALs, no Halium, no `libhybris`, no chroots.*

<br>

<img src="docs/images/kmscube-sagit.jpg" alt="Xiaomi Mi 6 running hardware-accelerated 3D rendering on native Fedora Linux" width="440">

</div>

---

## Development Pace & Personal Note

> **Project Pacing Update — School Restart & Burnout Recovery:**
>
> Twelve straight days of intense kernel debugging, DSP reverse engineering, register-level hardware flight recording, and late-night experimentation pushed my mental state to the absolute edge—the deep research grind genuinely almost destroyed me.
>
> With school starting back up, **development is intentionally slowing down** so I can get real sleep and reset instead of pulling all-nighters through school nights. The project is **not** abandoned or cancelled; updates, kernel cleanups, and upstream collaboration will simply move at a healthier, sustainable pace.

---

## Table of Contents

- [1. Overall Project Status & Architecture](#1-overall-project-status--architecture)
- [2. Comprehensive Hardware Compatibility Matrix](#2-comprehensive-hardware-compatibility-matrix)
- [3. Device & Software Stack Specifications](#3-device--software-stack-specifications)
- [4. Boot Chain & Partition Architecture](#4-boot-chain--partition-architecture)
- [5. Graphics & Kernel Bring-Up (Adreno 540 / FD540)](#5-graphics--kernel-bring-up-adreno-540--fd540)
- [6. Audio Subsystem — Bring-Up & The TFA9888 Blocker](#6-audio-subsystem--bring-up--the-tfa9888-blocker)
- [7. Deep Diagnostic Infrastructure & Telemetry Findings](#7-deep-diagnostic-infrastructure--telemetry-findings)
- [8. Dirac C1 Reverse-Engineering Project](#8-dirac-c1-reverse-engineering-project)
- [9. The EasyEffects & PipeWire Experiment](#9-the-easyeffects--pipewire-experiment)
- [10. Intermittent Amplifier Probe Bug (`GPIO100`)](#10-intermittent-amplifier-probe-bug-gpio100)
- [11. Battery Telemetry, Charging & USB-C Dual-Role](#11-battery-telemetry-charging--usb-c-dual-role)
- [12. Wireless, Bluetooth & Qualcomm Remote Processors](#12-wireless-bluetooth--qualcomm-remote-processors)
- [13. The Unexpected Upstream Development (TFA2 & Haptics)](#13-the-unexpected-upstream-development-tfa2--haptics)
- [14. Proposed Future Open-Source Audio Architecture](#14-proposed-future-open-source-audio-architecture)
- [15. GRUB Boot Profiles & Preserved Artifacts](#15-grub-boot-profiles--preserved-artifacts)
- [16. Development Roadmap](#16-development-roadmap)
- [17. Development History — The Seasons](#17-development-history--the-seasons)

---

## 1. Overall Project Status & Architecture

The Xiaomi Mi 6 (`sagit`) has been converted from a legacy Android smartphone into a standalone ARM64 Linux system capable of booting and running a full, hardware-accelerated **KDE Plasma Wayland** desktop environment directly on bare metal.

Unlike container-based or Android-kernel hybrid ports (such as Halium or Ubuntu Touch), this port boots an upstream-style Linux kernel via **EDK2 UEFI**, mounts a native **EXT4** root partition on internal **UFS** storage, and drives display, GPU, sensors, audio, and wireless hardware directly through Linux kernel drivers and Mesa.

Having cleared the initial hurdles of kernel bring-up and GPU acceleration, the project has entered an engineering and stabilization phase focused on:

1. **Sustained Stereo Audio Reliability:** Resolving recurring NXP TFA9888 right-channel speaker-protection trips (`SPKS` / `SPKSR` / `ACKDMG`) and intermittent `GPIO100` hardware-variant detection failures.
2. **Upstream Collaboration:** Working alongside Linux kernel developers on next-generation open-source `TFA2` amplifier support, userspace speaker protection (`speakersafetyd`), and `PMI8998` haptics.
3. **Power, USB-C & Wireless Stability:** Qualifying higher GPU operating points, completing USB-C dual-role switching, and resolving `WCN3990` Wi-Fi firmware crashes.

---

## 2. Comprehensive Hardware Compatibility Matrix

| Legend | Meaning |
| :--- | :--- |
| ✅ **Working** | Verified functional and reproducible in daily desktop boots |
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
| **Battery Telemetry** | Custom `sagit_pmi8998_monitor.ko` | Live percentage, voltage, current, and temperature exposed to UPower/KDE |
| **Basic USB Charging** | Qualcomm `PMI8998` | Verified net positive battery current at ~500 mA (5 V input) |
| **Bluetooth** | Qualcomm `WCN3990` (`hci_qca`) | Firmware loaded (`crbtfw21.tlv` / `crnv21.bin`); basic pairing/connectivity verified |
| **Userspace DSP** | `PipeWire` + `EasyEffects 8.2.8` + `LSP 1.2.37` | 19/19 LV2 plugins installed offline; real-time EQ, compression, and limiting active |

### 🟡 Partially Working / Unstable Subsystems

| Subsystem | Component / Driver | Current Limitation / Active Blocker |
| :--- | :--- | :--- |
| **Wi-Fi Networking** | Qualcomm `WCN3990` (`ath10k_snoc`) | Connects on 2.4 GHz & 5 GHz with internet access, but suffers firmware crashes under load |
| **Stereo Loudspeakers** | NXP `TFA9888` (`AAC` variant, `Quat MI2S`) | Clean stereo playback demonstrated, but trips right-channel protection (`ACKDMG`) during sustained play |
| **Amplifier Probe** | `sagit-tfa9888` (`GPIO100` check) | Intermittent `-ENODEV` failure during boot if `GPIO100` does not confirm AAC variant |
| **USB Host / OTG** | `DWC3` / USB-C PHY | USB keyboards work in host mode, but automatic host/peripheral/charging role switching is incomplete |
| **GPU Clock Scaling** | Adreno 540 `devfreq` | Capped conservatively up to 414 MHz; higher OPPs and regulator scaling require qualification |
| **Fast Charging** | `PMI8998` SMB2 Charger | Standard 500 mA USB charging works; QC3.0 fast charging and full capacity counters unqualified |
| **Remote Processors** | `ADSP`, `SLPI`, `MPSS` (`remoteproc`) | Boot and serve userspace daemons (`pd-mapper`, `rmtfs`), but occasional modem watchdog resets occur |

### ⚪ Unfinished or Unverified Subsystems

| Subsystem | Target Component | Planned Path / Status |
| :--- | :--- | :--- |
| **USB-C Role Switching** | Type-C Port Controller / VBUS | Requires fixing stale `RRADC` voltage reads and adding hardware VBUS safety interlocks |
| **Vibration / Haptics** | `PMI8998` Haptics | Planned adaptation of David Heidelberg's upstream `PMI8998` haptics driver for `MSM8998` |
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

5. Graphics & Kernel Bring-Up (Adreno 540 / FD540)
Achieving hardware-accelerated 3D rendering on the Adreno 540 was the defining technical milestone of Season 1. Initial boots suffered from immediate black screens, silent kernel panics, deferred driver probes, missing clock dependencies, and GPU ringbuffer stalls.
Root Causes Diagnosed & Fixed
 * EFI Framebuffer to Native DRM/KMS Handover:
   * Configured GRUB to explicitly pass the patched MSM8998 Device Tree Blob (dtb) rather than relying on incomplete UEFI ACPI tables.
   * Resolved panel power-rail and MIPI DSI0 sequencing so simpledrm cleanly hands display scanout over to Qualcomm's native DPU/MDSS controller (DSI-1).
 * Qualcomm Clock Controller (GCC & GPUCC) Initialization:
   * Corrected clock gating and droop-detector register setup in gpucc-msm8998 so the Adreno 540 core clock (gfx3d) powers up reliably without hanging the bus.
 * Adreno A5xx Power Management & Preemption Sequencing:
   * Ordered RBBM software resets inside a5xx_pm_resume() before devfreq frequency resumption to eliminate boot-time register corruption.
   * Serialized preemption triggers and fixed ringbuffer emptiness checks to stop spurious GPU hangs.
 * Ringbuffer Read-Pointer (RPTR) Shadow-Address Fix:
   * Fixed initialization order in the msm DRM ringbuffer setup so shadow memory is mapped before calculating rptr_addr, completely eliminating iova=00000000 SMMU write faults.
Quantitative Rendering Verification
 * 18 / 18 automated offscreen Mesa/Freedreno rendering stages passed with zero IOVA=0x00000000 SMMU faults.
 * 131 exact framebuffer pixel-readback checks and 66 native GPU fence completions verified.
 * On-Screen Presentation: Progressed from offscreen triangle draws to physical 600-frame kmscube rendering (~30 FPS) and full KWin Wayland hardware compositing.
Remaining Graphics Work: Safely qualify higher GPU operating performance points (currently capped at 414 MHz while regulator voltage scaling is verified), tune devfreq ramp thresholds, and eliminate remaining KWin window-drag micro-stutter.
6. Audio Subsystem — Bring-Up & The TFA9888 Blocker
Audio has been the single most intensively investigated subsystem of the entire port. Digital audio routing through the Qualcomm ADSP and physical stereo playback through both internal speakers are working, but sustained playback remains blocked by a recurring right-channel speaker-protection shutdown.
Hardware Audio Signal Path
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

Complete Audio Bring-Up & Experiment Log
| Phase / Experiment | Configuration / Method | Observed Result |
|---|---|---|
| ADSP & WCD9335 Bring-Up | Enabled SLIMbus NGD, BAM, Q6ASM frontends, and clocks | Digital ALSA & PipeWire playback established |
| Amplifier Identification | Probed I2C 1-0034 (rev 0x2c88) + GPIO100 check | Identified AAC dual-speaker hardware variant |
| Factory Firmware & Calibration | Loaded tfa98xx_aac.cnt (music_dual) + preserved Re0 | Clean initialization without overwriting calibration |
| Startup & Standby Sequencing | Fixed CoolFlux DSP clock checks and reset timing | First physical test tones & KDE sounds audible |
| Amplifier Gain Sweeps | Tested 0 dB (factory), -15.5 dB, -24 dB, and -60 dB | Right-channel protection (ACKDMG) still triggers at all gains |
| Recovery Driver Experiment | Automated muted cold-restart state machine (35/35 sims passed) | Introduced audible "trrrrr" buzz from extra I2C polling; retired |
| Deep Diagnostics Flight Recorder | Rolling 64-entry hardware + 24-entry CoolFlux DSP ring buffers | Captured exact pre-fault register & DSP state |
| Android ACDB Static Audit | Compared Forte_Speaker_cal.acdb & workspace files | Confirmed MI2S clocks, slot map, and Re0 match Android |
| Dirac C1 Reverse Engineering | Reconstructed 100-tap FIR + 80 IIR sections in PipeWire | Offline validation passed; physical protection trip persists |
| Earpiece-Only Isolation | Muted right channel / isolated left earpiece | Muted tests passed; audible mono isolation unqualified |
| Discrete Frequency Sweeps | Played 5 isolated frequency test MP3s | All 5 isolated frequency tests completed |
| EasyEffects + LSP Offline Stack | Installed EasyEffects 8.2.8 + 19/19 LV2 plugins | Achieved ~60 s clean playback at ~50% system / ~20% media volume |
Anatomy of the Shutdown Event
During playback, the TFA9888 hardware status registers report:
SPKS     — General speaker error indication
SPKSR    — Right-channel speaker error indication (Bottom Loudspeaker)
ISTSPKS  — Interrupt status: speaker error latched
ACKDMG   — CoolFlux DSP speaker-damage acknowledgement

Upon detecting these flags, the Linux driver executes a protective shutdown sequence:
sagit-tfa9888 1-0034: playback fault latched: shutting down amplifier
sagit-tfa9888 1-0034: powerdown verified

Once latched, the driver rejects further playback preparation (-EIO) until the next reboot to protect the hardware.
7. Deep Diagnostic Infrastructure & Telemetry Findings
To eliminate guesswork, a custom kernel flight recorder and historical boot scanner were built directly into the diagnostic kernel profile:
 * Historical Journal Scanner: Correlates boot IDs, GPIO probe states, ALSA card registration, gain changes, and fault flags across boot history (identifying live SPKS events in 12 of 37 historical boots).
 * Zero-Overhead Hardware Flight Recorder: Captures a rolling 64-record ring buffer reusing existing register polls (status, clock lock, TDM/MI2S routing, gain, VDDD/VBAT supply, temperature, and fault flags) without adding I2C bus contention.
 * Enhanced CoolFlux DSP Collector: Captures 24 rolling DSP telemetry frames covering estimated voice-coil temperature, estimated diaphragm excursion, limiter gain, limiter envelope, and three proprietary damage-estimator words.
Latest Captured Pre-Fault Telemetry (-60 dB Protection Event at 99.353 s)
| Telemetry Metric | Measured Value | Factory Model Reference | Interpretation |
|---|---|---|---|
| Reported Amplifier Gain | -60 dB | 0 dB nominal max | Fault occurs even at minimum digital gain |
| Estimated Voice-Coil Temp | 41.25 (model units) | 90.0 thermal limit | Not sustained thermal overheating |
| Estimated Speaker Excursion | ~0.00 (near zero) | 1.00 excursion limit | Not sustained over-excursion |
| CoolFlux Limiter Gain | Unity (1.0) | Active attenuation < 1.0 | Limiter did not detect sustained overload |
| CoolFlux Limiter Envelope | Changed in final sample | Dynamic envelope | Shifted 126 ms before fault assertion |
| Damage-Estimator Words | 0, 0, 0 (all 5 reads) | Non-zero on accumulation | No gradual damage accumulation visible before trip |
| Audio Clock & MI2S Routing | Locked / Stable | Nominal | No sustained clock drop prior to fault |
| PipeWire Error Counter | 0 (unchanged) | Nominal | Userspace audio pipeline remained healthy |
Root-Cause Assessment Matrix
| Hypothesis | Current Verdict | Reasoning |
|---|---|---|
| Sustained coil overheating or over-excursion | ❌ Ruled Out | Telemetry shows coil temp at 41.25/90 and excursion near zero right before shutdown |
| Excessive digital bass / peak clipping | 🟡 Unlikely Alone | Fault reproduces even at -60 dB attenuation and with brickwall peak limiting |
| Incorrect MI2S format or factory Re0 | ❌ Ruled Out | Quaternary MI2S 48 kHz S16_LE and stored Re0 match Android references |
| Missing upstream Android DSP processing | 🟡 Inconclusive | Partial Dirac C1 recreation did not prevent the trip, though full ADSP topology differs |
| Invalid V/I sense feedback or CoolFlux state mismatch | 🔴 Primary Suspect | Live calibrated V/I sense readback is unavailable; CoolFlux may be misinterpreting feedback |
| Physical bottom speaker or sense-trace fault | 🟡 Possible | Worked on Android previously, but requires matched hardware/electrical verification |
8. Dirac C1 Reverse-Engineering Project
A major portion of Season 2 Episode 1 was dedicated to dissecting Xiaomi's proprietary Android audio stack (dirac_resource.dar, dirac_resource.so, libdirac-capiv2.so, and Qualcomm ACDB calibration databases) to see if upstream frequency shaping protected the speaker on Android.
 * Extracted and reconstructed candidate Xiaomi C1 speaker compensation curves consisting of:
   * 100-tap linear-phase FIR filters per channel
   * 10 parallel recursive IIR biquad sections per channel (80 total sections across 44.1 kHz and 48 kHz variants, all verified mathematically stable inside the unit circle)
   * Separate left (earpiece) and right (bottom speaker) tuning profiles paired with a stereo lookahead limiter
 * Deployed natively on the Mi 6 inside PipeWire. While the TFA9888 still tripped ACKDMG, the reconstructed C1 profile provides an accurate acoustic baseline once amplifier reliability is solved.
9. The EasyEffects & PipeWire Experiment
To test real-time filtering, dynamic compression, and volume thresholds without manually editing complex PipeWire filter graphs for every tweak, EasyEffects was installed completely offline (working around Wi-Fi instability):
 * Installed Stack: EasyEffects 8.2.8 + Linux Studio Plugins (LSP) 1.2.37 + 19 / 19 required LV2 plugins verified.
 * Experimental Sagit V1 Preset:
   * High-Pass Filter: 300 Hz (removes sub-bass excursion load)
   * Downward Compressor: 4:1 ratio · -20 dB threshold · 10 ms attack · 150 ms release · 0 dB makeup
   * Brickwall Limiter: -6 dB ceiling · 0 dB output gain · Automatic Level disabled
Observed Playback Breakthrough
During physical testing with Sagit V1 active and media player volume at ~20%:
 * At ~50% system volume, the Mi 6 played clean stereo music continuously for ~60 seconds.
 * Shortly after raising system volume to ~60%, the right-channel protection tripped and shut down the amplifier.
This points to a potential signal-level or feedback-threshold correlation that warrants controlled logging when development resumes.
10. Intermittent Amplifier Probe Bug (GPIO100)
During EasyEffects testing, PipeWire temporarily showed only virtual dummy audio devices, initially appearing as if userspace audio packages had broken the driver. Kernel logs revealed an unrelated hardware-probe race condition:
sagit-tfa9888 1-0034: error -ENODEV: GPIO100 does not confirm AAC

On the Xiaomi Mi 6, GPIO100 distinguishes between AAC and Goertek speaker assemblies at boot. Occasionally during cold boot or warm reboot, GPIO100 does not read the expected AAC logic level at the exact millisecond the I2C driver probes, causing sagit-tfa9888 to abort before registering the ALSA sound card. Rebooting restores normal detection.
11. Battery Telemetry, Charging & USB-C Dual-Role
 * Custom Battery Telemetry (sagit_pmi8998_monitor.ko): Because mainline qcom-fg failed on this board (Couldn't read CHG base address from dt), a dedicated read-only kernel module was developed to poll PMI8998 fuel-gauge registers safely without touching non-volatile battery calibration. KDE Plasma and UPower now display live state of charge (%), battery voltage, current draw/charge rate, and thermistor temperature.
 * Verified Charging: Confirmed net positive charging current (~500 mA @ 5 V USB input) with rising battery percentage.
 * USB-C Role Switching (In Progress): USB host mode (external keyboards/peripherals) and USB charging work independently, but automatic role negotiation requires resolving stale RRADC VBUS measurements after cable disconnect and implementing strict electrical VBUS interlocks.
12. Wireless, Bluetooth & Qualcomm Remote Processors
 * Wi-Fi (WCN3990 / ath10k_snoc): Associates on both 2.4 GHz and 5 GHz bands and passes internet traffic, but intermittent firmware crashes and throughput stalls still occur during large downloads.
 * Qualcomm Userspace Services: All core remote-processor support daemons are installed, enabled, and running under systemd:
| Daemon | Role | Status |
|---|---|---|
| diag-router | Qualcomm diagnostic router | ✅ Active |
| pd-mapper | Protection Domain service locator (ADSP / SLPI / MPSS) | ✅ Active |
| rmtfs | Remote Filesystem service for modem EFS partitions | ✅ Active |
| tqftpserv | TFTP firmware transfer server for Qualcomm subsystems | ✅ Active |
 * Bluetooth: Uncompressed QCA firmware blobs (crbtfw21.tlv and crnv21.bin) are deployed; basic pairing works, with audio profile endurance testing still ahead.
13. The Unexpected Upstream Development (TFA2 & Haptics)
While researching alternatives to closed CoolFlux DSP protection blobs, an upstream Linux effort for next-generation NXP TFA2 smart amplifiers was identified. Contacting Linux kernel developer David Heidelberg yielded an encouraging breakthrough:
 * TFA9888 Upstream Interest: Confirmed that the TFA9888 belongs to the TFA2 generation and is a valid candidate for open-source driver support:
   > "Oh sure, it's TFA2 gen, so definitely."
   > "I loved Xiaomi Mi6, my favorite phone, good luck I wish to you!"
   > 
 * Open-Source Speaker Protection: Highlighted that running an open-source TFA2 driver safely requires userspace thermal/excursion protection modeled after Asahi Linux's speakersafetyd.
 * Bonus Haptics Lead: Encouraged upstreaming existing sagit hardware fixes and pointed to his existing PMI8998 haptics driver as a direct reference for bringing up vibration on MSM8998.
14. Proposed Future Open-Source Audio Architecture
Instead of relying indefinitely on proprietary CoolFlux firmware or risking speaker damage by bypassing protection, the long-term architectural goal is a fully open-source Linux audio and speaker-safety pipeline:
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

Upstream Reference Repositories
 * Asahi Linux speakersafetyd — Open-source userspace speaker protection daemon
 * NXP tfa98xx Reference Driver Source — Reference register and DSP initialization code
15. GRUB Boot Profiles & Preserved Artifacts
The device maintains an isolated multi-boot GRUB menu with a 5-second default timeout so experimental kernel or audio changes never risk breaking the daily desktop environment:
| GRUB Menu Entry | Purpose |
|---|---|
| 1. Fedora Linux - Xiaomi Mi 6 - KDE Plasma (Default) | Stable daily driver desktop with standard sagit-tfa9888 driver |
| 2. Fedora Linux - Xiaomi Mi 6 - KDE Plasma - Audio Deep Diagnostics | Isolated kernel/module build with 64-entry HW + 24-entry DSP flight recorders |
| 3. KDE Plasma - Speaker Disabled | Boots full KDE desktop with internal speaker amplifier powered down |
| 4. KDE Plasma - Hardware Development Tests | Sandbox entry for testing new DTBs, haptics, and USB-C patches |
| 5. Console Recovery | Minimal text-mode recovery shell without graphical compositor |
All golden audio baselines, historical boot journals, decoded hardware flight-recorder dumps, ABI verification checks, and DTB backups are archived under ~/Downloads/mi6-clean/.
16. Development Roadmap
 * [ ] Preserve & Tag Baseline: Lock in current working kernel images, DTBs, firmware blobs, GRUB entries, and diagnostic archives.
 * [ ] Resolve Audio Reliability: Collaborate on open-source TFA2/TFA9888 support, evaluate speakersafetyd integration, qualify calibrated V/I sense feedback, and fix the intermittent GPIO100 AAC probe bug.
 * [ ] Bring Up Vibration & Haptics: Port and test David Heidelberg's PMI8998 haptics driver on MSM8998.
 * [ ] Stabilize Wi-Fi & Modem: Debug WCN3990 (ath10k_snoc) firmware crashes and MPSS watchdog resets.
 * [ ] Complete USB-C Dual-Role Switching: Fix stale RRADC reads and add safe VBUS interlocks for automatic host/device/charging transitions.
 * [ ] Clean Up Kernel Patchset: Organize out-of-tree patches, strip temporary debug hooks, and document board-specific DT changes.
 * [ ] Benchmark & Tune Power/Performance: Profile UnixBench, GPU clocks (>414 MHz), boot time, thermals, idle power draw, and deep suspend.
 * [ ] Mobile KDE Plasma Polish: Optimize touch targets, virtual keyboard integration, and scaling for comfortable daily use on a 5.15-inch screen.
 * [ ] Contribute Upstream: Submit clean, reproducible sagit and MSM8998 patches to mainline Linux.
17. Development History — The Seasons
 * Season 1 · Days 1–10 — The Linux Bring-up:
   From black screens, SMMU faults, and failed boots to a hardware-accelerated Fedora 45 KDE Plasma Wayland desktop with working Adreno 540 graphics, touchscreen, Wi-Fi, custom PMI8998 battery monitoring, USB charging, and automatic screen rotation. (Completed)
 * Season 2 · Episode 1 — The Dirac Chronicles:
   Dissecting Xiaomi's proprietary Android audio calibration (ACDB & Dirac C1), reconstructing 100-tap FIR and 80 IIR filter sections, and building a native PipeWire processing graph.
 * Season 2 · Episode 2 — The Sliders of Salvation:
   Deploying EasyEffects 8.2.8 and 19/19 LV2 plugins offline, isolating the intermittent GPIO100 probe failure, and uncovering volume-linked playback duration behavior.
 * Season 2 · Episode 3 — The Upstream Alliance:
   Connecting with Linux kernel developer David Heidelberg, confirming upstream interest in TFA9888 support, identifying a path for PMI8998 haptics, and shifting to a sustainable pace as school resumes. (Current Episode)

