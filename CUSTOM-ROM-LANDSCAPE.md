# Custom ROM landscape — vegas26 / XT2617V

**Reviewed:** 2026-12-23 evening  
**Method:** 8 targeted web searches + direct page reads of Deep865 alternate-GSIs doc, Deep865 2026-11-30 release notes, aosp-academy project pages (device overview, DSU walkthrough, preparation walkthrough), Kansas/MT6835 XDA root guide, droidrooter.com guide.

---

## The honest answer: no native device-specific ROMs exist for this phone yet

crDroid, PixelOS, Paranoid Android, Evolution X, Arrow, CalyxOS, GrapheneOS, DivestOS — **none have device trees or flashable builds for vegas26 / XT2617V.** The community is entirely on the GSI track, and that is not a failure: the GSI ecosystem has matured enough that it covers the realistic use cases.

---

## 1. What actually boots — the AOSP/TrebleDroid family (documented and tested)

Source: [Deep865 `docs/14-alternate-gsis.md`](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/14-alternate-gsis.md) + 2026-11-30 release notes

| ROM | Android base | Status | Notes |
|---|---|---|---|
| **LineageOS 23.2 microG** | 16 | ✅ verified (default) | Degoogled; most-tested |
| **Infinity-X 4.2** | 17 | ✅ verified 2026-11-30 | Lineage-based, feature-heavy, GApps optional without build |
| Voltage 5.11 | 16 | 🔵 same family, expected | EROFS image; not yet tested on this unit |
| AOSP 16 (ponces) | 16 | 🔵 same family, expected | Baseline build |
| SuperiorOS | 15 | 🔵 same family, expected | Older base |
| **HyperOS 3 / ColorOS 16 / Realme UI** | 16/16/15 | ❌ confirmed broken | MIUI vold `encryptFstab` fails against vendor KeyMint |

**All five of the AOSP-family entries use the same flash path** — single `system.img` to `system` in fastbootd, keeping stock `vendor`. They are functionally interchangeable for install; differences are UI/feature only.

**microG works on Infinity-X without a custom build.** Infinity-X's `frameworks_base` already carries LineageOS's key-pinned microG spoofing (`MicrogUtils`, JNI, `PackageManager` hooks). Install three APKs and it works. No `android.permission.FAKE_PACKAGE_SIGNATURE` needed or expected.

**NFC was never broken — just never started.** The vendor's NXP HAL init script requires `persist.vendor.nfc.config_file_name` to be set; AOSP-family GSIs don't set it, so the HAL never starts. The Deep865 `nfc-hal-fix.zip` Magisk module sets the property in `post-fs-data.sh`. After a reboot, NFC works.

---

## 2. Post-install script — mandatory three fixes (new: now published as a script)

Source: Deep865 `scripts/postinstall-gsi.sh` (released 2026-11-30, 11 downloads)

```sh
# Run after every fresh GSI install or factory reset:
adb push scripts/postinstall-gsi.sh /data/local/tmp/postinstall.sh
adb shell sh /data/local/tmp/postinstall.sh
```

What it sets (every ROM needs all three):

1. `preferred_network_mode = 9` (LTE) — GSIs default to 0 (3G); US 3G is shut down
2. `statusbar_extra_padding_top = 8` — fixes shade clock clipped on 68 px status bar
3. Disables cutout emulation hole — prevents grey band across launcher top

Magisk bonus: `Settings → Superuser → Apps and ADB` — without this, `adb shell su` is silently denied even with root installed.

---

## 3. aosp-academy — the most significant new discovery

