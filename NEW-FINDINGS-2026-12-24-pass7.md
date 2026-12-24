# New Findings — 2026-12-24 seventh pass (researcher bot sweep)

**Reviewed:** 2026-12-24 (seventh pass — hardware deep-dive + software ecosystem bots + community sweep)
**Sources:** Two Opus 5.6 researcher bots (hardware, software) + direct verification of all new repos.

---

## NEW REPOS DISCOVERED (not previously in knowledge base)

### 1. parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide ⭐ 68 stars

Source: `github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide` (created 2026-11-14)

**The highest-starred XT2617V-specific repo.** Exact phone documented:
- XT2617V, Part number `XT2617VSS1PP`, Box code `STMXT2617VSSPWP`
- Build `W1WEOS36.48-22-3-3-4-2`, April 2026 patch, kernel `5.15.180-android13-8`

Contents:
- `GUIDE.md` — step-by-step: activation skip → val-protocol unlock → Magisk root → carrier debloat
- `carrier-debloat-manifest.json` — **exact 22 packages** hidden on the tested build (machine-readable)
- `REDDIT_POST.md` — copyable intro for sharing (this is what drove 253 comments in r/StraightTalk)
- `VALIDATION.md` — what was tested vs unverified
- Guide kit ZIP with Magisk modules as release

**Exact kernel version documented:** `5.15.180-android13-8-00018-g9b2308ac0ad6-ab14563692`

---

### 2. armandodollia/g-power-play (created 2026-11-14)

Source: `github.com/armandodollia/g-power-play` (0 stars — new)

**No-root handheld gaming setup.** Specifically for XT2617V Wi-Fi-only use. Ships a companion Android app ("Handheld Tweaks") that re-applies settings after every OTA reset.

What it delivers (no root required):
- Activation wall bypass via Test DPC QR at first boot
- 65 carrier/ad/Google apps removed via Shizuku
- 120Hz forced always-on
- **Controller-triggered landscape mode** — plug in any USB or BT controller → phone locks to landscape including lock screen; disconnect → auto-rotate returns. Quick Settings tile to toggle manually.
- Apps draw over the camera cutout in landscape
- GameSir X5 Lite (USB-C) tested; registers as two input devices, one gamepad
- All settings persist across OTA updates via the companion app

---

### 3. antblu/patched-kernel-for-moto-g-power-2026 ⭐ 1 star (created 2026-11-18)

Source: `github.com/antblu/patched-kernel-for-moto-g-power-2026`

**Custom Android GKI kernel for vegas26** — first confirmed custom kernel for this device.

- Tested only on `W1WEOS36.48-22-3-3-4-2`, Android 16
- Removes hybrid cgroups; enables Linux namespaces
- Boots Android normally + runs **Debian 13 ARM64 alongside it**
- Debian autostart script: `python3 scripts/install-debian.py`
- Enter Debian shell: `adb shell -t "su -c '/system/bin/sh /data/adb/debian-shell --enter'"`
- GPS fix confirmed in kernel patches
- k3s cluster confirmed: **three phones running k3s** over Tailscale/Headscale (see `AGENTS.md`)
- Verizon debranding doc for XT2617V included

⚠️ Requires root (Magisk). Pre-built image is firmware-specific — do not flash on other builds.

---

### 4. dingyifei/gpower26-cluster-pub ⭐ 4 stars, 2 forks (created 2026-11-24)

Source: `github.com/dingyifei/gpower26-cluster-pub` (maintainer: Yifei Ding)

**Multi-phone cluster tooling.** Runs multiple XT2617V phones as a compute cluster, managed from Mac/Linux over ADB/fastboot.

**End State D ("locked-clean") — most notable config:**
- Bootloader stays **locked**, Android Verified Boot stays **green**
- Patched retail `lk` reports `carrier=retus` → skips TracFone activation and preloads without unlocking bootloader
- SIM-unlock modem optional
- Phone not rooted in daily use: temporary root (DFRoot + KernelSU) used only once during setup
- Charging capped at 80% via Moto Battery protection

**Firmware downgrade/upgrade documented:** a phone on `-4-3` or later can be brought down to `-4-2` and back up

**Dual-boot Debian:** SSH over USB and Wi-Fi verified on one phone

**Play Integrity:** `NO_INTEGRITY` on rooted build; Wallet fails. Relocked end-state D likely works (not confirmed)

