# Xiaomi Mi 6 (`sagit`) — Native Fedora Linux

### Day 9 Development Update — November 28, 2026

Transforming a 2017 Snapdragon 835 flagship into a usable pocket Linux computer running native desktop Linux — without Android's hardware abstraction layers, Halium, or `libhybris`.

The project currently runs **Fedora Linux ARM64** with **KDE Plasma Wayland**, a mainline-derived Linux kernel (`6.0.0-sagit-fedora`), native hardware drivers, and hardware-accelerated graphics.

---

## Project Overview

This project aims to bring a fully functional native Fedora Linux desktop experience to the **Xiaomi Mi 6 (`sagit`)**, using a mainline-based Linux kernel, hardware-accelerated graphics, and KDE Plasma Wayland.

The long-term goal is to turn the Xiaomi Mi 6 into a practical pocket-sized Linux computer with reliable hardware support, proper power management, and desktop applications. Fedora runs directly on the device's hardware — Android, emulation, virtual machines, and remote desktop connections are not required.

---

## Current Specifications

- **Device:** Xiaomi Mi 6 (`sagit`)
- **SoC:** Qualcomm Snapdragon 835 (`MSM8998`)
- **GPU:** Adreno 540
- **RAM:** 6 GB
- **Display:** 1080 × 1920, 60 Hz
- **OS:** Fedora Linux 45 ARM64
- **Desktop:** KDE Plasma 6.8.1
- **Display server:** Wayland
- **Kernel:** Linux `6.0.0-sagit-fedora`
- **Graphics:** Mesa Freedreno
- **Boot chain:** EDK2 UEFI → rEFInd → GRUB

---

## Hardware Support Status

🟢 Working | 🟡 Experimental / partially working | 🔴 Unresolved | ⚪ Untested

### Core System

| Feature | Status |
| :--- | :--- |
| Native Linux boot | 🟢 Working |
| UEFI boot | 🟢 Working |
| rEFInd and GRUB | 🟢 Working |
| Internal UFS storage | 🟢 Working |
| EXT4 root filesystem | 🟢 Working |
| CPU and RAM | 🟢 Working |
| Reboot and shutdown | 🟢 Working |
| CPU performance optimization | 🟡 In progress |

### Graphics and Display

| Feature | Status |
| :--- | :--- |
| Internal display | 🟢 Working |
| Backlight | 🟢 Working |
| Manual brightness control | 🟢 Working |
| Adreno 540 hardware acceleration | 🟢 Working |
| Mesa Freedreno | 🟢 Working |
| OpenGL rendering | 🟢 Working |
| KDE Plasma Wayland | 🟢 Working |
| Touchscreen | 🟢 Working |
| Rotated touchscreen coordinates | 🟢 Working |
| Automatic screen rotation | 🟢 Working |
| Desktop responsiveness | 🟡 Needs optimization |
| Higher GPU frequencies | 🟡 Restricted for stability |
| Vulkan acceleration | 🔴 Unsupported by current graphics stack |

### Physical Controls

| Feature | Status |
| :--- | :--- |
| Power button | 🟢 Working |
| Volume up button | 🟢 Working |
| Volume down button | 🟢 Working |
| USB keyboard | 🟡 Working in host configurations |
| Fingerprint reader | ⚪ Untested |
| Vibration motor | ⚪ Untested |
| Notification LED | ⚪ Untested |

### Sensors

| Feature | Status |
| :--- | :--- |
| InvenSense ICM20690 accelerometer | 🟢 Working |
| Qualcomm SLPI communication | 🟢 Working |
| Native KDE automatic rotation | 🟢 Working |
| Four cardinal orientations | 🟢 Working |
| Touchscreen transformation | 🟢 Working |
| Sensor stream power management | 🟢 Working |
| Clean sensor driver shutdown | 🟢 Working |
| Manual rotation lock | ⚪ Final verification pending |
| Ambient light sensor | ⚪ Planned |
| Automatic brightness | ⚪ Planned |
| Gyroscope | ⚪ Untested |
| Compass | ⚪ Untested |
| Proximity sensor | ⚪ Untested |

### Networking and Connectivity

