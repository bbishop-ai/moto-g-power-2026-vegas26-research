# New Findings — 2026-12-24 fifth pass

**Reviewed:** 2026-12-24 (fifth comprehensive pass)
**Scope:** derpasticous VoLTE guide, jesussaves-dev AVB technique, mtkclient MT6835 fixes, GhostLock CVE detail, XDA Valhalla page 3, aryktech blankflash list, LineageOS microG IMS regression.

---

## 1. derpasticous/vegas26-gsi — 536-line complete guide, VoLTE confirmed working

Source: `github.com/derpasticous/vegas26-gsi` (README, 536 lines, 41.9 KB)

**This is the most comprehensive single-file guide for this device.** Verified end-to-end on a real XT2617V, 2026-11, covering:

- Bootloader unlock past the carrier OEM-unlock wall
- LineageOS 23.2 microG GSI (solves the reboot loop that kills most GSI attempts)
- SIM/network unlock via patched `md1img` (modem)
- **VoLTE calls working natively** — `com.mediatek.ims` ships with LineageOS; verified with a live QCI-1 voice bearer on AT&T
- Mobile data, SMS, and both rear cameras working
- Optional: centered display cutout, corrected UI density, Full-GApps variant with RCS

**Key clarification documented in the guide (important anti-confusion note):**

> val-protocol operates on `lk_a.img` (bootloader) only.
> vegas-freedom operates on `md1img.img` (modem) only.
> These are NOT interchangeable. A modem-unlock tool for a different codename (e.g. `kansas`) will not match vegas26.
> If `vegas-freedom check` does not print `CANDIDATE MATCH` against your stock `md1img`, it is the wrong tool or wrong firmware — stop.

**Guide was validated on `-4-3`** (June 2026 build). `-4-2` behavior should be identical (modem confirmed byte-identical).

---

## 2. jesussaves-dev/moto-g-power-2026-root — custom AVB key technique (new path)

Source: `github.com/jesussaves-dev/moto-g-power-2026-root` (3 stars, created 2026-11-13)

**Firmware tested:** `W1WEOS36.48-22-3-3-4-2`, April 2026 patch, `XT2617V`.

**The technique:** After bootloader unlock, install a custom AVB key into `avb_custom_key`. This moves the boot verification gate from Motorola's key to a key you control. After that, **any image you sign will boot** — including custom Magisk-patched `init_boot` images and GSIs — without needing `vbmeta --disable-verity` flags.

```
Val Protocol LK patch → fastboot oem unlock → install avb_custom_key
  → self-signed vbmeta → Magisk init_boot → (optional) GSI
```

**Key warning from the guide:**

> Replacing the AVB trust root is a **commitment**: afterwards your phone only boots images you sign. Stock firmware will not flash as-is. OTA updates become unusable. An OTA that partially applies can leave the device unbootable.

**Helper included:** `scripts/sign-image.sh` — wraps `avbtool` for signing.

