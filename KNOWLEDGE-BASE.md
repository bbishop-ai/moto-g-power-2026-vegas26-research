# Compiled Knowledge Base — Moto G Power 2026 / XT2617V / vegas26

**Compiled:** 2026-12-23 by Jarvis  
**Scope:** Everything known about this device — hardware, firmware, rooting, recovery, ROMs, radio, kernel, repair, and community ecosystem.  
**Sources:** XDA forums, GitHub repositories (28 found, top ones read in full), Reddit, GSMArena lab tests, teardown coverage, kernel source, official Motorola documentation, Hovatek repair forums, aosp-academy project, parsimo2010 and Deep865 guides.

---

## 1. Device identity

| Property | Value |
|---|---|
| Model | XT2617V |
| Part number | XT2617VSS1PP |
| Box SKU | STMXT2617VSSPWP |
| Codename | `vegas26` |
| Product (bootloader) | `vegas XT2617V 128 GB PVT` |
| SoC | MediaTek Dimensity 6100+ (MT6835), arm64 |
| Android | 16 (SDK 36) |
| Kernel | `5.15.180-android13-8-00018-g9b2308ac0ad6-ab14563692` (stock -4-2) |
| Firmware (tested/safe) | `W1WEOS36.48-22-3-3-4-2`, security patch 2026-04-01 |
| CID | 0x0033 |
| Slots | Virtual A/B, GKI `init_boot` 8 MiB, dynamic partitions |
| Preloader | UFS boot LUNs `sda` and `sdb`, 4 MiB each — NOT a standard `sdc` partition |
| Storage | 128 GB UFS |
| RAM | 8 GB |
| Display | 6.8" IPS LCD, 1080×2388, 387 ppi, 120/90/60/30 Hz, punch-hole top-center (confirmed by Motorola official specs and GSMArena review; HDR absent, peak auto 940 nits) |
| Battery | 5,200 mAh design capacity (fuel gauge: 5,130 mAh measured), 30W wired only — **no wireless charging** |
| NFC | Yes (vendor HAL requires init script fix — see §8) |
| 5G | SA/NSA |
| eSIM | Yes (MediaTek MIPC, requires OpenEUICC fork — see §13) |
| IP rating | IP68 and IP69 |
| Military std | MIL-STD-810H |
| Repairability | 5/10 (PBKreviews) — battery adhesive heavy, screen cable under battery |
| Cameras | 50 MP main (OIS) + 8 MP ultrawide/macro; third opening is a flicker sensor |

---

## 2. Firmware versions — unlock/root/ROM compatibility

| Build | Val unlock | Modem patch (`vegas-freedom`) | Custom ROM/GSI | Notes |
|---|---|---|---|---|
| `-4-2` (`W1WEOS36.48-22-3-3-4-2`) | ✅ confirmed | ✅ confirmed (verified live) | LOS 23.2, Infinity-X 4.2, Android 17 GSI | Safest window; never updated = best position |
| `-4-3` | ✅ confirmed | ⚠️ check your own hash | LOS 23.2, PixelOS 17 | Reported byte-identical to `-4-2` modem, but verify your own image hash before assuming — one confirmed XT2617V `-4-3` unit had a different modem hash. Fergatronanator A/B drill verified |
| `-4-7` | ✅ reportedly | ❓ unknown | LOS 24.0 device tree (Gavin-Guiii) | 20 slot-B partitions empty; LOS 24 base firmware |
| `-4-9` | ❌ **exploit patched** | ❌ **patched** | unknown | LK brick incident at XDA 4809158 post #22; LSPrivilege exploit also fails |
| `-4-9-2` | ❌ | ❌ | unknown | Verizon prepay sub-revision (`vzwpre`, `VZW_EXT_RSU`); HalabTech only; not for XT2617V Straight Talk |

**Rule:** Platform Tools **37.0.1 or 35.0.0** only. `37.0.3` is confirmed broken (stalls on flash). Never use `37.0.2` or newer.

---

## 3. Rooting / bootloader unlock — the proven path

