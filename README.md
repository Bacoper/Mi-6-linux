<div align="center">

# 📱 Xiaomi Mi 6 (`sagit`) — Native Fedora Linux
### Day 10 Audio Development & System Status Report

![Status](https://img.shields.io/badge/Status-Active%20Development%20(Reduced%20Pace)-blue?style=for-the-badge)
![OS](https://img.shields.io/badge/OS-Fedora%20Linux%2045%20ARM64-51A2DA?style=for-the-badge&logo=fedora&logoColor=white)
![Desktop](https://img.shields.io/badge/Desktop-KDE%20Plasma%20Wayland-1D99F3?style=for-the-badge&logo=kde&logoColor=white)
![Kernel](https://img.shields.io/badge/Kernel-6.0.0--sagit--fedora-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Audio](https://img.shields.io/badge/Audio-Stereo%20Demonstrated%20%7C%20Protection%20Fault%20Active-orange?style=for-the-badge)

**Report Date:** November 29, 2026 (Development Day 10)  
**Target Hardware:** Xiaomi Mi 6 (`sagit` / Qualcomm Snapdragon 835 `MSM8998`)  
**Stage:** Experimental Bare-Metal Hardware Bring-Up  

</div>

---

> ### 📅 Development Pace & Schedule Notice
> **Project updates will slow down temporarily starting now as school resumes.**  
> Over the past ten days, intense late-night debugging and hardware testing brought the Xiaomi Mi 6 from bare kernel boot experiments to a functional KDE Plasma Wayland desktop with hardware-accelerated graphics, battery telemetry, auto-rotation, and physical stereo audio. With classes starting back up, development is shifting to a **sustainable schedule** so I can prioritize proper sleep and recovery rather than pushing through school nights.  
>
> **The project is not abandoned or paused indefinitely**—work will continue at a healthier, steadier pace. Thank you to everyone following and supporting the bring-up!

---

## 📋 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Hardware & Software Environment](#2-hardware--software-environment)
3. [Current Audio Subsystem Status](#3-current-audio-subsystem-status)
4. [Audio Bring-Up History](#4-audio-bring-up-history)
5. [Primary Blocker: Right-Channel Speaker-Protection Shutdown](#5-primary-blocker-right-channel-speaker-protection-shutdown)
6. [Experimental Recovery Driver & Regressions](#6-experimental-recovery-driver--regressions)
7. [Deep Diagnostic & Telemetry Infrastructure](#7-deep-diagnostic--telemetry-infrastructure)
8. [Latest Physical Test Results](#8-latest-physical-test-results)
9. [Root-Cause Assessment](#9-root-cause-assessment)
10. [Android vs. Fedora Audio Pipeline Comparison](#10-android-vs-fedora-audio-pipeline-comparison)
11. [Proposed Development & Fallback Strategy](#11-proposed-development--fallback-strategy)
12. [Installed GRUB Boot Configurations](#12-installed-grub-boot-configurations)
13. [Preserved Evidence & Archives](#13-preserved-evidence--archives)
14. [Overall Xiaomi Mi 6 Project Status](#14-overall-xiaomi-mi-6-project-status)
15. [Remaining Priorities & Final Assessment](#15-remaining-priorities--final-assessment)

---

## 1. Executive Summary

Native audio has been successfully brought up on the **Xiaomi Mi 6 (`sagit`)** running bare-metal **Fedora Linux 45 ARM64**—without Android, Halium, `libhybris`, or containers.

The handset produces audible stereo playback through both its **bottom loudspeaker** and **upper earpiece** using the original factory AAC amplifier profile and a custom Linux **NXP TFA9888** driver. KDE system sounds, volume feedback, and music playback have all been physically verified.

However, sustained playback remains blocked by a recurring **right-channel speaker-protection event (`SPKS` / `SPKSR` / `ACKDMG`)**. When triggered, the driver safely mutes, latches the fault, and powers down the amplifier to protect the hardware, disabling internal speaker output until reboot.

Extensive telemetry has not yet confirmed whether this fault stems from:
* An incomplete Linux driver or speaker-modelling configuration.
* Missing upstream Qualcomm ADSP / ACDB audio processing present in Android.
* Proprietary CoolFlux DSP damage-estimator behavior.
* An underlying physical loudspeaker or feedback-sense hardware anomaly.

*(Note: The handset previously produced normal audio under Android, supporting further software-path comparison while keeping hardware safety protections active.)*

---

## 2. Hardware & Software Environment

| Component | Specification / Implementation |
| :--- | :--- |
| **Device** | Xiaomi Mi 6 (`sagit`) |
| **SoC** | Qualcomm Snapdragon 835 (`MSM8998`) |
| **Operating System** | Fedora Linux 45 ARM64 |
| **Desktop Environment** | KDE Plasma (Wayland) |
| **Kernel** | `6.0.0-sagit-fedora` |
| **Boot Chain** | EDK2 UEFI → rEFInd → GRUB → Fedora |
| **Audio DSP** | Qualcomm ADSP (Q6ASM / APR) |
| **Audio Codec** | Qualcomm WCD9335 (SLIMbus) |
| **Smart Amplifier** | NXP TFA9888 (Revision `0x2c88`) |
| **Amplifier DSP** | CoolFlux / SpeakerBoost |
| **Speaker Variant** | AAC (`GPIO100` hardware ID, bottom + earpiece) |
| **Audio Transport** | Quaternary MI2S |
| **Audio Stack** | ALSA / ASoC → PipeWire → WirePlumber |

---

## 3. Current Audio Subsystem Status

| Feature | Status | Notes |
| :--- | :---: | :--- |
| **Qualcomm ADSP Initialization** | 🟢 Working | Remote processor firmware loads and initializes cleanly |
| **APR Audio Communication** | 🟢 Working | IPC messaging operational |
| **ALSA Sound Card Registration** | 🟡 Working | Registers card 0; intermittent `GPIO100` probe failure observed once |
| **PipeWire & WirePlumber** | 🟢 Working | Digital routing and session management functional |
| **KDE Audio Controls** | 🟢 Working | Profiles and volume sliders functional |
| **Internal Stereo Playback** | 🟡 Demonstrated | Both speakers produce clean sound before protection triggers |
| **Bottom Loudspeaker (Right)** | 🟡 Audible | Primary trigger source for `SPKSR` / `ACKDMG` fault |
| **Upper Earpiece (Left)** | 🟡 Audible | Functional in stereo mode; standalone mono mode unvalidated |
| **Factory AAC Profile & Calibration** | 🟢 Working | `tfa98xx_aac.cnt` (`music_dual`) and factory `Re0` values preserved |
| **Amplifier Volume & Shutdown** | 🟢 Working | Gain control and safe power-down verified |
| **Speaker Protection** | 🟢 Active | Hardware protection retained and enforced |
| **Automatic DSP Fault Recovery** | 📦 Archived | Experimental recovery driver retired after audio regression |
| **Continuous Reliable Playback** | 🔴 Unresolved | Blocked by intermittent right-channel protection shutdown |
| **Live Calibrated V/I Feedback** | 🔴 Unavailable | `GET_RE0` returns stored calibration rather than live impedance |
| **Bluetooth Audio** | ⚪ Untested | Basic Bluetooth works; A2DP/HFP playback pending |
| **Microphone Recording** | ⚪ Untested | Capture path not yet verified |

---

## 4. Audio Bring-Up History

### 4.1 Qualcomm Audio Subsystem
The baseline Linux tree lacked a working internal speaker path due to missing Q6ASM PCM frontends, incomplete Device Tree audio endpoints, disabled SLIMbus NGD/BAM nodes, codec initialization failures, missing clock providers, and machine-driver channel-map mismatches. Step-by-step fixes established digital ALSA and PipeWire playback prior to physical speaker bring-up.

### 4.2 Amplifier & Speaker Identification
Inspection of Xiaomi's production hardware configuration confirmed:
* **Amplifier IC:** NXP **TFA9888** connected over **Quaternary MI2S** (hardware revision `0x2c88`).
* **Speaker Vendor Variant:** **AAC**, identified at runtime via `GPIO100`.
* **Firmware & Calibration:** Factory `tfa98xx_aac.cnt` (`music_dual` profile) and device-specific factory speaker impedance calibration values were preserved rather than overwritten.

### 4.3 Resolving Initial Amplifier Bring-Up Issues
Early amplifier tests produced silence despite active digital PCM streams due to:
* Incorrect amplifier startup and standby/power-down sequencing.
* Premature calibration queries before SpeakerBoost initialization completed.
* Clock stability checks failing during state transitions and misinterpreting normal DSP startup flags.
* PCM playback starting prior to amplifier readiness, or reset asserting prematurely.

### 4.4 First Physical Audio Output
Correcting DSP initialization, standby sequencing, and playback ordering produced the first audible test tone, followed by KDE system sounds and music playback. Initial tests used a conservative `-24 dB` ceiling; restoring factory `0 dB` gain yielded louder output but exposed the recurring speaker-protection shutdown.

---

## 5. Primary Blocker: Right-Channel Speaker-Protection Shutdown

During audio playback, the TFA9888 asserts three status flags on the right channel (bottom loudspeaker):
* **`SPKS`** — General speaker-error indication.
* **`SPKSR`** — Right-channel speaker-error indication.
* **`ACKDMG`** — CoolFlux speaker-damage acknowledgement.

### Driver Fault-Handling Sequence
1. Detects `SPKS` / `SPKSR` / `ACKDMG` condition.
2. Immediately mutes the amplifier.
3. Saves hardware and DSP telemetry snapshots.
4. Powers down the amplifier cleanly.
5. Latches the fault state and rejects subsequent playback preparation (`-EIO` to ALSA) until reboot.

### Fault Occurrence Across Gain Levels
Lowering amplifier gain alone has **not** prevented the protection event:

| Reported Amplifier Gain | Observed Outcome |
| :---: | :--- |
| `0 dB` | Protection triggered |
| `-15.5 dB` | Protection triggered |
| `-24 dB` | Protection triggered repeatedly |
| `-60 dB` | Protection triggered |

*(Note: Reported gain registers do not represent independent electrical power measurements at the speaker terminals.)*

---

## 6. Experimental Recovery Driver & Regressions

### 6.1 Bounded Recovery Experiment (Retired)
On Day 10, an experimental recovery driver was built to test muted cold restarts after recoverable CoolFlux watchdog or cold-start events. While it passed **35/35 offline fault simulations** and **57/57 kernel ABI import checks**, it intentionally did not auto-recover from `SPKS`/`SPKSR`/`ACKDMG` because no safe recovery procedure exists for an active speaker-damage flag.

* **Audio Regression (`"trrrrr"` buzzing):** Physical testing introduced continuous buzzing/rattling during playback. Logs confirmed no recovery restart had fired prior to the fault, pointing toward increased register-polling overhead/timing interference. The Recovery Test build was **retired and archived**.

### 6.2 Intermittent Missing Sound Card (`GPIO100`)
A subsequent boot into the standard KDE profile resulted in a missing ALSA card because the `GPIO100` AAC speaker-ID check failed prior to DSP initialization. Shared modules, firmware, UCM, and PipeWire files were verified intact. A bounded `GPIO100` re-probe guard was added to the diagnostic configuration, and subsequent boots identified the AAC speaker on the first attempt.

---

## 7. Deep Diagnostic & Telemetry Infrastructure

To isolate the cause of `ACKDMG` without guesswork, a multi-layer diagnostic framework was built:

1. **Historical Log Scanner:** Correlates boot IDs, kernel/module hashes, `GPIO100` probe outcomes, ALSA registration, gain changes, DSP RPCs, and fault events across boots (identifying `SPKS` events in 12 of 37 scanned boots).
2. **64-Row Hardware Flight Recorder:** Captures a rolling ring of amplifier status, clock state, TDM/routing registers, gain, supply voltage, temperature, and fault flags using existing register reads to avoid extra bus traffic.
3. **24-Row CoolFlux DSP Telemetry Collector:** Samples nine verified factory AAC right-channel metrics (estimated voice-coil temperature, excursion, limiter gain/envelope, and three damage-estimator words) and dumps both histories upon fault or system shutdown.

---

## 8. Latest Physical Test Results

### Initial Deep Diagnostics Capture (`-24 dB`)
* **ALSA Card 0 Registration:** `15.605s` post-boot (`GPIO100` succeeded immediately; clean playback with no buzzing).
* **Fault Detection (`SPKS` + `SPKSR`):** `85.331s` at `-24 dB` (`ACKDMG` confirmed `+3 ms` later; power-down verified at `85.543s`).
* **Flight Recorder:** All 64 hardware rows preserved; the 59 pre-fault polls were identical up to `62 ms` before detection.

### Enhanced CoolFlux DSP Capture (`-60 dB`)
Fault occurred at `99.353s` (`ACKDMG` confirmed and power-down completed within `~14 ms`). All 64 hardware rows and 24 DSP rows were preserved:

| Telemetry Metric | Captured Value | Notes / Scale Reference |
| :--- | :--- | :--- |
| **Reported Gain** | `-60 dB` | Minimal gain setting |
| **Estimated Coil Temperature** | `41.25` | Factory model limit: `90` (well below thermal threshold) |
| **Estimated Speaker Excursion** | Near zero | Relative to factory model limit |
| **Limiter Gain** | Unity (`1.0`) | No sustained limiting active |
| **Limiter Envelope** | Changed in final sample | Captured `126 ms` before fault; units unverified |
| **Damage-Estimator Words** | `0, 0, 0` (all 5 reads) | Last read `897 ms` prior to detection |
| **DSP Feature RPCs** | `14` successful | No RPC transport errors |
| **Clock & Routing State** | Stable | Unchanged across healthy polls (`63 ms` pre-fault) |
| **PipeWire Error Counter** | Unchanged | Digital stream continued unaffected |
| **Protection Result** | `SPKS` / `SPKSR` / `ACKDMG` | Amplifier safely muted and powered down |

*(Sampling intervals of `63 ms` to `897 ms` prior to fault detection mean very brief transient spikes immediately preceding shutdown cannot yet be ruled out.)*

---

## 9. Root-Cause Assessment

| Hypothesis | Assessment | Supporting Evidence |
| :--- | :---: | :--- |
| **Sustained Thermal Overload** | ❌ Unlikely | Coil temp (`41.25`) stayed far below factory limit (`90`) |
| **Sustained Over-Excursion** | ❌ Unlikely | Excursion telemetry remained near zero |
| **Limiter Overload** | ❌ Unlikely | Limiter gain stayed at unity |
| **PipeWire / ALSA Pipeline Failure** | ❌ Unlikely | PipeWire continued cleanly with zero error increments |
| **Clock / MI2S Routing Dropout** | ❌ Unlikely | Hardware flight recorder showed stable clocks/routing |
| **Recovery Driver Side-Effects** | ❌ Ruled Out | Fault reproduces identically on the unmodified daily driver |
| **Missing Android ADSP / ACDB Processing** | 🔍 High Priority | Android applies upstream Qualcomm calibration/EQ/gain curves (`Forte_*.acdb`) before MI2S |
| **Speaker Model / V-I Feedback Mismatch** | 🔍 Plausible | Live calibrated V/I feedback is unverified in Linux |
| **Physical Speaker / Sense Circuit Defect** | ⚠️ Unconfirmed | Worked previously on Android, but electrical measurement is pending |

---

## 10. Android vs. Fedora Audio Pipeline Comparison

Offline analysis of the Xiaomi Mi 6 (`sagit`) LineageOS device configuration and proprietary firmware archives is underway to compare upstream DSP processing against Fedora:

```text
Android Reference Path:
Application ──▶ AudioFlinger ──▶ Qualcomm Audio HAL ──▶ ADSP (ACDB Cal) ──▶ MI2S ──▶ TFA9888 ──▶ Speakers

Current Fedora Linux Path:
Application ──▶ PipeWire ──────▶ ALSA / ASoC ─────────▶ Qualcomm ADSP ────▶ MI2S ──▶ TFA9888 ──▶ Speakers
```

**Target Calibration & Topology Files Under Inspection:**
* `Forte_Speaker_cal.acdb` / `Forte_General_cal.acdb` / `Forte_Global_cal.acdb`
* `Forte_workspaceFile.qwsp`
* `adsp_avs_config.acdb`
* `tfa98xx_aac.cnt`

Key comparison areas include upstream EQ/filtering, dynamic range compression, gain staging, volume curves, I/V feedback routing, and PCM format initialization.

---

## 11. Proposed Development & Fallback Strategy

### 1. Preferred Path: Fix Upstream Processing / Feedback Discrepancy
If the Android comparison identifies missing ADSP calibration, routing, or feedback configuration, apply a targeted fix to the Linux audio stack while keeping **all factory speaker protections intact**.

### 2. Fallback Path: Opt-In Reduced-Power Stereo Profile
If proprietary CoolFlux SpeakerBoost damage-detection cannot be reconciled with mainline/downstream Linux, develop a **separate, explicitly opt-in** GRUB configuration featuring:
* Reliable stereo playback capped well below stock Android's maximum electrical output.
* Standard KDE volume controls (capped at 100%, no software over-amplification).
* Hardware fault protections retained wherever possible, with clear experimental warnings and instant rollback.

> **⚠️ Hardware Safety Policy:** Disabling speaker-damage protection is strictly a last-resort research avenue and will **never** be enabled by default. Any alternative profile will carry explicit experimental warnings regarding hardware limits.

---

## 12. Installed GRUB Boot Configurations

1. **`Fedora Linux - Xiaomi Mi 6 - KDE Plasma`** *(Default — 5s timeout; daily driver)*
2. **`Fedora Linux - Xiaomi Mi 6 - KDE Plasma - Audio Deep Diagnostics`** *(Isolated diagnostic module with flight recorder & DSP collector)*
3. **`KDE Plasma - Speaker Disabled`** *(Holds TFA9888 in reset for silent daily operation)*
4. **`KDE Plasma - Hardware Development Tests`** *(Experimental subsystem validation)*
5. **`Console Recovery`** *(TTY fallback environment)*

---

## 13. Preserved Evidence & Archives

* **Golden Audio Baseline:** `~/Downloads/mi6-clean/golden-audio-2026-11-27/`
* **Documentation Suite:** `AUDIO_BRINGUP.md`, `AUDIO_DEEP_DIAGNOSTICS.md`, `PROJECT_STATUS.md`, `HANDOFF.md`, `ANDROID_AUDIO_COMPARISON.md` *(in progress)*
* **Archived Artifacts:** Original stereo driver sources, retired recovery driver + 35 offline fault simulations, decoded 64-row hardware & 24-row DSP histories, module ABI verification logs, and SHA256 checksum receipts.

---

## 14. Overall Xiaomi Mi 6 Project Status

While audio reliability is the primary multimedia blocker, the broader native Fedora port has achieved extensive hardware bring-up in ten days:

| Subsystem / Feature | Status | Subsystem / Feature | Status |
| :--- | :---: | :--- | :---: |
| **Native Fedora 45 ARM64 Boot** | 🟢 Working | **Wi-Fi (2.4 / 5 GHz)** | 🟡 Connects (throughput instability) |
| **EDK2 UEFI / rEFInd / GRUB** | 🟢 Working | **Bluetooth** | 🟢 Basic functionality working |
| **Internal UFS Storage (EXT4)** | 🟢 Working | **Internal Stereo Speakers** | 🟡 Intermittent (`ACKDMG` fault) |
| **KDE Plasma Wayland Desktop** | 🟢 Working | **USB Charging** | 🟡 Demonstrated (limited current) |
| **Adreno 540 (`FD540`) 3D Accel** | 🟢 Working | **USB OTG & Role Switching** | 🔴 Incomplete |
| **Internal LCD & Touchscreen** | 🟢 Working | **Power & Idle Optimization** | 🔴 Incomplete |
| **Accelerometer & Auto-Rotation** | 🟢 Working | **Ambient Light Sensor** | ⚪ Not implemented |
| **Power & Volume Buttons** | 🟢 Working | **Fingerprint / Home Button** | ⚪ Incomplete |
| **Battery Telemetry (PMI8998)** | 🟢 Working | **Cameras / Calls / Mobile Data** | ⚪ Not established |

---

## 15. Remaining Priorities & Final Assessment

### Next Steps (At a Sustainable School-Year Pace)
1. Complete the **Android vs. Fedora audio calibration comparison** (`Forte_*.acdb` & `tfa98xx_aac.cnt`).
2. Test identified configuration/routing fixes and verify whether protected stereo playback stabilizes.
3. Evaluate a validated opt-in reduced-power audio profile if proprietary SpeakerBoost behavior remains incompatible.
4. Address **Wi-Fi throughput stability**, **USB-C role switching / charging**, and **idle power optimization**.

### Final Assessment
The Xiaomi Mi 6 audio subsystem has moved far beyond initial bring-up: **ADSP communication, ALSA registration, PipeWire routing, factory calibration loading, and clean physical stereo output are all proven.** The challenge is no longer getting sound out of the speakers—it is resolving the right-channel `SPKS`/`SPKSR`/`ACKDMG` protection trigger so already-working speakers play reliably.

---

<div align="center">

**Current Milestone:** Functional Stereo Output Achieved • Continuous Playback Under Investigation  
*Built on the work of the Linux mainline, MSM8998, postmarketOS, Mesa Freedreno, EDK2, Fedora, and KDE communities.*

</div>
