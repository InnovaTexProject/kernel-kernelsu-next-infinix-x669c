# 🚀 KernelSU-Next Kernel — Infinix HOT 30i (X669C)

> **Developer: ItsFariz(InnovaTex)**
> Custom kernel Linux 4.19.325 LTS + **KernelSU-Next** untuk **Infinix HOT 30i (X669C)**.
> Dibangun dan diuji di ROM stok Android 12.

---

## 🇮🇩 Bahasa Indonesia

### 📱 Perangkat yang didukung
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Firmware yang diuji | ROM stok Android 12 (`SP1A.210812.016/250122V1402`, XOS 12) |
| Kernel base | Linux 4.19.325 LTS (CIP SLTS v4.19-st20) |

### 📥 Unduhan (tab Releases)
| File | Fungsi |
|---|---|
| `AnyKernel3-X669C-KernelSU-Next.zip` | **Flash utama**: installer AK3 via OrangeFox/TWRP (banner + device check + slot A/B aman) |
| `boot-X669C-KernelSU-Next.img` | Boot image untuk fastboot flash ke slot aktif |
| `boot-X669C-KernelSU-Next-OrangeFox.img` | Kombinasi: kernel ini + ramdisk OrangeFox R12.0 (flash ke partisi recovery) |
| `boot-X669C-KernelSU-Next-TWRP.img` | Kombinasi: kernel ini + ramdisk TWRP 12.1 (flash ke partisi recovery) |
| `X669C-KernelSU-Next.config` | Config kernel persis build ini |

