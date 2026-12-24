# New Research Findings — 2026-12-23 Evening Sweep

**Sources:** Deep865 release notes + walkthrough + recovery test results + troubleshooting doc + modem unlock doc; AOSP Academy hardware inventory; Hovatek signed-DA thread; Pandora Tool Ultra 10.4.0 changelog; broad web search for reddit/forums/unbricking tools.

---

## 1. Recovery test results — exact hashes and what failed (new)

Source: [Deep865 recovery test results](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/11-recovery-test-results.md)

| Recovery | Result | SHA-256 (first 8) |
|---|---|---|
| OrangeFox R12.0 (12.1 core `8cd9df2b4`) | **17/17 + ADB sideload verified** | `873b5614…` |
| TWRP 3.7.1-12 | **17/17** | `0a241558…` |
| PBRP 4.x | **17/17** | `c899f61e…` |
| OrangeFox 14.1 fit | **FAIL — bootloop** | `7fb3c54e…` |
| OrangeFox 16.0 fit | **FAIL — bootloop** | `3d9cccc9…` |
| OrangeFox 14.1 full / 16.0 full | **Over vendor_boot limit (~55.5 MB)** | — |

The 14.1 and 16.0 builds fail in recovery userspace on Android 16 vendor — not a header/DTB issue. The working branch is **12.1/R12.0 only**.

**What 17/17 actually covers:** `ro.product.device = vegas26`, FBE decryption, `/sdcard` read/write, `gatekeeper.trustonic.so`, **FocalTech FT8725 touch** (`ft8725` productinfo, four input event nodes), six `dsi-panel-mot-*` modules, AW862x haptics, `/metadata` mount, MTP/ADB, backup directories, kernel/slot/SELinux checks. **ILITEK `77600` touch is NOT in the test matrix.**

---

## 2. The FocalTech driver bug — wrong `.ko` bundled (critical new detail)

Source: [Deep865 troubleshooting doc](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/04-troubleshooting.md)

The recovery ramdisk's bundled `focaltech_0flash_mmi_v3.ko` (412,600 bytes, MD5 `85263c…`) is the **wrong variant** and fails with `ENODEV`. The fix is to use the phone's own stock module from `vendor_dlkm` (234,560 bytes, MD5 `c0af43…`), which is baked into both `vendor/lib/modules` and `vendor_dlkm/lib/modules` in the final recovery.

This means: a recovery built without this fix has no touch on **any** panel variant. The published Deep865 builds include the fix.

**Implication for `77600` units:** the display panel modules in the recovery tree include `dsi-panel-mot-vdo-tm-ili77600a-1080-2388-*`, meaning the display (not touch) for ILITEK units is covered. Touch requires an ILITEK touch module — not confirmed as present or loadable.

---

## 3. The `enablefilecrypto_failed` / `init_user0_failed` root cause — documented exactly

Source: [Deep865 troubleshooting doc](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/04-troubleshooting.md)

The pstore trace:
```
init: Calling: /system/bin/vdc cryptfs encryptFstab /dev/block/by-name/userdata /data false f2fs false 0
vdc: Command: cryptfs encryptFstab ... Failed: Status(-8, EX_SERVICE_SPECIFIC): '0: '
init: [libfs_mgr] Encryption failed
init: Exec service failed, status 25: Rebooting into recovery, reason: enablefilecrypto_failed
```

Cause: `fastboot -w` and CLI `mkfs` create a valid filesystem but skip the vendor crypto setup path. The vendor's `vold` cannot complete metadata encryption on it.

Fix: always use **stock recovery factory reset** or **Android Settings → Erase all data** for the first `/data` wipe. After that, GSIs can be hot-swapped without wiping. This confirms and explains what Deep865 and fergatronanator both noted without the pstore trace.

---

## 4. Display shade clock fix — specific adb command

Source: [Deep865 troubleshooting doc](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/04-troubleshooting.md)

```sh
adb shell settings put system statusbar_extra_padding_top 8
```

This fixes the notification shade clock being clipped at the top edge (68px status bar, shade header starts at y=0). Survives reboots; cleared by factory reset. **Do not** use `com.android.internal.display.cutout.emulation.hole` — it moves text down but reserves the strip as an emulated cutout, rendering a grey band across the top of the launcher.

---

## 5. No-service-after-GSI — exact diagnostic commands

Source: [Deep865 troubleshooting doc](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/04-troubleshooting.md)

```powershell
adb shell settings get global preferred_network_mode  # 0 = wrong (WCDMA_PREF)
adb shell logcat -b radio -d | Select-String 'setAllowedNetworkTypes'
# filteredRaf = GPRS|UMTS|GSM (no LTE) confirms the bug
```

Fix:
```powershell
adb shell settings put global preferred_network_mode 9
adb reboot
# After: filteredRaf = GPRS|UMTS|LTE|GSM|LTE_CA, registered within ~1 minute
```