**Scrubbed snapshot:** no firmware, no vendor files, no phone identifiers. Private working repo not shared.

---

### 5. Gavin-Guiii crDroid releases — ACTUAL BUILDS NOW EXIST

Source: `github.com/Gavin-Guiii/android_device_motorola_vegas26/releases`

**crDroid is no longer NO-GO for firmware `-4-7` owners.** Four releases published Dec 18-23, 2026:

| Release | Date | Key changes |
|---|---|---|
| `crDroid-13.2-gapps-20261218` | Dec 18 | First build, Android 17, MindTheGapps |
| `crDroid-13.2-gapps-20261219` | Dec 19 | FM radio (works without headphones), hide broken Reality display modes |
| `crDroid-13.2-gapps-20261222` | Dec 22 | Fix slow charging on PPS chargers, fix boot-to-Android when charging off |
| `crDroid-13.2-gapps-20261223-beta` | Dec 23 | Self-built vendor partition, AOSP BT audio HAL, LineageOS charging control |

⚠️ **Requires both slots on `W1WEOS36.48-22-3-3-4-7`.** Stock `-4-7` only flashes slot A — slot B must be manually flashed. Empty or mismatched slot B = **brick**. This is a hard prerequisite that rules out `-4-2` owners without upgrading firmware (which closes the LK exploit window).

**FM radio without headphones:** confirmed working in crDroid 20261219 build. Gavin-Guiii confirmed a built-in antenna separate from the headphone cable.

---

## HARDWARE FINDINGS (from bot sweep)

### Charging
- GSMArena lab: 27% at 15 min, 47% at 30 min, full in ~90 min
- Android Authority: ~70 min full
- Android Central: 1→50% in ~40 min, full in just under 2 hours
- **CONFIRMED: generic PD chargers fall short of 30W.** Motorola's own 33W+ TurboPower charger needed for advertised speed
- **Reported failure (u/Digitalpun, Nov 2026):** 3–5W on some chargers; ~18W on others with repeated disconnect cycles. No overheating
- crDroid 20261222 fixes slow charging with PPS chargers specifically
- Charging loop reports: Motorola acknowledged multiple reports of loops with older adapters/power banks (u/Intrepid-Eye-8575, Dec 22, 2026)

### Battery life (CONFLICTING)
| Source | Result |
|---|---|
| GSMArena | 13:20h active use |
| Tom's Guide | 18:22h cellular web surfing |
| CNET | "Nearly two days" |
| Android Central | "Just over one day, somewhat heavy use" |
| u/SaxophoneBaloney | 50% by lunchtime, light use |

### Display PWM
- **No PWM measurement found** for this specific model
- r/PWM_Sensitive u/WrathfulCactus (~Sep 2026): no strain after days at half brightness ✅
- r/PWM_Sensitive u/Argothaught (~Aug 2026): minor early eye strain; switched to 60Hz + natural color. The phone returned over headaches in that thread was the **2025 model** — different device
- Notebookcheck expects LCD to be flicker-free but hasn't measured it

### NFC on GSIs
- **CONFIRMED fixed:** NFC crashes every ~16 seconds on AOSP GSIs until `ro.vendor.nfc.setting` property is set. Fix in derpasticous/vegas26-gsi PR #2 (awadak3davra, Nov 20, 2026) and Deep865 doc 14
- **Tag reading verified** after fix
- **Google Pay on GSI/rooted:** no confirmed tap-to-pay report. Only success reports are on relocked/stock builds

### FM radio clarification
- **Stock:** wired headphones required as antenna; audio can play through speaker
- **crDroid (native ROM):** works without headphones — built-in antenna separate from headphone cable (Gavin-Guiii, Dec 19, 2026)

### GPS
- Confirmed working on GSI via DSU (aosp-academy) and native ROM (Gavin-Guiii commit Dec 22, 2026)
- antblu kernel includes GPS fix patch
- Lock times and accuracy vs stock: no comparison reports found

### Cases
- 2025 and 2026 cases sold as interchangeable: Motorola, onn Rugged, Poetic Revolution, DuraGlass tempered glass
- Poetic Revolution fits but has annoying port covers (u/Maiya_the_Bard, ~Feb 2026)
- Official Motorola protector cracked within 24 hours for one buyer; case lip too shallow