| Feature | Status |
| :--- | :--- |
| Wi-Fi 2.4 GHz | 🟢 Working |
| Wi-Fi 5 GHz | 🟢 Working |
| Internet connectivity | 🟢 Working |
| Wi-Fi long-term stability | 🟡 Experimental |
| Bluetooth | 🟢 Working |
| Bluetooth audio | ⚪ Untested |
| Cellular modem | 🟡 Firmware and IPC initialization |
| Mobile data | ⚪ Untested |
| Phone calls | ⚪ Untested |
| SMS | ⚪ Untested |
| GPS | ⚪ Untested |
| NFC | ⚪ Untested |
| Infrared | ⚪ Untested |

### Audio

| Feature | Status |
| :--- | :--- |
| Qualcomm ADSP communication | 🟢 Working |
| ALSA sound card | 🟢 Working |
| PipeWire integration | 🟢 Working |
| WCD9335 audio codec | 🟢 Working |
| TFA9888 amplifier communication | 🟢 Working |
| Physical stereo playback | 🟡 Experimental |
| Earpiece playback in stereo mode | 🟡 Experimental |
| Bottom loudspeaker playback | 🟡 Experimental |
| Independent earpiece mode | 🟡 Under development |
| Speaker playback stability | 🔴 Unresolved |
| Microphone recording | ⚪ Untested |
| Wired headset audio | ⚪ Untested |

### Battery and Power Management

| Feature | Status |
| :--- | :--- |
| Battery percentage | 🟢 Working |
| Battery voltage | 🟢 Working |
| Battery current | 🟢 Working |
| Battery temperature | 🟢 Working |
| KDE battery indicator | 🟢 Working |
| USB charging | 🟡 Experimental |
| Full battery capacity reporting | 🔴 Incomplete |
| Remaining battery time estimation | 🔴 Incomplete |
| Automatic screen dimming | 🟢 Working |
| Screen-off and wake | 🟢 Working |
| Screen locking | 🟢 Working |
| Deep suspend | ⚪ Unverified |
| Idle power consumption | 🟡 Needs optimization |
| Battery life | 🟡 Needs optimization |

### USB

| Feature | Status |
| :--- | :--- |
| UEFI USB mass-storage mode | 🟢 Working |
| USB host functionality | 🟡 Demonstrated |
| USB OTG power output | 🟡 Experimental |
| USB charging | 🟡 Demonstrated |
| Automatic USB-C role switching | 🔴 Unresolved |
| Safe automatic VBUS control | 🔴 Under development |

### Cameras

| Feature | Status |
| :--- | :--- |
| Rear primary camera | ⚪ Untested |
| Rear secondary camera | ⚪ Untested |
| Front camera | ⚪ Untested |
| Camera flash | ⚪ Untested |

---

## Major Development Achievements

### Hardware-Accelerated Graphics

After extensive debugging, the Adreno 540 GPU is now functional through the native Linux MSM DRM driver and Mesa Freedreno. Several problems were identified and addressed, including:

- GPU clock controller configuration.
- Incorrect clock gating.
- GPU preemption handling.
- Runtime power management.
- Ringbuffer read-pointer initialization.
- GPU context switching.
- Invalid GPU memory accesses and IOMMU faults.

The verified graphics configuration successfully completed **18 out of 18** offscreen rendering tests, **131** pixel comparisons, and **66** native GPU fence tests. Hardware acceleration was subsequently demonstrated through a visible spinning cube and a functional KDE Plasma Wayland desktop.

### Native Battery Monitoring

The original Qualcomm fuel-gauge implementation failed to initialize correctly on the device. A dedicated PMI8998 battery-monitoring driver was developed to expose battery information through the standard Linux power supply subsystem.

Battery percentage, voltage, current, and temperature are now available, and KDE displays the actual battery percentage. The current implementation focuses on read-only monitoring without modifying factory battery calibration or charging parameters.

### Native Stereo Audio

Physical stereo playback has been achieved using native Linux audio technologies, including ALSA, ASoC, PipeWire, Qualcomm ADSP communication, the WCD9335 codec, and the TFA9888 speaker amplifier.

