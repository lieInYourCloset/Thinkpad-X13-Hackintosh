# ThinkPad X13 Gen 1 (Intel) Hackintosh EFI

OpenCore Hackintosh EFI configuration for **ThinkPad X13 Gen 1 (Intel)**, upgraded and adapted from [mifjpn/Thinkpad-X13-Hackintosh](https://github.com/mifjpn/Thinkpad-X13-Hackintosh). Tested and verified on **macOS 14 Sonoma (14.4+)** in a single-disk dual-boot setup alongside **Arch Linux**.

> **Full Installation Guide & Troubleshooting (Chinese)**: [ThinkPad X13 黑苹果（macOS Sonoma）安装与踩坑记录](https://declipseb.me/blog/thinkpad-x13-hackintosh-sonoma/)

---

## Version Info

- **OpenCore**: `1.0.8` (configured with OCAT `20250001`)
- **Tested macOS**: `macOS Sonoma 14.x (14.4+)`
- **Dual-Boot Setup**: `macOS Sonoma` + `Arch Linux` (GRUB chainloading OpenCore)

---

## Hardware Specifications

| Component | Model / Specs |
| :--- | :--- |
| **Model** | ThinkPad X13 Gen 1 (Intel) |
| **CPU** | Intel Core i5-10210U |
| **iGPU** | Intel UHD Graphics |
| **RAM** | 16GB DDR4 |
| **Storage** | 512GB NVMe SSD |
| **Wi-Fi / BT** | Intel Wi-Fi (e.g., AX201) |
| **Audio** | Realtek ALC257 (*verify on your unit*) |
| **BIOS** | Latest via Lenovo Commercial Vantage |

---

## Hardware Compatibility

### Working
- [x] Intel UHD Graphics hardware acceleration
- [x] Wi-Fi (`AirportItlwm.kext` for Sonoma; works out of the box in Recovery)
- [x] Battery status & percentage (`ECEnabler.kext` 1.0.6)
- [x] Keyboard, TrackPoint, and Trackpad (multi-touch gestures)
- [x] Audio (speakers & microphone) and brightness/volume hotkeys
- [x] Ethernet (`en0`), USB ports, and iServices (iCloud, App Store, Apple Music)

### Known Issues / TODO
- [ ] **Intel Bluetooth**: Currently stuck spinning / fails to initialize properly; pending fix.
- [ ] **Thermals & Power Management**: Idle/light-load temperatures under macOS are noticeably higher than on Arch Linux; further tuning of `X86PlatformPlugin` and `CPUFriend` is recommended.
- [ ] **Hardware Limitations**: No AirDrop / Apple Watch Unlock (Intel Wi-Fi), no Fingerprint / IR Camera, no FairPlay DRM in Safari (use Chrome/Edge), and no Thunderbolt hot-plugging.

---

## Key Changes from Upstream

1. Upgraded OpenCore to `1.0.8` and updated core kexts using OCAT (`20250001`).
2. Manually updated `ECEnabler.kext` to `1.0.6` (bypassing broken auto-fetch in OCAT).
3. Replaced `Itlwm.kext` with the macOS 14 Sonoma build of `AirportItlwm.kext`.
4. Set `Misc -> Security -> SecureBootModel` to `Disabled` to resolve the stage-2 reboot loop on macOS Sonoma 14.4+.

---

## Before You Use

1. **Generate Your Own SMBIOS**: `MLB`, `ROM`, `SystemSerialNumber`, and `SystemUUID` in `EFI/OC/config.plist` have been scrubbed and replaced with placeholders. You **must** generate your own serials using **OCAT** or [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) before signing in to any Apple ID.
2. **Firmware Updates**: Before wiping Windows, update **BIOS**, **Intel Management Engine**, and **Thunderbolt** firmware via Lenovo Commercial Vantage. Update them **individually** rather than in a batch to avoid Thunderbolt controller reset loops.
3. **BIOS Settings**: Disable `Secure Boot`, disable `Security Chip` / `TPM` (if needed), and ensure `UEFI Only` boot mode is enabled.

---

## Credits

- [mifjpn/Thinkpad-X13-Hackintosh](https://github.com/mifjpn/Thinkpad-X13-Hackintosh) — Base EFI configuration
- [Acidanthera](https://github.com/acidanthera) — OpenCore and core kexts
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — `AirportItlwm` driver
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) — OpenCore Install Guide