**All tools pinned to exact versions used in confirmed sessions:**

| Tool | Version | Source |
|---|---|---|
| ADB/Fastboot | Platform Tools 37.0.1-15733141 | developer.android.com |
| Val Protocol | Commit `dc7f41f9b1a32da1a78ef327bb62d2bef17d7bd0` | github.com/Maikyxd/val-protocol |
| DFRoot | 4.7 | github.com/diabl0w/DFRoot/releases/tag/v4.7 |
| KernelSU manager | 3.3.1 (code 32680) | github.com/tiann/KernelSU/releases/tag/v3.3.1 |
| Magisk | 31.1 | github.com/topjohnwu/Magisk/releases/tag/v31.1 |
| Motorola Windows USB driver | Official 64-bit | en-us.support.motorola.com |

**Overview of four stages:**

1. **Wi-Fi activation bypass** — tap blank spot 6× at Welcome → Google Test DPC QR → "Use for work only" → Wi-Fi off immediately (staged OTA downloads despite declining Smart updates). Remove Test DPC device ownership via its ADB service (`adb shell dumpsys activity service com.afwsamples.testdpc/.DeviceAdminService clear-device-owner`), then uninstall.
2. **Temporary root** — DFRoot 4.7 + KernelSU 3.3.1. Grant Shell superuser. Keep auto-start, auto soft-reboot, and KSU modules all off.
3. **Bootloader unlock** — back up all partitions (requires root from step 2); if an OTA is already staged, cancel it with `service call android.os.UpdateEngine 7` (transaction 7 = `cancel` in current AOSP `IUpdateEngine.aidl`; transaction 6 = `resume` — do not confuse them); run Val Protocol on your own `lk_a` with your own serial; flash patched LK; reboot to bootloader; send unlock command; approve wipe.
4. **Persistent root** — after unlock wipe, repeat setup/temp-root; patch `init_boot_a` with Magisk; write via `dd` from rooted Android (**not** fastboot — see §5); verify readback hash; reboot.

**Grant Shell in Magisk's Superuser tab, not KernelSU's.** After step 4, remove DFRoot and KernelSU.

---

## 4. Firmware backup — what to save and keep private

Before any write: back up all partition images. Keep these **private** — they contain device-specific calibration:

```sh
# Critical — never share: nvram, nvdata, persist, seccfg, preloader
# Never restore another device's copies of these
```

Never restore another phone's `nvram`, `nvdata`, `persist`, `seccfg`, or preloader images.

---

## 5. Critical fastboot limitations on this device

| Operation | Result | Workaround |
|---|---|---|
| `fastboot flash init_boot` | **Rejected — Preflash validation failed** | `dd` from rooted Android |
| `fastboot flash super` in fastbootd | **Fails — "No such file or directory"** | Use bootloader (non-userspace) mode |
| `fastboot flash super` in bootloader mode | ✅ Works — takes ~4.5 min for 11.5 GB | — |
| `fastboot -w` to format `/data` | **Breaks encryption** (pstore: `enablefilecrypto_failed`) | Use stock recovery factory reset |
| `fastboot reboot recovery` | **Boots Android, not recovery** | Enter recovery via bootloader menu: Vol Down → Recovery → Power |
| Fastbootd Windows USB (VID_18D1&PID_4EE0) | `CM_PROB_FAILED_INSTALL` | Zadig → WinUSB bind to `PID_D001`; cable replug after each mode change |
| `fastboot boot <recovery.img>` | **Not supported** (Motorola removed the command) | Flash to `vendor_boot_a` |

**The `enablefilecrypto_failed` root cause (exact pstore trace):**
```
init: Calling: /system/bin/vdc cryptfs encryptFstab /dev/block/by-name/userdata /data false f2fs false 0
vdc: Command: cryptfs encryptFstab ... Failed: Status(-8, EX_SERVICE_SPECIFIC): '0: '
init: Exec service failed, status 25: Rebooting into recovery, reason: enablefilecrypto_failed
```
Cause: `fastboot -w` and CLI `mkfs` skip the vendor crypto setup path. Always use **stock recovery factory reset** for `/data`.