Note: `gsm.sim.state` can stay `LOADED,NOT_READY` even when registered on LTE — check `RegStateResult` in `logcat -b radio` instead.

---

## 6. Lenovo MT6835 DA also fails — negative result confirmed independently

Source: [Hovatek Forum thread-50232](https://www.hovatek.com/forum/thread-50232.html)

An independent researcher tested the **Lenovo Tab K11 Gen 2 (TB336FU) MT6835 DA** (same hw_code 0x1209) against a preloader-only Motorola unit. Result: `DAA_SIG_VERIFY_FAILED (0x7024)` on four consecutive full handshakes.

**Conclusion (documented):** "Lenovo's tablet signing key and Motorola's phone signing key do not appear to sit in the same tier, even though Lenovo owns Motorola." The preloader handshake itself worked fine — the DA upload fails at the signature check.

As of the thread's last update (Dec 2026), no one has found a working Motorola-signed MT6835 DA. Three follow-up posts (Oct–Dec 2026) repeated the question without an answer. This is now the most specific independent confirmation that the signed-DA gap is real.

---

## 7. Pandora Tool Ultra 10.4.0 (2026-12-10) — claims MT6835 support

Source: [z3x-team.com news post #160](https://z3x-team.com/news-post/?id=160)

Pandora Tool Ultra 10.4.0 (released 2026-12-10) claims:
- MT6835 in its "MediaTek V6: Full Functionality" list (alongside MT6789, MT6878, MT6895, MT6897)
- "Updated DA packages for Lenovo, Motorola and Nothing"
- "Improved V6 authorization and server DA package handling"

**What this means:** Pandora is a paid commercial service-tool (not free, server-authenticated, not usable as a standalone offline DA). Its claimed "full functionality" means its server can handle MT6835 — it does not publish a DA file or prove it works on a Motorola-signed MT6835 unit. No community report of Pandora successfully recovering a Moto MT6835 unit was found. This is worth watching but does not change the HOLD plan.

---

## 8. AOSP Academy hardware inventory — complete partition table

Source: [jim-wyatt.github.io/aosp-academy/device/hardware/](https://jim-wyatt.github.io/aosp-academy/device/hardware/)

Independently measured, identifier-stripped hardware inventory for XT2617V (Straight Talk, `-4-2`). Key additions vs what was already known:

- **Preloader:** lives on two UFS boot LUNs (`sda`, `sdb`, 4 MiB each) — physical hardware paths, not `sdc` partitions. This is why jimmielin called them "the riskiest write" — they're boot LUNs, not standard partitions.
- **`super` free space:** ~4 GB unallocated after all logical partitions. Enough for a second-slot GSI but `lpdump` should confirm before relying on it.
- **96 physical partitions** — full table available in the source, useful for any future partition mapping work.
- **No virtualization:** no `/dev/kvm`, no `com.android.virt` APEX — Android 16's built-in Linux Terminal cannot run on this device.
- **Display:** 120/90/60/30 Hz modes; SDR only (500 nits max); punch-hole cutout top-center.
- **Battery:** fuel gauge reports 5,130 mAh design capacity.
- **Camera:** 3 devices registered (HAL 2.6), 49 sensors.

---

## Summary — what actually changed from this sweep

| Topic | Before | Now |
|---|---|---|
| Recovery touch on `77600` | "ILITEK firmware present, touch unconfirmed" | Display panel module for ILI77600a is confirmed present; FocalTech driver bug (wrong `.ko`) is now explained; ILITEK **touch** module still unconfirmed |
| Why MIUI/HyperOS fail | "init_user0_failed / KeyMint incompatible" | Exact pstore trace documented; root cause is `vold encryptFstab` failing on custom-formatted `/data` |
| `fastboot -w` danger | "causes boot failure" | Exact pstore error confirmed: not a formatting failure, but vendor crypto path not running |
| Signed MT6835 DA | "none found" | Independently confirmed: Lenovo's own MT6835 DA (same hw_code) also fails with `DAA_SIG_VERIFY_FAILED (0x7024)` on Motorola units |
| Pandora Tool | Not checked | Claims MT6835 + Motorola DA support as of 2026-12-10; server-only, no public file |
| Preloader location | "UFS boot LUNs, riskiest write" | Confirmed: `sda`/`sdb` are 4 MiB boot LUNs separate from main `sdc` |
| OrangeFox 14.1/16.0 | "unknown" | Confirmed bootloop on this A16 vendor; also over `vendor_boot` size limit |
| Shade clock fix | Mentioned | Exact `adb settings` command documented |
| LTE no-service | "set mode to 9" | Full diagnostic commands + logcat filter documented |

**HOLD plan unchanged.** No new brick rescue route found.