**This technique is distinct from the standard path** (which uses `vbmeta --disable-verity` and doesn't install a custom key). The custom AVB key approach is more robust for long-term GSI management but adds the commitment noted above.

---

## 3. XDA Valhalla thread page 3 — `-4-9` exploit failure confirmed by name

Source: `xdaforums.com/t/4797906/page-3`, post by hexorbd, Nov 13, 2026

**hexorbd** (XT2617V owner) posted:

> "I'm trying to unlock a Straight Talk/TracFone Moto G Power 2026 (XT2617V) using Val Protocol. My device details:
> - Android 16, **August 1, 2026 security patch**
> - Build: **W1WEOS36.48-22-3-3-4-9**"

This is the first **named, specific, on-thread** confirmation that the Val Protocol exploit fails on `-4-9` (August 2026 patch). Prior to this we had only an anonymous post #22 reference. hexorbd explicitly names their XT2617V and the exact build.

**Other notable posts on page 3:**
- Moto G54 Power 5G (XT2343-6): Valhalla confirmed working
- Moto Edge 40 (Dimensity 8020): FRP unlock confirmed (not bootloader — Moto offers official BL unlock)
- Moto G Power 5G 2024: BL confirmed unlocked via Valhalla

---

## 4. mtkclient PR #487 — MT6835 uart base address fixed

Source: `github.com/bkerler/mtkclient/pull/487`, opened 2026-12-02 by rbrok

**Fix:** `MT6835V/ZA` (hw_code `0x1209`) uart base changed from `0x11002000` → `0x11001000`.

**Source:** Backed by official MediaTek BSP headers, stock OEM firmware DTBs/Preloaders, and official MediaTek Genio `libbase.a` disassembly.

**Practical impact:** An incorrect uart base address doesn't prevent mtkclient from connecting in BROM mode, but it can cause silent failure in BROM operations that use the uart interface (logging, some handshake sequences). This fix improves reliability of any BROM-level operation on MT6835 — relevant if mtkclient ever gains a usable DA for this device.

**Status of PR #487:** Submitted 2026-12-02. Not yet merged as of this sweep.

Also noted: **PR #493** — "reliable reboot-to-system on mtk reset (clear WDT_MODE IRQ before reboot)" by deyvs02. Addresses a separate issue where mtkclient leaves the device unable to reboot cleanly after a session. Also unmerged.

---

## 5. GhostLock (CVE-2026-43499) — full CVE detail

Source: `mallory.ai/vulnerabilities/CVE-2026-43499`

- **Type:** Linux kernel local privilege escalation
- **CWE:** CWE-416 (Use After Free)
- **CVSS:** 7.8 High (v3.1)
- **Published:** May 21, 2026
- **11 exploitation records in the wild**

**Root cause:** `remove_waiter()` in rtmutex/priority-inheritance futex handling incorrectly used `current` instead of `waiter::task` during proxy-lock rollback from `rt_mutex_start_proxy_lock()`. The waiter task is not necessarily `current` in this context. Result: dangling `pi_blocked_on` pointer + use-after-free in kernel synchronization state.

**Real-world Android usage:** Confirmed used to obtain temporary root access until reboot on Android. The Samsung S25 Ultra (SM-S938N, build S938NKSUACZF1) is the documented exploitation target in the wild.

**Relevance to vegas26:** The GhostLock-Nevada repo (crabcakes97) is a port of this CVE to the Moto G Play 2026. It achieves KASLR bypass and `mm_struct` leak but fails at the final CFI step. CFI blocks the `misc_fops` function-pointer hijack. If a CFI bypass for the specific kernel version on this device is found, this becomes a no-preauth temporary root path (no LK exploit needed).

**Security patch context:** June 2026 patch (which the crabcakes97 Nevada port targets) may have CFI changes that block it. Your `-4-2` device is on **April 2026 patch** — potentially a different CFI configuration. Untested.

---

## 6. aryktech.net blankflash list — XT2617V NOT listed; MediaTek section absent

Source: `web.aryktech.net/2025/08/motorola-blankflash-files.html`

**Finding:** The aryktech blankflash list covers **Qualcomm-based** Motorola devices (EDL / QDLoader 9008 interface). The page explicitly describes blankflash as a Qualcomm EDL process. The 36-device list contains no MT6835 or MediaTek devices. `XT2617V` is **not listed**.

The page does mention: "Similarly, Mediatek-powered Motorola devices also utilize blankflash to exit BROM mode and restore functional bootloader or fastboot partitions" — confirming the concept exists for MT6835, but no files are hosted or linked for it.

**Conclusion:** No public MT6835/XT2617V blankflash file is available through aryktech. The only confirmed holder remains Significant-Noise530 (private, XDA DM only).

---

## 7. Deep865 release 2026-11-30 — microG works on Infinity-X (no build needed)

Source: `Deep865/.../releases/tag/2026-11-30`

> "Worth recording because it removes a whole project: nobody needs to build a microG flavour of Infinity-X for this device."

**What this means:** Infinity-X 4.2/4.3 Vanilla + microG (sideloaded via microG installer) works. You do NOT need a dedicated Infinity-X microG build (which doesn't exist for this device anyway). Use Vanilla variant and install microG post-boot.

Also confirmed in this release: `scripts/postinstall-gsi.sh` — a one-command script that applies all three mandatory post-install settings (network mode, etc.) automatically over ADB.

---

## 8. LineageOS microG VoLTE regression — Dec 7/8 2026 builds break calls

Source: SourceForge LineageOS 4 microG discussion thread (cappster, 2026-12-08, updated 4 days ago)

**Critical finding for LOS 23.2 microG users:**

| Build date | Phone calls | SMS |
|---|---|---|
| 2026-11-18 | ✅ Working | ✅ Working |
| 2026-11-04 | ❌ Broken | ✅ Working |
| 2026-12-07 | ❌ Cannot receive or make calls | ✅ Works with delays |
| 2026-12-08 | ❌ Same | Intermittent |

**Root cause reported:** The IMS APK update mechanism is broken. `com.mediatek.ims` v13 is bundled in the system image. When you go to Settings → TrebleDroid → IMS Features → "Install IMS APK for MediaTek R+ vendor", the APK downloads but returns "app not installed" — the update fails silently and v13 remains.

**Workaround:** Stay on the **2026-11-18 LOS 23.2 microG build** if VoLTE calls matter to you. Do NOT update to Dec 7 or Dec 8 builds until this is confirmed fixed.

**Your current phone:** Running LOS 23.2 GAPPS GSI (not microG). GAPPS variant has a different IMS path and may not share this regression. Flagged here as a warning for anyone switching to microG.