---

## 6. Recovery — what works, what doesn't

**Three working recoveries** (all 12.1-based `vendor_boot` images):

| Recovery | Build | SHA-256 (first 8) | Self-test |
|---|---|---|---|
| OrangeFox R12.0 | 12.1 core `8cd9df2b4` | `873b5614…` | 17/17 ✅ |
| TWRP 3.7.1-12 | 12.1 | `0a241558…` | 17/17 ✅ |
| PBRP 4.x | 12.1 | `c899f61e…` | 17/17 ✅ |
| OrangeFox 14.1 | 14.1 | — | ❌ **bootloop** |
| OrangeFox 16.0 | 16.0 | — | ❌ **bootloop + over vendor_boot size limit** |

**Source:** [Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source)

**What the self-test covers:** `ro.product.device=vegas26`, FBE decrypt, sdcard r/w, gatekeeper, **FocalTech FT8725 touch** (`ft8725` productinfo), 4 input event nodes, 6 DSI panel modules, AW862x haptics, /metadata, MTP/ADB, backup dirs, kernel/slot/SELinux.

**FocalTech driver bug (critical):** Earlier recovery ramdisks bundled `focaltech_0flash_mmi_v3.ko` (412,600 bytes, wrong variant — fails `ENODEV`). The fix uses the phone's own stock module from `vendor_dlkm` (234,560 bytes). Published Deep865 builds include the fix.

