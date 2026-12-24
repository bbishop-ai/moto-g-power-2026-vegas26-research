# New Findings — 2026-12-24 fourth pass

**Reviewed:** 2026-12-24 (fourth comprehensive pass)
**Scope:** GhostLock exploit, Valhalla tool, Significant-Noise530 latest statement, Deep865 docs 06+14, aosp-academy walkthrough/modules, official Motorola preloaded apps list, Android 17 QPR2 GSI release status.

---

## 1. GhostLock-Nevada (CVE-2026-43499) — kernel exploit, 90% complete on sibling

Source: `github.com/crabcakes97/GhostLock-Nevada` (5 stars, 3 forks, Apache 2.0, created 2026-08-08)

**What it is:** A port of the GhostLock kernel exploit (CVE-2026-43499) to the Moto G Play 2026 (XT2615-1, TracFone/Verizon variant). Built on `BuSung-dev/Root-My-Galaxy-Payloads` exploit framework + `No-22-Github/UnPlus` template.

**Current status (as of repo):**

| Step | Status |
|---|---|
| `boot.img` extraction | ✅ |
| Symbol extraction (159,345 symbols) | ✅ |
| KASLR detection (`base=0xffffffc008000000`) | ✅ |
| `mm_struct` leak | ✅ |
| `tracefs` check bypass | ✅ |
| Final CFI bypass + privilege escalation | ❌ |

**Failure reason:**
```
[-] cfi misc_fops mismatch
[+] pipe physrw pid=... done=0 root=0 uid=4294967295->4294967295
```
Both `pselect` and `pipe` routes hit the same CFI wall (kernel Control Flow Integrity blocks function-pointer hijacking). The repo explicitly notes: **"If you are on a pre-June 2026 security patch, this exploit may still work."**

**Device tested:** XT2615-1 (Nevada/Play 2026), kernel `5.15.189-android13-8-00018-g9c82b71884fd`, June 2026 security patch.

**Relevance to vegas26 (XT2617V):** Same SoC (MT6835), same kernel branch (5.15 android13). Pre-June patch builds (-4-2, -4-3) are on a February/April 2026 security patch — these may be in the window where CFI is not yet hardened. **Not tested on Power variant; not tested on -4-2 firmware.** This is the most significant new kernel exploit work in this ecosystem and warrants tracking.

**What this would unlock (if CFI bypass is solved):** Temporary root without DFRoot/KernelSU — a secondary path to the Val Protocol bootloader unlock. Not a replacement for the current proven path, but a potential backup.

---

## 2. crabcakes97/Valhalla — GUI unlock tool, explicitly confirms Power 2026

Source: `github.com/crabcakes97/Valhalla` (52 stars, 11 forks, created 2026-08-11)

**Note:** `crabcakes97` = `RomLord14495` (confirmed in GitHub profile). This is the same person who maintains `moto_G_Play_2026_TWRP`.

**Tested devices (from Valhalla README):**
- Moto G Play 2026 (XT2615V, XT2615-1): bootloader unlock confirmed
- Motorola Milan (XT2211DL): bootloader + FRP (with caveats)
- Moto G Play 2023: BL confirmed
- Moto G 2025: BL confirmed
- **Moto G Power 2026: BL Confirmed Unlocked** ← new explicit confirmation

**What Valhalla adds over raw val-protocol:**
- GUI (no command line) — Python + tkinter
- Auto-downloads val-protocol from GitHub at pinned commit
- Auto-installs Linux dependencies + udev rules
- FRP erase mode (destructive — erases `metadata`, `userdata`, `md_udc` → redirected to `frp`)
- Verifies `frp-state` before claiming success
- Works even if OEM unlock is grayed out in Developer Options

**Key FRP note:** FRP erase is experimental and device-specific. A successful `fastboot` command ≠ FRP erased. Valhalla only reports success when `frp-state` no longer says `protected`. On Milan the unmodified erase-serial flow went through the "Already unlocked" branch. **Do not force-patch val-protocol's safety checks.**

---

## 3. Significant-Noise530 — confirmed has blankflash, refuses to share (Dec 2026)

Source: `reddit.com/r/StraightTalk/comments/1yc97ft/` (21 days ago = ~Dec 3, 2026)

Exact quote (u/Significant-Noise530):

> "lmao my kind of niche i made roms and custom recovery for this device plus i have blankflash, but go figure out kiddo xda is a huge help i ain't helping reddit folk no more."

**Key updated status:**
- He **confirms** having: ROMs, custom recovery, **and blankflash** for this device family
- He **refuses to share** with Reddit users
- Last known location for his work: XDA (not Reddit, not GitHub public repos)
- His GitHub (`crabcakes97`) shows only Nevada (XT2615V) TWRP and GhostLock — Power-specific builds not published

**Practical impact:** Blankflash exists in private hands. No public path to it. DM on XDA remains the only channel.

---

