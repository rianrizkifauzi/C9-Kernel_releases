# C9 Kernel · Releases

Pre-built **C9 Custom Kernel** zips untuk Xiaomi devices.

> **Source / build pipeline:**
> - [C9-Kernel_xiaomi_whyred_44](https://github.com/rianrizkifauzi/C9-Kernel_xiaomi_whyred_44) — kernel 4.4 builder

---

## Latest builds

| Device | Codename | Kernel | Latest |
|---|---|---|---|
| Redmi Note 5 Pro | `whyred` | 4.4.x | **[Latest release](../../releases/latest)** |

---

## Installation guide

### Requirements

- Unlocked bootloader
- TWRP / OrangeFox recovery installed
- Backup boot.img stock (penting!)

### Steps

1. **Download** zip kernel sesuai device codename
2. **Reboot ke recovery** (TWRP / OFOX)
3. **Backup current boot** partition (Backup → Boot)
4. **Install** zip → swipe to confirm
5. **Reboot system**

### Post-flash setup

#### 1. Install KernelSU-Next Manager

Download APK dari [KernelSU-Next releases](https://github.com/KernelSU-Next/KernelSU-Next/releases). Install via file manager.

Buka Manager → Home page should show:
- Status: **Working**
- Version: `v3.2.0-legacy (33129)`
- Hook mode: **Manual**
- Kernel: `4.4.302-C9-whyred-KSUN-v1.0`

#### 2. Install Zygisk Next

Download zip dari [ZygiskNext releases](https://github.com/Dr-TSNG/ZygiskNext/releases) (latest stable, e.g. `Zygisk-Next-1.3.4-746-d1b76b3-release.zip`).

Manager → tab **Module** → **Install from storage** → pilih zip → Reboot.

#### 3. Verify Zygisk Next running

Buka app **Zygisk Next** standalone:
- Root implementation: ✅ KernelSU (33129)
- Zygote Monitor: ✅ Running
- zygote (64): ✅ Injected
- zygote_secondary (32): ✅ Injected

---

## Hide root setup (anti-detection)

> **Note:** Shamiko sudah deprecated di KSU baru. Gunakan ZN built-in denylist + KSUN per-app config.

### Configure Zygisk Next

App **Zygisk Next** → Settings → **Denylist Policy** → pilih **Unmount Only**.

### Configure per-app di KSUN Manager

1. Manager KSUN-Next → tab **Superuser**
2. Tap target app (banking / e-wallet / game)
3. Tap **Custom**
4. Toggle **Umount modules** ON
5. Repeat untuk app lain
6. Reboot

Apps yang typically perlu umount: BCA, BNI, Mandiri Livin, DANA, OVO, GoPay, Pokemon GO, Netflix.

Apps yang **tidak perlu** umount: browser, WhatsApp, IG, YouTube, Spotify.

---

## Recommended companion modules

| Module | Purpose |
|---|---|
| **[PlayIntegrityFix](https://github.com/chiteroman/PlayIntegrityFix/releases)** | Pass Play Integrity attestation |
| **[TrickyStore](https://github.com/5ec1cff/TrickyStore/releases)** | Hardware attestation bypass |
| **[Zygisk-Assistant](https://github.com/snake-4/Zygisk-Assistant/releases)** | Modern root hider |

Install via Manager → Module → Install.

---

## Troubleshooting

### Bootloop after flash

1. Boot ke TWRP / OFOX
2. Restore backup boot partition
3. Or flash original boot.img

### Module install fails dengan "version too old"

Make sure pakai Manager v3.2.0-spoofed atau later (sudah include ksud 33129+).

### Banking app masih detect root

1. Verify ZN Denylist Policy = **Unmount Only**
2. Per-app **Umount modules** = ON di Manager Superuser
3. Install **PlayIntegrityFix** module
4. Clear cache & data app target
5. Reboot fresh

---

## Bug reports

Open issues di **builder repo** (kernel 4.4): [issues](https://github.com/rianrizkifauzi/C9-Kernel_xiaomi_whyred_44/issues)

Sertakan:
- Device codename + ROM
- Kernel build version (filename)
- Output `dmesg | grep -iE "ksu|avc|denied"` via Termux
- Steps to reproduce

---

## Disclaimer

**No warranty.** Custom kernel modifies bootimage, risk:
- Bootloop (recoverable)
- Bricked device (rare with proper backup)
- Banking app may still detect (depends on app version)

Use at your own risk. Author tidak bertanggung jawab atas kerusakan.

---

Built by **JorianPonomaref**.

License: GPL-2.0 (inherited from kernel source).