Development required addressing missing audio clocks, SLIMbus initialization, codec configuration, DSP communication, amplifier initialization, and factory speaker calibration. Both physical speakers have successfully produced audible sound. However, the implementation remains experimental — the bottom loudspeaker channel occasionally triggers a speaker-protection fault, causing the amplifier driver to safely disable playback. The exact cause remains unresolved. Speaker protection is retained, a speaker-disabled boot configuration remains available, and audio development is temporarily paused.

### Accelerometer and Automatic Screen Rotation

The latest major breakthrough is fully functional automatic screen rotation using the physical **InvenSense ICM20690** accelerometer. The implementation communicates with the Qualcomm SLPI sensor DSP through Sensor Manager and exposes orientation information to KDE through `iio-sensor-proxy`.

Verified results:

- **1,011** valid XYZ acceleration samples.
- Approximately **10 Hz** sensor sampling.
- All four cardinal orientations detected.
- Correct sensor mount matrix.
- Native KWin display transformations.
- Correct touchscreen alignment after rotation.
- Approximately **0.52%** of one CPU consumed by `SensorProxy`.

A Linux 6.0 QMI handling bug affecting sensor stream shutdown was also identified and corrected. The corrected implementation successfully stops sensor streaming when the display turns off, resumes streaming when the display wakes, and shuts down cleanly during reboot. No sensor-related shutdown errors were recorded during the corrected physical test.

---

## Current Limitations

Although many hardware features are now functional, the project is not yet ready for a stable public release. The main remaining issues are:

- Wi-Fi firmware crashes and inconsistent connection stability.
- Intermittent speaker-protection faults.
- Unresolved automatic USB-C role switching.
- Limited battery life and unoptimized power consumption.
- Conservative GPU frequency configuration.
- Unverified deep suspend.
- Missing camera and traditional smartphone functionality.
- Integration of separately tested hardware configurations into one unified boot configuration.

Working configurations and recovery entries are preserved independently to avoid losing progress during development.

---

## Development Roadmap

### Near-Term Objectives

- Ambient light sensor support.
- Native KDE automatic brightness.
- Unified KDE Plasma boot configuration.
- Additional sensor support.
- Wi-Fi stability improvements.
- CPU and GPU performance optimization.

### Longer-Term Objectives

- Reliable internal stereo audio.
- Automatic USB-C host and charging role switching.
- Improved battery life.
- Deep suspend and reliable resume.
- Microphone support.
- GPS and cellular functionality.
- Additional hardware peripherals.
- Camera support.
- Reusable kernel patches and documentation for other Linux distributions.

### Potential Future Firmware Project

A future goal is to develop a dedicated **Project Mu / Mu-Silicium** UEFI port for the Xiaomi Mi 6 and potentially other MSM8998 devices. This would involve reusing existing MSM8998 EDK2 platform support and adapting it to the Mu-Silicium framework. The current working UEFI implementation will remain in use until a replacement is properly developed and validated.

---

## Development Pace and Personal Update

Development has been extremely intensive over the past nine days. A significant amount of progress has been made in a relatively short period, but the long debugging sessions and constant hardware testing have started taking a toll on my mental health.

My mental state has been deteriorating a little recently, so I have decided to slow down development and take more time to rest.

The project is not abandoned or cancelled. I still intend to continue developing it, but updates may become less frequent, and I will no longer try to solve every hardware issue immediately. I would rather develop this project at a sustainable pace than burn myself out completely. There is currently no promised release date.

---

## Final Notes

In just nine days, this project has progressed from basic kernel boot experiments to a native Fedora KDE Plasma desktop with hardware-accelerated graphics, wireless networking, battery monitoring, experimental stereo audio, and fully functional automatic screen rotation.

The long-term goal remains to make the Xiaomi Mi 6 a practical pocket Linux computer using standard Linux technologies and native hardware drivers.

The project builds upon existing work from the Linux mainline community, MSM8998 developers, postmarketOS contributors, Mesa Freedreno developers, EDK2 developers, and other open-source projects. Existing proprietary device firmware is still required, and several drivers and patches are not yet upstream.

All reported hardware functionality reflects current development testing. Some features are available through separate experimental boot configurations and have not yet been consolidated into a single release.

**Project status:** Active development — reduced development pace.

Thank you to everyone following the project.