### Known defects
- Call static: 3× XT2617-1 units on Verizon, unresolved (u/SDTechGuy, ~May 2026) — unlocked retail variant
- Mobile data dropouts on AT&T (u/Zealousideal_Ad3860, Dec 8, 2026) — may be SIM-related
- Random restarts/shutdowns: reported in Amazon reviews
- Headphone jack longevity: one Amazon report of early failure

---

## SOFTWARE FINDINGS (from bot sweep)

### GCam
- **CONFIRMED (one operator, LOS GSI):** LMC 8.8 R2 (`com.camera.lmc88r2`) confirmed working. Beats Aperture: cleaner output, ISO ~1100 vs ~3200. Does not handle "take photo" intent from other apps
- Best XML config file for vegas26: **not yet documented**
- GCam on stock firmware: **no reports found**

### Widevine after root (CONFLICTING)
- DRM-info shows L1 on a shared-device report (October 2026 patch)
- GSI issue thread: logcat shows L1 and OEMCrypto Level1
- USCardForum (Nov 2026): "Motorola phones still report L1 after unlock but it no longer works"
- dingyifei runbook: listed as failing after unlock
- **Bottom line:** showing L1 is not proof. Actual HD playback test after root: **no reports found**

### Magisk modules confirmed working
| Module | Status |
|---|---|
| Magisk 31.1 | ✅ Confirmed on LOS 23.2 and Infinity-X 4.2 (Deep865, Nov 30) |
| 8 debloat/OTA-guard/WireGuard modules | ✅ Confirmed on rooted stock (jim-wyatt) |
| Play Integrity Fork v19 | ❌ Loads but Play Store stayed uncertified |
| LSPosed | ⚠️ Unconfirmed — Deep865 says it needs Zygisk |
| Zygisk + custom Xposed hook | ✅ Works — changes Network Lock display (antblu, Nov 19) |
| Shamiko, XPrivacyLua, Tensor/Pixel spoof, add-on Dolby | No reports found |

### Banking apps / Google Wallet
- **CONFIRMED (one user, relocked bootloader):** "Wallet and bank apps work" with basic + device integrity. No bank named (slickmitten369, Dec 16, 2026)
- **CONFIRMED (forum):** Wallet works on relocked retail-conversion route
- **CONFLICTING:** one forum user claims all 3 integrity levels pass (no method given); dingyifei rooted phone returned `NO_INTEGRITY`
- parsimo2010's guide explicitly did not test integrity bypass

### scrcpy
- **CONFIRMED:** aosp-academy uses scrcpy for `device mirror` command; passes 15/15 device test

### Emulation configs
- Vulkan vs OpenGL on Dimensity 6300 (from sibling devices): Vulkan marginally better for most titles; switch to OpenGL per game if graphics glitch
- Custom Mali-G57 driver v4.0.1 fixes freezes/reboots on some G57 phones — no vegas26 test

### Debian / Linux on the phone
- antblu custom kernel: Debian 13 runs alongside Android on -4-2 firmware (confirmed)
- dingyifei: dual-boot Debian with SSH over USB and Wi-Fi (confirmed on one phone)
- Termux proot Ubuntu: unconfirmed on this exact model; general Termux works

### k3s cluster (3 phones)
- **CONFIRMED:** antblu repo AGENTS.md documents three XT2617V phones running k3s over Tailscale/Headscale
- This is the most unusual documented use case for this hardware

---

## CORRECTIONS NEEDED IN REPO

| File | Location | Current text | Correct text |
|---|---|---|---|
| KNOWLEDGE-BASE.md | §1 battery | "15W wireless" | Delete — no wireless charging on this device |
| USE-CASES.md | §1 controllers | PS4/PS5 and Xbox "confirmed" | Downgrade to UNCONFIRMED; add GameSir X5 Lite as confirmed |
| USE-CASES.md | §3 FM radio | "FM radio: Built-in" | Add: stock requires wired headphones as antenna; crDroid works without |
| USE-CASES.md | §6 privacy | "Widevine L1 → drops to L3" | Change to: "reports L1; actual HD playback post-root disputed" |
| KNOWLEDGE-BASE.md | §20 community table | crDroid listed as NO-GO | Add Gavin-Guiii releases Dec 18-23; note -4-7 firmware required |
