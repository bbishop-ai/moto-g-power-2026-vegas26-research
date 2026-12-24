# XT2617V-specific research — exact model, exact build

**Reviewed:** 2026-12-23  
**Scope:** what is specific to Brad's exact unit: XT2617V, Walmart/Straight Talk, build `-4-2`, panel `77600` (ILITEK ILI77600A).  
**Method:** targeted searches for XT2617V + `-4-2` + `STMXT2617VSSPWP` + panel identifiers + Reddit/XDA user research.

---

## 1. parsimo2010's guide — most specific documentation for Brad's exact unit

[GitHub](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide) | [GUIDE.md v1.0.0](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide/blob/v1.0.0/GUIDE.md) | [Reddit post](https://www.reddit.com/r/StraightTalk/comments/1xwgm37/i_rooted_a_walmart_straight_talk_moto_g_power/)

**Exact tested configuration — identical to Brad's phone:**
- Model: `XT2617V`, part number `XT2617VSS1PP`, box `STMXT2617VSSPWP`
- Bootloader product: `vegas XT2617V 128 GB PVT`; Android device name: `vegas26`
- Android 16, build `W1WEOS36.48-22-3-3-4-2`, patch `2026-04-01`
- Kernel `5.15.180-android13-8-00018-g9b2308ac0ad6-ab14563692`, CID `0x0033`, slot A

This is the most specific documentation for Brad's exact hardware. It was tested on `2026-11-14` on **one phone** only.

**Critical gotchas specific to this unit (not in Deep865 guide):**

1. **OTA downloaded despite declining Smart updates.** An update staged in the background during setup. `fastboot --set-active` or a reboot at the wrong time would have moved to `-4-3` or later. The guide uses `UpdateEngine` API to cancel a staged OTA while temporary root is still available:
   ```sh
   adb shell su -c 'cmd statusbar expand-notifications'
   adb shell su -c 'service call android.os.UpdateEngine 6'  # cancel
   adb shell getprop sys.boot_completed  # verify still on -4-2 after next boot
   ```

2. **`fastboot flash init_boot` rejected with "Preflash validation failed".** Fastbootd also does **not expose `init_boot`** on this unit. The only working path: write patched `init_boot_a` from rooted Android using verified hash check first. (Matches fergatronanator handoff findings.)

3. **DFRoot makes boot partitions read-only.** Only the partition actively being written is temporarily made writable. Never attempt to write multiple partitions simultaneously.

4. **Magisk needs its own Shell superuser permission — not KernelSU's.** After setup, go to Magisk → Superuser, not KernelSU. Persistent root requires Magisk's su, not KernelSU jailbreak mode.

5. **Two complete setup passes required.** The bootloader unlock wipes user data entirely, so Android setup must be run twice (once before unlock, once after). The guide maps exactly what changes between the two passes.

**Tool pinned versions confirmed working on this exact unit:**

| Tool | Version | Notes |
|---|---|---|
| ADB/Fastboot | Platform Tools 37.0.1-15733141 | Newer versions may differ |
| Val Protocol | Commit `dc7f41f9b1a32da1a78ef327bb62d2bef17d7bd0` | Pin this exact commit |
| DFRoot | 4.7 | |
| KernelSU manager | 3.3.1 (code 32680) | |
| Magisk | 31.1 | |
| Python | 3.14 (parsimo); 3.11+ recommended by Val Protocol | |

**Post-root safe/risky table (specific to this unit):**

| Action | Safety |
|---|---|
| Play Store app installs/updates, Wi-Fi, Bluetooth, normal reboots | ✅ fine |
| Magisk framework upgrades, new modules, custom kernels | ⚠️ plan first |
| Google Play **system** updates (not ordinary app updates) | ⚠️ plan first — not blocked by the updater module |
| Motorola firmware/security/Android OTA updates | ⚠️ can replace root/boot — keep blocked |
| Factory reset, slot changes, disabling blocking modules | ⚠️ can erase configuration |
| Relocking bootloader with modified images | ❌ never |
| Restoring another phone's `nvram`, `nvdata`, `persist`, `seccfg`, preloader | ❌ never |

---

## 2. `u/Significant-Noise530` — unverified claim of blankflash + custom ROMs for this device

Source: Reddit comment in [r/StraightTalk/1yc97ft](https://www.reddit.com/r/StraightTalk/comments/1yc97ft/moto_g_power_2026_walmart_root_help/) (Dec 2026)

> "lmao my kind of niche i made roms and custom recovery for this device plus i have blankflash, but go figure out kiddo xda is a huge help i aint helping reddit folk no more."

**What we know about this user:**
- Reddit: `u/Significant-Noise530`
- GitHub source tree found: [crabcakes97/TWRP-Nevada-](https://github.com/crabcakes97/TWRP-Nevada-) — TWRP for Moto G Play 2026 (XT2615V / Nevada), which is an **MT6835 sibling model, not XT2617V**
- Authored the Nevada TWRP build (20+ builds, tested on Verizon XT2615V, posted to XDA thread 4799348)
- Has posted on Cricket Moto Edge 2026 bootloader unlock threads
- No public GitHub repo found with vegas26/XT2617V-specific ROMs, blankflash, or custom recovery

**Assessment:** The Nevada TWRP author is real and credible for the sibling MT6835 platform. The XT2617V-specific claim ("roms and custom recovery for **this device**" + "blankflash") is a **single unverified Reddit comment** with no attached repository, files, commands, or evidence. It may refer to unpublished private work, may be exaggerated, or may conflate Nevada/XT2615V work with the XT2617V.

**What "blankflash" means in this context:** Blankflash (also called "clean flash" or "stock restore") typically refers to flashing a full firmware package via SP Flash Tool with a signed DA to restore stock. If this user has a working Motorola-signed MT6835 DA or a blankflash procedure, it would be the most significant unbrick development to date. **No files, no commands, no evidence provided.** Worth pursuing: contact via XDA DM or the recovery thread.

---

## 3. HalabTech firmware archive — `-4-7` confirmed available

Source: [HalabTech support/file/1140489](https://support.halabtech.com/index.php?a=downloads&b=file&id=1140489)

`XT2617V_retus_VEGAS_OG_SYS_W1WEOS36.48-22-3-3-4-7_subsidy-DEFAULT_regulatory-DEFAULT_cid51_CFC.xml.zip` — 5.31 GB, listed on HalabTech as of 2026-12-23.

This is the `-4-7` firmware for Brad's exact model and region (RETUS). **Not downloaded or verified.** This would be the base firmware required by Gavin-Guiii's LOS 24 build if that path is ever pursued. CFC format (Motorola's firmware-command format).

HalabTech is a commercial repair-tools site. Files from this source should be hash-verified against official Motorola mirrors before any use.

---

## 4. parsimo2010 guide — two reversible Magisk modules (specific to XT2617V)

From GUIDE.md and Reddit post. These are specific to the Walmart/Straight Talk XT2617V carrier variant:

**Module 1: Motorola Software Update blocker**
- Hides `com.motorola.ccc` (Motorola Software Update)
- Prevents OTA downloads and notifications
- Does NOT block Play system updates

**Module 2: Carrier app package hider (22 packages)**
- `com.verizon.*`, `com.vzw.*` — Verizon management apps
- `com.motorola.omadm` — OMA-DM device management (remote carrier management)
- `com.motorola.paks` — Motorola PAKS finance/financing apps
- `com.motorola.tracfone.*` — TracFone activation and remote SIM lock apps
- `ccc.ota` — additional OTA trigger
- Disables Android device-lock controller separately
- Original system files NOT deleted — module is removable

**Post-removal verification after install:**
```sh
adb shell pm list packages | grep -E 'verizon|vzw|omadm|paks|tracfone|ccc.ota'
# Should return empty
adb shell dumpsys device_policy | grep -E 'Device Owner|Device Admin'
# Should return empty
```

---

## 5. What doesn't exist for this exact model

No new paths found beyond what was already documented:

| Item | Status |
|---|---|
| XT2617V-specific crDroid / named ROM | Not found — no device tree, no maintainer |
| Signed MT6835 DA for XT2617V specifically | Not found — Hovatek confirms even Lenovo's same-SoC DA fails |
| Public blankflash procedure for XT2617V | Not found — one Reddit claim, no files or commands |
| XT2617V `-4-9` unlock confirmed | Not found — `-4-9` exploit patched per existing sources |
| ILITEK `77600` recovery touch confirmation | Not found — still unconfirmed |

---

## Summary of what's new and specific to Brad's unit

| Finding | Impact |
|---|---|
| Exact part number and box SKU confirmed: `XT2617VSS1PP` / `STMXT2617VSSPWP` | Useful for sourcing firmware/parts |
| OTA cancellation via `UpdateEngine` API (while in temporary root) | Critical: Wi-Fi off alone is not enough to prevent staged OTA |
| `fastboot flash init_boot` rejection confirmed by a second independent source | Reinforces `dd`-from-recovery as the only path |
| Play system updates not blocked by the updater Magisk module | Known gap in carrier app blocking — monitor manually |
| `u/Significant-Noise530` claims blankflash + ROMs for this device | Unverified Reddit comment; author has credible MT6835 sibling work; no public files |
| HalabTech has `-4-7` firmware (5.31 GB, RETUS) | Available if `-4-7` base is ever needed for LOS 24 path |
