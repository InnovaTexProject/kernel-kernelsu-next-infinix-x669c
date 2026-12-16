# 🚀 KernelSU-Next Kernel — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Custom Linux 4.19.325 LTS kernel + **KernelSU-Next** for the **Infinix HOT 30i (X669C)**, built and tested on the stock Android 12 ROM.

## Device
- Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) — MediaTek Helio G37 (MT6765), arm64
- Tested firmware: stock Android 12 (`SP1A.210812.016/250122V1402`, XOS 12)
- Kernel base: Linux 4.19.325 LTS (CIP SLTS v4.19-st20)

## Downloads & Manager (Releases)
| File | Purpose |
|---|---|
| `AnyKernel3-X669C-KernelSU-Next.zip` | Main flash via OrangeFox/TWRP (banner + device check + safe A/B slot handling) |
| `boot-X669C-KernelSU-Next.img` | Fastboot flash to the active slot |
| `boot-X669C-KernelSU-Next-OrangeFox.img` | Combo: this kernel + OrangeFox ramdisk (recovery partition) |
| `boot-X669C-KernelSU-Next-TWRP.img` | Combo: this kernel + TWRP ramdisk (recovery partition) |
| `KernelSU-Next-Manager.apk` | Matching Manager (driver 3.x, uapi 6) |
| `X669C-KernelSU-Next.config` | Exact kernel config of this build |

📱 Manager download (upstream): https://github.com/KernelSU-Next/KernelSU-Next/releases/latest — pick the arm64 `KernelSU_Next_<version>_release.apk`.

## Features
- Built-in KernelSU-Next: root, module system, umount, spoofing
- Full X669C hardware support: FT8057 display/touch, AW32257/bq24158 charger, RT1711H USB-PD, audio amp, fingerprint, internal WiFi
- `CONFIG_MODVERSIONS=y`; Manager-toggleable SELinux (`SECURITY_SELINUX_DEVELOP=y`, enforcing by default at boot)
- AK3 installer with X669C device check + active A/B slot detection

## Changelog
- **v4.19.325-b85** — reverted the b82 regressions (LED polarity, ramdisk fingerprint, `MODVERSIONS=n`)
- Kept proven AOSP patches: DT2W `KEY_POWER` + kernel banner `(InnovaTexProject@x669c)`
- `CONFIG_SECURITY_SELINUX_DEVELOP=y` with enforcing boot default
- Device-verified on stock ROM: 2 camera devices normal, screenshots normal, all hardware gates pass

## Install
Flash `AnyKernel3-X669C-KernelSU-Next.zip` in OrangeFox/TWRP, reboot to System, then open KernelSU-Next Manager — status must show **Working**.
Alternative: `fastboot flash boot_a boot-X669C-KernelSU-Next.img` (adjust to your active slot).

## Known issues
- Tested only on the stock ROM.
- The RAW camera module needs an extra metastore bind-mount step (outside this kernel); stock camera capability is unaffected.

## Bug reports
Open an Issue with your firmware fingerprint, Manager version, reproduction steps, and a bugreport/dmesg if possible.

## Sources
- Kernel base: `anoraktrend/android_kernel_tcl_boratf` donor (`lineage-24.0`)
- Root driver: [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- X669C hardware patches + build system: `InnovaTexProject/kernel-x669c-4.19`

⚠️ **Disclaimer:** Tested only on the stock ROM. Use at your own risk. **Developer: ItsFariz(InnovaTex)**
