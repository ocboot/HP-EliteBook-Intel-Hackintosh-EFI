# HP EliteBook Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-12-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **HP EliteBook Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **HP EliteBook 820 830 840 850 G3** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-820-830-840-850-G3-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-820-830-840-850-g3-efi/) |
| **HP EliteBook 820 840 850 G1** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-820-840-850-G1-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-820-840-850-g1-efi/) |
| **HP EliteBook 830 840 850 G5** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-830-840-850-G5-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-830-840-850-g5-efi/) |
| **HP EliteBook 830 840 850 G7** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-830-840-850-G7-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-830-840-850-g7-efi/) |
| **HP EliteBook 840 850 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-840-850-G2-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-840-850-g2-efi/) |
| **HP EliteBook 840 850 G4** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-840-850-G4-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-840-850-g4-efi/) |
| **HP EliteBook 8470p** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-8470p-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-8470p-efi/) |
| **HP EliteBook Elite x2 1012 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-Elite-x2-1012-G2-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-elite-x2-1012-g2-efi/) |
| **HP EliteBook Elite x2 G4 Tablet** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-Elite-x2-G4-Tablet-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-elite-x2-g4-tablet-efi/) |
| **HP EliteBook x360 1030 G2** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-x360-1030-G2-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-x360-1030-g2-efi/) |
| **HP EliteBook x360 1030 G3** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-x360-1030-G3-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-x360-1030-g3-efi/) |
| **HP EliteBook x360 1030 G7** | - | - | macOS | [Download 7z](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases/download/latest/HP-EliteBook-x360-1030-G7-EFI.7z) · [Details](https://ocboot.com/hp-elitebook-x360-1030-g7-efi/) |

## Model Notes & BIOS Settings

### HP EliteBook 820 830 840 850 G3

For HP EliteBook 820 G3, 840 G3, 850 G3, and similar models with 6th-gen Intel Skylake processors.

Key BIOS Settings:

1. Video Memory (DVMT Pre-Allocated): Manually set to 128MB (the default 32MB causes graphical artifacts).
2. Boot Options: Disable Legacy Boot/CSM and disable Secure Boot.
3. OS Support: Skylake is natively supported up to macOS Monterey; newer versions require patches.

Disable Legacy Boot/CSM and Secure Boot in BIOS.

Change Video Memory (DVMT Pre-Allocated) to 128MB.

### HP EliteBook 820 840 850 G1

For classic HP EliteBook 840 G1, 820 G1, 850 G1 models with 4th-gen Intel Haswell processors.

Notes: In BIOS boot settings, make sure to switch to UEFI mode with CSM enabled.

### HP EliteBook 830 840 850 G5

For HP EliteBook 830 G5, 840 G5, and 850 G5 business laptops.

Settings & Notes:

1. BIOS Settings: Video Memory (DVMT Pre-Allocated) must be set to 64MB, and both Legacy Boot/CSM and Secure Boot must be disabled.
2. Display Output: HDMI output works normally, and Type-C video output is well supported.

Set Video Memory to 64MB in BIOS, and disable Legacy Boot/CSM and Secure Boot.

HDMI output currently works; the trackpad works intermittently.

### HP EliteBook 830 840 850 G7

For HP EliteBook 830 G7, 840 G7, and x360 convertible variants (10th-gen Intel Comet Lake platform).

Installation Tip: Disable Secure Boot in BIOS and ensure storage mode is set to AHCI. iGPU acceleration and trackpad gestures work well.

### HP EliteBook 840 850 G2

For HP EliteBook 840 G2 and 850 G2 models with 5th-gen Intel Broadwell processors.

Configuration Notes: HD 5500 iGPU works normally, ALC280 audio is properly injected, and Wi-Fi is driven via AirportItlwm. Recommended OS: macOS Big Sur or Monterey.

In BIOS boot mode, set it to UEFI with CSM enabled, otherwise graphical glitches will occur.

### HP EliteBook 8470p

For the classic 3rd-gen Ivy Bridge HP EliteBook 8470p.

Recommended BIOS Settings:

1. SATA Mode: Set to AHCI.
2. Secure Boot: Disable.
3. Boot Mode: UEFI Hybrid mode is recommended.
4. Recommended OS: macOS Catalina 10.15.7 provides the smoothest experience.

### HP EliteBook Elite x2 G4 Tablet

For the HP Elite x2 G4 2-in-1 tablet (Whiskey Lake platform); verified on macOS Monterey and theoretically supports Ventura / Sonoma.

Usage & Tuning Notes:

1. BIOS Video Memory (DVMT Pre-Allocated): Must be set to 64MB or higher in the BIOS.
2. Input Devices: The touchscreen connects via USB or VoodooI2C. If the keyboard cover trackpad feels unresponsive, fine-tune the loading order between VoodooPS2Controller and VoodooI2C.
3. External Output: Type-C video output depends on the physical port wiring.

Set Video Memory to 128MB in BIOS.

### HP EliteBook x360 1030 G3

For the HP EliteBook x360 1030 G3 convertible ultrabook.

Usage & Setup Tips:

1. BIOS Settings: Disable Legacy Support (Legacy Boot/CSM) and Secure Boot. Video Memory defaults to 512MB, so no change is needed.
2. Features: Basic touch gestures are supported.
3. External Display: When using an external monitor, avoid enabling HiDPI on the built-in display simultaneously to prevent conflicts.

1. In BIOS -> Advanced -> Boot Options, disable Legacy Boot/CSM and disable Secure Boot.

2. Leave other settings as default; Video Memory is 512MB by default.

3. Audio Note: Audio may occasionally cut out during playback. Workaround: open Launchpad -> Other -> Audio MIDI Setup, create a Multi-Output Device, check both Built-in Speakers and Headphones, and set it as the output device (note that macOS system volume control will stop working, so control volume within apps/players).

4. External display output works, but only up to 30Hz.

Working: iGPU, audio, Wi-Fi, Bluetooth, trackpad, USB and Type-C, CPU power management. Known Issues: Wi-Fi drops after sleep; webcam does not work.

### HP EliteBook x360 1030 G7

For HP EliteBook x360 1030 G7 with i7-10710U, use the default config.plist. For other CPU models, use config-other.plist (rename it to config.plist).

In BIOS, make sure to set Video Memory (DVMT Pre-Allocated) to 64MB and disable Secure Boot.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/HP-EliteBook-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