**Known restore limitation:** Restore crashes at `product_image` in OrangeFox/TWRP on this device family (XDA 4799348 post #84). Full restore requires the fastboot super flash path (§5).

---

## 7. Touch panel variants — IMPORTANT for recovery

**Identify your panel:**
```sh
adb shell su -c 'cat /sys/class/touchscreen/primary/productinfo'
```

| Output | Controller | Recovery touch status |
|---|---|---|
| `ft8725` | FocalTech FT8725 | ✅ Verified in self-test |
| `77600` | ILITEK ILI77600A | ⚠️ ILITEK display modules present in tree; **touch not confirmed** |

The ILITEK `ili77600a` driver exists in the mainline Linux `ilitek_ts_i2c.c` (Android 16 kernel common). Whether the vendor module for touch (not display) is built into the recovery ramdisk is **unconfirmed**. A live recovery boot on a `77600` unit is needed to verify.

**DSI panel modules shipped in Deep865 recovery tree:** includes `dsi-panel-mot-vdo-tm-ili77600a-1080-2388-*` (ILITEK display) — meaning the **display** works, touch driver status is separate.

---

## 8. Post-GSI install — mandatory fixes (every ROM, every install)

```sh
# 1. Network mode: default is WCDMA/3G (mode 0), US 3G is shut down — set to LTE
adb shell settings put global preferred_network_mode 9
# Verify: filteredRaf in logcat -b radio should show LTE
adb shell logcat -b radio -d | grep setAllowedNetworkTypes

# 2. Display shade clock fix: 68px status bar clips clock at top of notification shade
adb shell settings put system statusbar_extra_padding_top 8

# 3. Avoid cutout emulation: DO NOT use com.android.internal.display.cutout.emulation.hole
# (creates grey band across top of launcher)
```

Survives reboots; cleared by factory reset — reapply after every wipe.

**parsimo2010's `postinstall-gsi.sh`** automates all three: [github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide)

---

## 9. NFC fix

NFC HAL requires `persist.vendor.nfc.config_file_name` to be set. AOSP GSIs don't set it, so the HAL never starts. Fix via Magisk module `nfc-hal-fix.zip` (Deep865 guide kit) — sets the property in `post-fs-data.sh`. Works after reboot.

---

## 10. Carrier / OTA blocking — Magisk modules (XT2617V / Straight Talk)

**Module 1: Motorola Software Update blocker** — hides `com.motorola.ccc`. Does NOT block Google Play system updates.

**Module 2: Carrier app hider** (22 packages) — `com.verizon.*`, `com.vzw.*`, `com.motorola.omadm`, `com.motorola.paks`, `com.motorola.tracfone.*`, `ccc.ota`. Disables device-lock controller. Original files not deleted — reversible.

⚠️ **Play system updates are NOT blocked.** These are not ordinary app updates and can silently replace boot components.

---

## 11. OTA survival (reference — not tested on XT2617V)

`bderkhan/moto-g-play-2026-root-ota` documents an OTA-survival setup for the sibling Nevada (XT2615V, same MT6835). Key mechanic: `UpdateEngine.verifyPayloadMetadata` hashes **the live slot** before allowing an OTA download — it checks full-partition hashes for `boot_a dtbo_a init_boot_a vendor_boot_a` plus per-op source hashes for `md1img_a` and `lk_a`. To survive: temporarily `dd` stock copies of `init_boot`/`md1img`/`lk` back for the ~10-minute verify+apply window, then let the OTA keeper re-patch slot B, reboot. **Not validated on XT2617V; architecture reference only.**

---

## 12. GSI ecosystem — what boots

| ROM | Android base | Status | Notes |
|---|---|---|---|
| **LineageOS 23.2 microG** | 16 | ✅ verified | Default; most-tested; degoogled |
| **Infinity-X 4.2** | 17 | ✅ verified 2026-11-30 | microG works without custom build; 41/41 health check pass |
| **Google AOSP Android 17 GSI** (via DSU) | 17 | ✅ via aosp-academy | CP4A.261205.010; boots in 36 s; Wi-Fi/BT/NFC/GPS/fingerprint work; 2/3 cameras |
| Voltage, AOSP 16, SuperiorOS | 16 | 🔵 same family, expected | Not yet tested on this unit |
| HyperOS 3 / ColorOS 16 / Realme UI | 16/16/15 | ❌ confirmed broken | `init_user0_failed` — MIUI vold vs vendor KeyMint |

**Update Dec 2026:** Gavin-Guiii published actual crDroid 17.0 builds (Dec 18-23, 2026) — 4 releases including GApps, FM radio without headphones (Dec 19), PPS charging fix (Dec 22), and a self-built vendor partition (Dec 23 beta). **Requires both A and B slots on `-4-7` firmware** — stock `-4-7` only flashes slot A, slot B must be manually flashed or brick occurs. This rules out `-4-2` users (upgrading to `-4-7` closes the LK exploit window permanently).

**No named device-specific ROMs exist:** crDroid (builds exist — `-4-7` required), PixelOS, Paranoid Android, Evolution X, CalyxOS, GrapheneOS — none have official device trees for vegas26. Build-from-source trees exist (jimmielin LOS 23.2, Gavin-Guiii LOS 24.0 / crDroid) but are unofficial.

---

## 13. DSU path — lowest-risk GSI test method

[aosp-academy by jim-wyatt](https://jim-wyatt.github.io/aosp-academy/) targets this exact unit (`-4-2`, verified). **Boots a GSI from `/data` without flashing anything.**

```sh
# Requires: persistent root (Magisk), adb, ~9 GB free in /data
aosp-academy gsi download --accept-google-gsi-terms   # ~1 GB, SHA-256 verified
aosp-academy gsi install                              # up to 30 min
aosp-academy gsi boot --single-boot                   # ⚠️ ALWAYS use --single-boot first
# If --single-boot works and you want it persistent:
aosp-academy gsi boot                                 # persistent; first boot ~5 min
aosp-academy gsi stock                                # returns to stock system
```

⚠️ **Use `--single-boot` for your first test.** If a persistent DSU image fails to boot, the documented recovery path is `gsi stock` + reboot — but this requires the system to boot far enough to run ADB. There is no tested out-of-band recovery if ADB is unreachable. `--single-boot` auto-reverts on the next reboot, so a failed first boot costs nothing.

---

## 14. Slot-B safety rules

1. **Slot B may be empty** after a stock slot-A flash — 20 of 20 `_b` partitions empty on a confirmed XT2617V (Gavin-Guiii LOS 24 README, 2026-12-23). Never assume slot B is populated.
2. **Parity preparation required before any slot-B work:** copy all firmware images from live good slot to slot B using a `copy-firmware-to-other-slot.sh`-style script. Confirm vbmeta rollback index matches on both slots.
3. **Stale backups are dangerous:** fergatronanator's handoff documents a real incident — flashing `-4-2` backup images onto a `-4-3` unit caused slot A to fail (Preflash validation failed). Always copy from the **live** slot, not offline backups.
4. **A/B drill confirmed on a real XT2617V** (fergatronanator, 2026-11-18): parity-prepped slot B booted stock `-4-3` with Magisk + Wi-Fi; `--set-active=b` and `--set-active=a` both worked. Recovery from the stale-image incident used live slot-B copies without BROM tools.

---

## 15. Carrier / modem unlock

- **`andrewwm/vegas-freedom`** (36 stars) — SIM unlock scripts for `md1img` and LK. Confirmed compatible with `-4-2`; `-4-3` modem is reported byte-identical (no `--experimental-relocate` needed) but verify your own hash. AT&T LTE data confirmed post-unlock. XT2617V single nano-SIM + eSIM.

**`kansas-modem-unlock` (Articfox291) refused XT2617V** (issue #2, Nov 2026) — the tool fingerprints specific Kansas builds only and explicitly refuses non-matching SKUs as an anti-brick measure. `crabcakes97` commented "wrong" on a manual hex-edit attempt — suggesting the approach proposed in that issue was incorrect.

---

## 16. Radio / VoLTE / Wi-Fi calling

- **VoLTE confirmed on AT&T** (live QCI-1 voice bearer) on exact device — derpasticous/vegas26-gsi guide, LOS 23.2 microG.
- `com.mediatek.ims` ships with the microG GSI.
- ⚠️ **LOS 23.2 microG Dec 7/8 2026 builds break VoLTE calls** — IMS APK update fails silently; stay on 2026-11-18 build if calls matter. GAPPS variant unaffected.
- **Post-install**: set `preferred_network_mode=9` after every fresh install/reset (default is WCDMA/3G which shows as "Out of Service" — not a broken modem). Note: the global `preferred_network_mode` value alone is not a reliable indicator — a device can read `0,0` there while LTE is still allowed and working. Use the diagnostic commands below to verify.
- **IMS/RCS path:** Phh/Treble IMS install, APN config, toggle sequence documented in derpasticous guide Part 6. Verify with an actual call.
- Wi-Fi calling: "should work, hasn't been tested in depth" (Gavin-Guiii, Dec 2026).

**Diagnostic commands:**
```sh
adb shell settings get global preferred_network_mode  # should be 9
adb shell logcat -b radio -d | grep setAllowedNetworkTypes
# filteredRaf should include LTE; if only GPRS|UMTS|GSM → mode is wrong
```

---

## 17. eSIM

[XP1/vegas26-openeuicc](https://github.com/XP1/vegas26-openeuicc) — fork of OpenEUICC for MediaTek MIPC/MT6835 eSIM compatibility on AOSP/LineageOS GSIs. Stars: 0, updated 2026-12-16.

---

## 18. Kernel

- **Stock:** `5.15.180-android13-8-00018-g9b2308ac0ad6-ab14563692` (build `-4-2`)
- **Post-OTA/later:** `5.15.189-android13-8-00034-g07e392586056-ab15935128` (build `-4-9`) — this kernel includes two rtmutex backports that break the LSPrivilege `multicast_waiter` exploit (W1 writes never execute; device stays stable). See [LSPrivilege issue #968](https://github.com/LSPosed/LSPrivilege/issues/968).
- **Mainline bring-up:** TheRealMatthew4/mt6835-mainline (Linux 6.19 kernel tree for MT6835/vegas, updated 2026-12-23, stars: 0) — research/bring-up only, not an Android install path.

---

## 19. Brick recovery — the full picture

**No proven free public recovery path exists for this device.**

| Method | Status | Notes |
|---|---|---|
| Fastboot from slot B | ✅ if parity was prepared | Fallback only if slot A fails; tested on real unit |
| OrangeFox/TWRP restore | ⚠️ partial | Crashes at `product_image`; super flash path works in bootloader mode |
| `mtkbootcmd.py FASTBOOT` | 🔵 unverified | Script sends ASCII command to preloader; does not bypass BROM or DAA |
| Pandora Tool Ultra 10.4.0 | 🔵 unverified | Claims MT6835 + Motorola DA; server-only paid tool; no community brick-rescue report |
| mtkclient BROM | ❌ DAA blocks | Recognizes MT6835 (hw_code 0x1209) but no Motorola-signed DA; OPPO and Lenovo same-SoC DAs both fail `DAA_SIG_VERIFY_FAILED (0x7024)` |
| SP Flash Tool | ❌ no signed DA | Same root issue as mtkclient |
| `u/Significant-Noise530` blankflash claim | 🔵 unverified | Single Reddit comment; credible MT6835 sibling (Nevada TWRP) author; no published files |
| aryktech.net blankflash | ❌ **XT2617V not listed** | Only 2024 and earlier Motorola devices in their catalog |
| Pandora/EFT/Infinity Box | 🔵 server tools | Server-authenticated; no public file; no public brick rescue case reported |

**Preloader is on UFS boot LUNs `sda` and `sdb` (4 MiB each)** — not a standard `sdc` partition. This is why jimmielin called it "the riskiest write" — it is boot LUNs, not standard partitions. No confirmed free recovery from a failed preloader write exists.

---

## 20. Community ecosystem

| Repo / Author | Focus | Stars |
|---|---|---|
| [parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide) | Exact XT2617V -4-2 step-by-step (Wi-Fi, root, carrier block) | 69 |
| [Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide) | Full unlock/degoogle/GSI/recovery kit with 3 recoveries | 4 |
| [Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source) | Recovery tree (OrangeFox, TWRP, PBRP) | 2 |
| [andrewwm/vegas-freedom](https://github.com/andrewwm/vegas-freedom) | SIM/modem unlock scripts | 36 |
| [derpasticous/vegas26-gsi](https://github.com/derpasticous/vegas26-gsi) | GSI guide with VoLTE docs | 8 |
| [fergatronanator/vegas26-lineageos-handoff](https://github.com/fergatronanator/vegas26-lineageos-handoff) | Real A/B drill + LOS 23.2 production log | 5 |
| [jesussaves-dev/moto-g-power-2026-root](https://github.com/jesussaves-dev/moto-g-power-2026-root) | Val Protocol + GSI intro | 3 |
| [Gavin-Guiii/android_device_motorola_vegas26](https://github.com/Gavin-Guiii/android_device_motorola_vegas26) | LOS 24 device tree (-4-7 base) | 1 |
| [jnsi3rra/pixelos-vegas26](https://github.com/jnsi3rra/pixelos-vegas26) | PixelOS 17 build config | 0 |
| [jimmielin/android_device_motorola_vegas26](https://github.com/jimmielin/android_device_motorola_vegas26) | LOS 23.2 device tree (base for most builds) | — |
| [jim-wyatt/aosp-academy](https://github.com/jim-wyatt/aosp-academy) | DSU-based AOSP Android 17; complete preparation walkthrough | — |
| [crabcakes97/moto_G_Play_2026_TWRP](https://github.com/crabcakes97/moto_G_Play_2026_TWRP) | TWRP for moto G Play/Power 2026 family (MT6835) | — |
| [crabcakes97/Valhalla](https://github.com/crabcakes97/Valhalla) | GUI bootloader unlock tool — auto-downloads val-protocol; FRP erase mode; Power 2026 BL confirmed | 52 |
| [crabcakes97/GhostLock-Nevada](https://github.com/crabcakes97/GhostLock-Nevada) | CVE-2026-43499 kernel exploit port for Nevada (XT2615-1); 90% complete; CFI bypass unsolved | 5 |
| [derpasticous/vegas26-gsi](https://github.com/derpasticous/vegas26-gsi) | 536-line complete guide: unlock→LOS23.2 microG→modem unlock→VoLTE confirmed on AT&T | — |
| [parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide) | Highest-starred XT2617V guide (68★): activation skip → val-protocol → Magisk → 22-package debloat manifest; drove the 253-comment r/StraightTalk thread | 68 |
| [armandodollia/g-power-play](https://github.com/armandodollia/g-power-play) | No-root handheld setup: activation bypass, 65-app Shizuku debloat, 120Hz forced, controller-triggered landscape; companion app survives OTAs | 0 |
| [antblu/patched-kernel-for-moto-g-power-2026](https://github.com/antblu/patched-kernel-for-moto-g-power-2026) | First custom kernel for vegas26: Linux namespaces, Debian 13 ARM64 alongside Android, GPS fix, k3s cluster verified | 1 |
| [dingyifei/gpower26-cluster-pub](https://github.com/dingyifei/gpower26-cluster-pub) | Multi-phone cluster tooling; "locked-clean" state keeps BL locked + AVB green; dual-boot Debian SSH verified; downgrade/upgrade path documented | 4 |
| [XP1/vegas26-openeuicc](https://github.com/XP1/vegas26-openeuicc) | OpenEUICC fork fixing MT6835 MIPC eSIM on AOSP/LOS GSIs (`isEs10=true` via `EuiccCardManager`); created 2026-12-16 | 0 |
| [crabcakes97/val-protocol](https://github.com/crabcakes97/val-protocol) | Val Protocol fork (broader device list) | — |
| [bderkhan/moto-g-play-2026-root-ota](https://github.com/bderkhan/moto-g-play-2026-root-ota) | OTA survival + wireless debug on Nevada sibling | 0 |
| [TheRealMatthew4/mt6835-mainline](https://github.com/TheRealMatthew4/mt6835-mainline) | Linux 6.19 mainline bring-up for MT6835 | 0 |
| [XP1/vegas26-openeuicc](https://github.com/XP1/vegas26-openeuicc) | eSIM (OpenEUICC for MT6835 MIPC) | 0 |

**Key YouTube:** ETA Prime published $30 Straight Talk Moto G Power 2026 video (`gJu6Nb0IJFE`, Nov 12, 2026, 12:43) — the original video that sparked parsimo2010's guide.

---

## 21. Hardware / teardown notes

- Battery is behind heavy adhesive with no pull tabs — PBKreviews repairability score: **5/10**
- Screen cable runs **under the battery** — screen repair requires battery removal first
- Power/volume ribbon cables are under the screen — accessing them risks battery and screen damage
- Battery: 5,200 mAh rated, 19.95 Wh, ≥80% capacity after 1,000 cycles per Motorola spec
- Display: IPS LCD — 497 nits manual, 940 nits auto, 856 nits HBM (GSMArena lab, Jan 2026)
- **No virtualization support** — no `/dev/kvm`, no `com.android.virt` APEX; Android 16 built-in Linux Terminal cannot run

---

## 22. Known gaps / open questions

| Gap | Notes |
|---|---|
| ILITEK `77600` recovery touch | Requires live recovery boot to confirm — Gate 3, spare hardware |
| `product_image` restore crash | Root cause unknown; full restore requires fastboot super flash path |
| Signed MT6835 DA | No public source found; Lenovo's same-SoC DA also fails on Motorola units |
| `u/Significant-Noise530` blankflash | Single Reddit claim; no public files; worth pursuing via XDA DM |
| Physical SIM / VoLTE validation | Not validated with a physical SIM on this exact unit — calls and SMS need testing |
| Slot B on this exact unit | Not populated or tested — 20 empty partitions is confirmed on another unit |
| OTA survival on XT2617V | bderkhan's Nevada recipe is a reference; not ported/validated for this model |
| Play integrity / banking apps | Device integrity achievable (Wallet/most apps); **strong integrity not achievable** on any unlocked MT6835 — hardware attestation ceiling, not a vegas26-specific issue |
