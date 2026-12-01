# ThinkPad Laptop — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ThinkPad Laptop** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ThinkPad E14 E15 Gen 2 AMD Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases/download/latest/ThinkPad-E14-E15-Gen-2-AMD-Ryzen-EFI.7z) · [Details](https://ocboot.com/thinkpad-e14-e15-gen2-amd-efi/) |
| **ThinkPad L14 Gen 1 AMD R7 Pro 4750U** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases/download/latest/ThinkPad-L14-Gen-1-AMD-R7-Pro-4750U-EFI.7z) · [Details](https://ocboot.com/thinkpad-l14-gen-1-r7-pro-efi/) |
| **ThinkPad T14 Gen 1 AMD R7 Pro 4750U** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases/download/latest/ThinkPad-T14-Gen-1-AMD-R7-Pro-4750U-EFI.7z) · [Details](https://ocboot.com/thinkpad-t14-gen-1-r7-pro-efi/) |
| **ThinkPad X13 Gen 1 AMD R7 Pro 4750U** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases/download/latest/ThinkPad-X13-Gen-1-AMD-R7-Pro-4750U-EFI.7z) · [Details](https://ocboot.com/thinkpad-x13-gen-1-r7-pro-efi/) |
| **ThinkPad X395 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases/download/latest/ThinkPad-X395-Ryzen-EFI.7z) · [Details](https://ocboot.com/thinkpad-x395-efi/) |

## Model Notes & BIOS Settings

### ThinkPad E14 E15 Gen 2 AMD Ryzen

ThinkPad E15 Gen 2 AMD (Ryzen 5 4500U, Zen 2 architecture) Hackintosh verified on Sonoma 14.7.1.

Notes: The stock SSD may not be supported on Hackintosh.

ThinkPad E14 Gen 2 AMD (Ryzen 5 4600U) Hackintosh verified on Ventura 13.6.5.

Two installation notes: First, the stock Samsung SSD cannot be used for macOS—please install a separate SSD.

Tested on Ventura; theoretically supports up to Sonoma 14.4, which you can try, though Ventura is recommended.

Disable Secure Boot in the BIOS.

Compatible with: E14 / E15 Gen 2

### ThinkPad L14 Gen 1 AMD R7 Pro 4750U

ThinkPad L14 Gen 1 AMD (Ryzen 7 Pro 4750U, 8 cores / 16 threads) Hackintosh verified on Ventura 13.7.1.

Notes: The stock SSD may not be supported—if it is a Samsung drive, it is generally unsupported and must be replaced.

Compatible with: L14 / L15 Gen 1

### ThinkPad T14 Gen 1 AMD R7 Pro 4750U

ThinkPad T14 Gen 1 AMD (Ryzen 7 Pro 4750U) Hackintosh: initially released in 2024 for Ventura 13.6.7, updated in 2025-07 to support Sequoia 15.4.1.

macOS Ventura 13 is recommended.

Compatible with: ThinkPad P14s Gen 1 (AMD)

### ThinkPad X13 Gen 1 AMD R7 Pro 4750U

ThinkPad X13 Gen 1 AMD (Ryzen 7 Pro 4750U) Hackintosh verified on Sonoma 14.6.

Disable Secure Boot in the BIOS.

Compatible with: T14s Gen 1

### ThinkPad X395 Ryzen

4-core CPU; runs Sequoia 15 without issue. Core features work, hardware acceleration is still unavailable, though GLFriend can fix it along with Chrome graphical glitches.

External display output is untested, though it should generally work since this model has no dGPU.

Audio codec is ALC257; audio output works properly, microphone status is unknown.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ThinkPad-Laptop-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