### 📱 Manager yang cocok
Kernel ini butuh **KernelSU-Next Manager** dengan versi yang cocok (driver versi 3.x, uapi 6):
👉 [Download Manager KernelSU-Next terbaru (arm64)](https://github.com/KernelSU-Next/KernelSU-Next/releases/latest)
Pilih file `KernelSU_Next_<versi>_release.apk` untuk arm64-v8a.

### ✨ Fitur
- KernelSU-Next built-in (bukan modul LKM): root, module system, umount, spoofing
- Driver hardware lengkap X669C: display FT8057, sentuh, charger AW32257/bq24158, USB-PD RT1711H, audio amp, fingerprint, WiFi internal
- `CONFIG_MODVERSIONS=y`, SELinux bisa digonta-ganti via Manager (`SECURITY_SELINUX_DEVELOP=y`, boot default enforcing)
- Installer AK3 dengan device check X669C + deteksi slot A/B aktif (menolak flash ke slot yang salah)

### ⚠️ Status pengujian & bug yang diketahui
- **Diuji hanya di ROM stok Android 12.** Di custom ROM/GKI lain belum diuji.
- Module kamera RAW membutuhkan langkah bind-mount metastore tambahan — di luar cakupan kernel ini; capability kamera bawaan tidak terpengaruh.
- Boot image kombinasi (KSUNext + recovery) memakai ramdisk recovery asli; kernel recovery mandirinya tetap stok seperti di repo recovery.

### 🔧 Cara flash
1. Download ZIP AK3 dari tab Releases, taruh di HP.
2. Boot ke OrangeFox/TWRP, install ZIP tersebut. Installer akan mencetak slot aktif dan menolak bila target partisi tidak cocok.
3. Reboot System, lalu buka KernelSU-Next Manager — status harus **Working**.
Alternatif: `fastboot flash boot_a boot-X669C-KernelSU-Next.img` (sesuaikan slot aktif `_a`/`_b`).

### 🐞 Lapor bug
Buka **Issues** di repo ini. Sertakan: fingerprint firmware, versi Manager, langkah reproduksi, dan bugreport/dmesg bila bisa.

### 📚 Sumber kode
- Kernel base: donor `anoraktrend/android_kernel_tcl_boratf` branch `lineage-24.0`
- Root driver: [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- Semua patch hardware X669C + build system: repo `InnovaTexProject/kernel-x669c-4.19`

---

## 🇬🇧 English

### 📱 Supported device
| Item | Detail |
|---|---|
| Device | Infinix HOT 30i / X669C (`Infinix-X669C`, board `CY-X669C-H6127`) |
| SoC | MediaTek Helio G37 (MT6765), arm64-v8a |
| Tested firmware | Stock Android 12 ROM (`SP1A.210812.016/250122V1402`, XOS 12) |
| Kernel base | Linux 4.19.325 LTS (CIP SLTS v4.19-st20) |

### 📥 Downloads (Releases tab)
| File | Purpose |
|---|---|
| `AnyKernel3-X669C-KernelSU-Next.zip` | **Main flash**: AK3 installer via OrangeFox/TWRP (banner + device check + safe A/B slot handling) |
| `boot-X669C-KernelSU-Next.img` | Boot image for fastboot flashing to the active slot |
| `boot-X669C-KernelSU-Next-OrangeFox.img` | Combo: this kernel + OrangeFox R12.0 ramdisk (flash to recovery partition) |
| `boot-X669C-KernelSU-Next-TWRP.img` | Combo: this kernel + TWRP 12.1 ramdisk (flash to recovery partition) |
| `X669C-KernelSU-Next.config` | Exact kernel config of this build |

### 📱 Matching Manager
This kernel needs the matching **KernelSU-Next Manager** (driver version 3.x, uapi 6):
👉 [Download the latest KernelSU-Next Manager (arm64)](https://github.com/KernelSU-Next/KernelSU-Next/releases/latest)
Pick the `KernelSU_Next_<version>_release.apk` for arm64-v8a.

### ✨ Features
- Built-in KernelSU-Next (not an LKM module): root, module system, umount, spoofing
- Full X669C hardware support: FT8057 display, touch, AW32257/bq24158 charger, RT1711H USB-PD, audio amp, fingerprint, internal WiFi
- `CONFIG_MODVERSIONS=y`, Manager-toggleable SELinux (`SECURITY_SELINUX_DEVELOP=y`, enforcing by default at boot)
- AK3 installer with X669C device check + active A/B slot detection (refuses to flash the wrong slot)

### ⚠️ Test status & known bugs
- **Tested only on the stock Android 12 ROM.** Not tested on other custom ROMs/GKIs.
- The RAW camera module needs an extra metastore bind-mount step — outside this kernel's scope; stock camera capability is unaffected.
- Combo boot images (KSUNext + recovery) reuse the original recovery ramdisks; standalone recovery repos keep the stock kernel inside recovery.

### 🔧 Flashing
1. Download the AK3 ZIP from the Releases tab and put it on the phone.
2. Boot into OrangeFox/TWRP and install the ZIP. The installer prints the active slot and refuses mismatched targets.
3. Reboot to System, then open KernelSU-Next Manager — status must show **Working**.
Alternative: `fastboot flash boot_a boot-X669C-KernelSU-Next.img` (adjust to your active slot `_a`/`_b`).

### 🐞 Bug reports
Open an **Issue** in this repo. Include: firmware fingerprint, Manager version, reproduction steps, and a bugreport/dmesg if possible.

### 📚 Sources
- Kernel base: `anoraktrend/android_kernel_tcl_boratf` donor, branch `lineage-24.0`
- Root driver: [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- All X669C hardware patches + build system: repo `InnovaTexProject/kernel-x669c-4.19`

### 📝 Changelog
- **v4.19.325-b85**: regresi b82 dicabut semua; patch AOSP (DT2W + banner) dipertahankan; `SELINUX_DEVELOP=y`; `MODVERSIONS=y`; terverifikasi kamera/screenshot normal di ROM stok.

---

⚠️ **Disclaimer:** Hanya diuji di ROM stok. Gunakan dengan risiko sendiri. **Developer: ItsFariz(InnovaTex)**