**URL:** https://jim-wyatt.github.io/aosp-academy/  
**Source:** [github.com/jim-wyatt/aosp-academy](https://github.com/jim-wyatt/aosp-academy)  
**Device:** XT2617V, build `-4-2`, two confirmed units

This is an independent educational AOSP project targeting **exactly Brad's device** — same model, same firmware, same `-4-2` build. It is non-commercial, non-affiliated, and uses a novel approach that bypasses the entire recovery/slot flashing problem:

**The DSU approach:** instead of flashing a GSI to `super`, it boots a second system image from files in `/data` using Android's built-in **Dynamic System Updates (DSU)**. Nothing is flashed. The A/B slots, `init_boot`, and stock system are untouched. The DSU system gets its own separate userdata. Going back to stock is `aosp-academy gsi stock` and a reboot.

**What runs through DSU on this exact hardware:**
- Google's official AOSP Android 17 GSI (`CP4A.261205.010`, verified)
- Boots to lock screen in ~36 seconds, SELinux enforcing
- Working: display (120 Hz), Wi-Fi, Bluetooth, NFC, GNSS, speaker, sensors, fingerprint HAL
- Partial: cameras — AOSP sees 2 of 3 camera devices
- Noisy but works: vibrator logs `setAmplitude` errors (patched in aosp-academy's own image)
- Cellular: modem confirmed present; no SIM was inserted, so LTE not tested

**Preparation walkthrough stages (confirmed on two `-4-2` units):**
1. Enterprise provisioning via Test DPC QR to bypass carrier activation without a plan
2. Temporary root via DFRoot/KernelSU for partition backup
3. Partition backup (full image set)
4. Bootloader unlock (val-protocol/`unlock-serial`)
5. Persistent root via Magisk on `init_boot_a`
6. Eight reversible Magisk modules (NFC fix, dev settings, charge cap, etc.)
7. DSU boot of GSI from `/data` — no slot operations needed

**What this changes for Brad:** DSU is the safest possible way to test a different Android version on this phone. If the DSU system doesn't boot, one `gsi stock` and reboot returns to stock — no recovery, no slot gymnastics, no BROM needed. This is a fundamentally lower-risk path than flashing a GSI to `super` and should be evaluated as the Gate 3 / Gate 4 test vehicle instead.

**The aosp-academy project also publishes its own Android 17 build** (`aospacademy_arm64`, built from AOSP source on a build node) deployable via DSU. This is distinct from Google's stock GSI.

**Explicit warning from the project:** "If a bad bootloader stops the phone reaching Fastboot, there is no vendor-independent recovery proven for this model." Matches all prior sources.

---

## 4. Kansas / XT2513-1 — sibling MT6835 FrankenFlash method (reference)

Source: [XDA 4791005 — Moto G 2025 (Kansas / XT2513-1)](https://xdaforums.com/t/moto-g-2025-kansas-xt2513-1-unlock-gsi-root-guide-android-16.4791005/)

Kansas is a different phone (Moto G 2025, MT6835, XT2513-1) but same SoC family. Its root method uses a "FrankenFlash" approach:
- Flash **Android 15 vbmeta** + **Android 15 vbmeta_system** (disable-verity) with an **Android 16 patched init_boot**
- This bypasses the AVB version mismatch that blocks vbmeta--disable-verity on a fully A16 unit
- After flash, first boot to recovery is expected; factory reset from there; second boot comes up rooted

This method is **Kansas-specific** — not directly applicable to vegas26 because vegas26 uses val-protocol unlock (not standard `fastboot oem unlock`) and the vbmeta version history differs. Research lead only; not a proven vegas26 path.

---

## 5. What confirmed does NOT exist

| ROM | Why |
|---|---|
| crDroid | No device tree, no maintainer, no reported attempts |
| PixelOS | No device tree; jnsi3rra/pixelos-vegas26 is a build config, not a full tree |
| Paranoid Android | No MT6835 support at all; Snapdragon-only currently |
| Arrow OS | Project appears inactive since 2024 |
| CalyxOS / GrapheneOS / DivestOS | Only Pixels (GrapheneOS), Fairphone, and a few select devices |
| Evolution X / ProtonAOSP / YAAP | No vegas26 device tree or maintainer found |
| Native LineageOS (source-built, device-specific) | jimmielin tree exists for A14/LOS23.2; Gavin-Guiii tree for LOS24. Neither is an official device or has OTA. Build host requirements are substantial (64GB RAM, 400GB) |

---

## Summary for Brad

The ROM landscape for this phone is: **GSIs only, AOSP family only**. The community has tested LineageOS 23.2 and Infinity-X 4.2 thoroughly. The other AOSP-family GSIs are expected to work but haven't been tested on this unit.

The most important new finding is **aosp-academy's DSU path** — booting a GSI from `/data` without touching slots or recovery at all. This is a lower-risk way to validate Android 17 or any GSI on the actual phone before committing to a `super` flash. It requires only: persistent root (already done), ADB, and disk space in `/data`.

No path was found that lowers the brick risk below what was previously documented. HOLD remains in force for any `super`/slot/recovery write.