## 4. Deep865 docs 06 (SIM setup) — new reference links + RomLord Drive warning

Source: `Deep865/.../docs/06-sim-setup.md`

**New reference found:** `qfertig/vegas26-gsi` — an older guide covering bootloader unlock + LOS 23.2 microG + SIM/modem unlock + APN + VoLTE. Previously only referenced via derpasticous; `qfertig` appears to be the same or predecessor work.

**New link found:** RomLord14495 Moto Roms Google Drive: `https://drive.google.com/drive/folders/1WAlJfCoh0CA8jhdGqINo_kgn7r-Dt678`

**⚠️ Conflict documented in Deep865's own doc:** The Drive thread says "flash slot b or you'll brick including lk." This **conflicts** with the `vegas-freedom`/`qfertig` modem path which flashes `md1img_a` only. Deep865 flags it: treat Drive as additional reference, not a replacement for the tested `md1img_a` path.

---

## 5. Deep865 docs 14 (alternate GSIs) — `super` size limit documented precisely

Source: `Deep865/.../docs/14-alternate-gsis.md`

**`super` partition is exactly 10.69 GiB** (fixed). Rules:
- A 3 GiB system image fits alongside `product` — no deletion needed
- A 7 GiB system image does not — `product_a` and `product_b` must be deleted first
- `.xz` images must be decompressed before flashing; `.zip` packages may bundle extra images — verify before flashing

**MIUI failure confirmed in detailed log:** The exact boot abort trace (encryptFstab → init_user0_failed) is documented at four different data formats (blank, f2fs encrypted, ext4, inherited-encrypted) — all fail. This is definitively a `vold` incompatibility with the vendor's KeyMint, not a formatting problem.

**Infinity-X on this device:** "Built on Lineage, so its `/system` ships Lineage packages (`org.lineageos.*`, `lineageos.platform`). That is normal, not leftover data."

---

## 6. aosp-academy walkthrough — preparation validated on two units, Stage 6 point-of-no-return documented

Source: `jim-wyatt.github.io/aosp-academy/device/walkthrough/`

**Validated on:** exactly two XT2617V units (consistent with what we knew; no additional validation beyond these two).

**Stage 6 is the point of no return** — erases the device; if LK fails → unbootable, no proven recovery. The walkthrough explicitly says: "Do not start it until stages 1–5 are complete and you've confirmed your backups and prepared files are on the PC."

**Eight Magisk modules** are part of the prepared stock system baseline. They live in the stock system's `/data` — they don't apply inside the aosp-academy DSU image (image sees its own `/data`). Module framework documented for custom module creation.

**Key walkthrough detail:** `adb` must be from the pinned platform-tools, not Android Studio's or scrcpy's bundled adb. Close Android Studio before running to avoid version conflicts.

---

## 7. Official Motorola preloaded apps list — full bloatware inventory

Source: `help.motorola.com/hc/3704/16/na/en-us/CGjcb072613301.html` (official, Android 16)

Confirmed preloaded apps include: Adobe Scan, Amazon Music, Booking.com, Facebook, Family Space, Google suite (Calendar, Camera, Chrome, Clock, Contacts, Drive, Gmail, Maps, Messages, Photos, Play Store, YouTube), Dolby app, LinkedIn, Moto (gestures/display), Netflix, Pandora, PayPal, Samsung Galaxy Store (no — this is Motorola), Shazam, Spotify, TikTok, Walmart GoLocal.

**Apps confirmed removable without root** (via `adb shell pm uninstall -k --user 0`):
- `com.amazon.mp3` (Amazon Music)
- `com.booking` (Booking.com)
- `com.facebook.katana` (Facebook)
- `com.linkedin.android`
- `com.netflix.mediaclient`
- `com.pandora.android`
- `com.paypal.android.p2pmobile`
- `com.shazam.android`
- `com.spotify.music`
- `com.tiktok` / `com.ss.android.ugc.trill`

**Motorola/carrier apps to target first:**
- `com.motorola.ccc` (carrier config — OTA source)
- `com.motorola.omadm` (carrier device management)
- `com.motorola.paks` (Motorola bloat delivery)
- `com.tracfone.msl.client` (TracFone SIM lock client)
- `com.motorola.family` (Family Space)

---

## 8. Android 17 QPR2 GSI — now stable; newer than what aosp-academy uses

Source: `developer.android.com/topic/generic-system-image/releases`

- **Android 17 QPR2 is now stable** (released ~Dec 2026)
- aosp-academy uses `CP4A.261205.010` which is Android 17 QPR0
- QPR3 Beta is also available
- The `Doze-off/ProjectInfinity-X_gsi` 4.3 release (Dec 5) is built on "A17 QPR0" — same base as aosp-academy, not QPR2

**Practical impact:** If aosp-academy or Infinity-X updates to QPR2, security patch level improves. No confirmed QPR2 GSI tested on this device yet.
