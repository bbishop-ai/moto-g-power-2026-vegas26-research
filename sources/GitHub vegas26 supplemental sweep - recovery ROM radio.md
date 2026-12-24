---
type: research
created: 2026-12-23
source: "https://github.com/search?q=vegas26&type=repositories"
---

# GitHub vegas26 supplemental sweep — recovery, ROMs, radio

**Reviewed:** 2026-12-23 (expanded second pass 19:27 PST)  
**Method:** eight GitHub repository searches produced 28 unique repositories. READMEs, recovery scripts, device trees, action logs, walkthrough docs, panel/GSI documentation, and the recovery self-test script were read through the GitHub API. No repository was cloned, installed, or executed.

---

## 1. fergatronanator/vegas26-lineageos-handoff ⭐ MOST USEFUL — real slot-B drill + incident

[ACTIONS-LOG](https://github.com/fergatronanator/vegas26-lineageos-handoff/blob/main/ACTIONS-LOG.md) | [AGENT-HANDOFF](https://github.com/fergatronanator/vegas26-lineageos-handoff/blob/main/AGENT-HANDOFF.md) | [README](https://github.com/fergatronanator/vegas26-lineageos-handoff/blob/main/README.md)

This is a **production log** from a real XT2617V install, not a tutorial.

**A/B parity drill (2026-11-18, confirmed):**
- `--set-active=b` → slot B booted stock `-4-3` with Magisk root, modules, Wi-Fi; then returned to slot A successfully.
- Required parity preparation first: firmware images copied A↔B using `copy-firmware-to-other-slot.sh`, vbmeta rollback index confirmed at 7 on both slots.
- Init boot diff expected: slot A stock, slot B Magisk-patched.

**Real incident — stale backup images caused slot A boot failure:**
- Flash dry-run mistakenly flashed `-4-2` backup images (`vbmeta_system_a`, `dtbo_a`, `vendor_boot_a`) — rollback index 5. Slot A could not boot; phone dropped off USB entirely.
- Recovery used live slot-B `-4-3` copies flashed via fastboot watchdog script. Recovery succeeded without BROM tools.
- `boot_a` from `-4-2` backup also failed with "Preflash validation failed" — the vbmeta descriptor check caught it correctly.
- **Lesson (documented verbatim):** "Never flash the pre-slot-A-copy backup images. They are -4-2, not -4-3." Always copy from the live slot.

**LineageOS 23.2 built and booted:**
- Self-built `userdebug/test-keys`, jimmielin trees `lineage-23.2`, based on `-4-3`.
- Confirmed boot: Wi-Fi 390 Mbps, `ro.lineage.version = 23.2-20261118-UNOFFICIAL-vegas26`, kernel `5.15.189`, slot `_a`, security patch `2026-11-01`.
- MindTheGapps sideload partially stalled; GApps status uncertain at last log entry.
- Magisk 31.1 root on slot A: **not yet done** at time of handoff; only on slot B.

**Carrier unlock (2026-11-20):**
- `vegas-freedom` compatibility check on backup `md1img_a`: **COMPATIBLE (VERIFIED-LIVE XT2617V -4-2)**. `-4-3` modem byte-identical to `-4-2`; no `--experimental-relocate` needed.
- `md1img_a` only flashed, readback verified byte-exact. **Functional unlock unverified** at time of log — no SIM was inserted.

**Explicit no-BROM statements:**
- README: "There is **no known MediaTek BROM rescue path** for this handset."
- AGENT-HANDOFF: "No BROM rescue path. A damaged bootloader chain can permanently brick the phone."
- README: "Never flash `preloader`, `tee`, `gz`, or `md1img`."

**fastboot reboot recovery does NOT work:** boots normal Android. Enter recovery from bootloader menu only: Volume Down → Recovery mode → Power.

**fastbootd Windows USB bug:** `VID_18D1&PID_4EE0` shows `CM_PROB_FAILED_INSTALL`. Needs Zadig WinUSB bind to `PID_D001`; cable replug required after each mode change.

**Plan impact for Brad:** Strongest third-party slot-B fallback evidence. Same phone (`XT2617V`), unlocked state, similar build. Required exact parity preparation; stale backups caused a real incident. Use as the reference model for a Gate 3 spare-device rehearsal. The stated no-BROM constraint matches all other sources.

---

## 2. Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source + unlock-degoogle-guide

**Recovery source:** [README](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source/blob/main/README.md)  
**Guide:** [README](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/README.md) | [Alternate GSIs](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/14-alternate-gsis.md) | [Recovery choices](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide/blob/main/docs/09-recovery-choices.md)

**Three working recoveries** (OrangeFox R12.0, TWRP 3.7.1-12, PBRP 4.x) — all 12.1-based `vendor_boot` images, all verified 17/17 on the author's device.

**What all three support:** FocalTech FT8725 touch, FBE `/data` decryption, backup/restore, MTP/ADB, haptics, six 1080×2388 panel modules.

**Exact self-test touch check (from `recovery-selftest.sh`):**
```sh
TI=$(cat /sys/class/touchscreen/primary/productinfo 2>/dev/null)
[ "$TI" = "ft8725" ] && P touch ft8725 || F touch "${TI:-missing}"
lsmod 2>/dev/null | grep -q focaltech && P touch_module loaded || F touch_module "not loaded"
```
**Brad's panel reports `77600`, not `ft8725`.** The self-test FAIL on `touch` and `touch_module`. Whether the actual recovery UI would have touch depends on whether a `77600`/ILITEK driver is loaded at runtime — the self-test alone doesn't tell us. The tree says it ships "six 1080×2388 panel modules" and `ILITEK_FW_77600` exists, but no ILITEK touch module loading is explicitly tested.

**What the self-test does NOT do:**
- It checks for a backup directory (`/sdcard/Fox/BACKUPS`) — not a full backup/restore cycle.
- It does not test the XDA `product_image` restore path.

**Full super restore procedure documented (critical new info):**
```sh
# Must use bootloader (non-userspace) mode — fastbootd refuses super flash:
fastboot flash vbmeta         vbmeta_a.img
fastboot flash vbmeta_system  vbmeta_system_a.img
fastboot flash super          super.img   # ~4.5 min for 11.5 GB in bootloader mode

# init_boot cannot be fastboot-flashed on this unit — use dd from recovery:
adb shell dd if=/sdcard/init_boot_a.img of=/dev/block/by-name/init_boot_a bs=4M
adb shell sync
```
`fastboot flash super` in fastbootd fails with "No such file or directory". Bootloader path works.

**GSI compatibility (confirmed on this hardware):**
- **Works:** AOSP/TrebleDroid family — LineageOS 23.2, Infinity-X 4.2 (Android 17), Voltage, AOSP 16, SuperiorOS.
- **Does NOT work:** MIUI family — HyperOS 3, ColorOS 16, Realme UI all fail with `init_user0_failed` / `encryptFstab` / MIUI vold incompatible with this vendor's KeyMint. Not a partitioning issue.

**Network default bug:** Fresh GSI installs default to `preferred_network_mode=0` (WCDMA_PREF / 3G). US 3G is shut down — results in "Out of Service" that looks exactly like a broken modem. Must set to `9` (LTE). Resets on every fresh install and factory reset.

**Encryption rule:** Format `/data` with **stock recovery factory reset only** — never `fastboot -w`, never CLI `mkfs`. CLI formats fail `encryptFstab` on the next boot.

**Infinity-X 4.2 (Android 17)** verified 2026-11-30: boots, LTE, cameras, root, microG works without patching, 41/41 device-health-check pass.

**Carrier unlock verified:** Non-Tracfone SIM loads, AT&T LTE data confirmed 2026-11-23. `vegas-freedom` on `md1img` only.

**Plan impact for Brad:** Key new info: (1) `fastboot flash super` requires bootloader mode, not fastbootd; (2) `init_boot` cannot be fastboot-flashed — must use `dd` from recovery; (3) ILITEK touch is *present in tree* but not in self-test coverage — touch behavior on `77600` requires a live recovery boot (Gate 3, spare hardware). Published SHA-256 hashes for all three vendor_boot images are available for comparison.

---

## 3. Gavin-Guiii/android_device_motorola_vegas26 — LineageOS 24 device tree

[README](https://github.com/Gavin-Guiii/android_device_motorola_vegas26) — updated **2026-12-23 today**.

- LineageOS 24.0, based on stock `-4-7`. Requires running `-4-7` stock before flashing.
- **20 slot-B partitions were empty** on the author's phone after a stock slot-A flash: `boot_b`, `connsys_bt_b`, `dpm_b`, `dtbo_b`, `gz_b`, `init_boot_b`, `lk_b`, `logo_b`, `mcf_ota_b`, `mcupm_b`, `md1img_b`, `pi_img_b`, `scp_b`, `spmfw_b`, `sspm_b`, `tee_b`, `vbmeta_b`, `vbmeta_system_b`, `vcp_b`, `vendor_boot_b`. Must manually populate `_b` partitions.
- Both `preloader` slots must also match. `super` has no `_b`; written by the install.
- VoLTE/Wi-Fi calling: "should work, but I haven't tested them in depth."
- Vendor stays at stock 2026-08-01 security patch; system/kernel get LOS updates.
- Self-warning: "as far as I know there is currently no way to recover this phone from a hard brick."
- Release keys needed for lock-screen PIN behavior (test-keys have a known bug).
- Uses `lmnflash` instead of `fastboot` for complete package and single-partition flashing.

**Plan impact:** Confirms empty slot-B risk on XT2617V. Not currently relevant to Brad's `-4-2` unit; `-4-7` base firmware would be a prerequisite.

---

## 4. derpasticous/vegas26-gsi — VoLTE/radio reference

[README](https://github.com/derpasticous/vegas26-gsi)

- Exact-device guide: verified VoLTE (live QCI-1 voice bearer on AT&T), mobile data, SMS on LineageOS 23.2 microG.
- Part 4 (cellular/VoLTE): `com.mediatek.ims` ships with the microG GSI; preferred network mode must be set to LTE after each fresh install.
- Part 6 (GApps/RCS): Phh/Treble IMS install path, APN configuration, toggle sequence; stresses verifying with a real call.
- **Plan impact:** Best available radio reference for a future approved physical-SIM test on Brad's phone. No telephony settings or packages were changed.

---

## 5. The mtkbootcmd claim — resolved

Source: [RabbitHoleEscapeR1/r1_escape/mtkbootcmd.py](https://github.com/RabbitHoleEscapeR1/r1_escape/blob/main/mtkbootcmd.py)

The script waits for MediaTek preloader `READY` signal and writes an ASCII command (e.g. `FASTBOOT`). It does **not** crash the preloader, enter BROM, bypass DAA, or flash stock. XDA post #18's claim of a "no auth or DA needed" recovery through "crashing the preloader" is **not explained by this script**. The claim remains unverified and belongs in Gate 2 research only.

---

## 6. Other repositories — brief notes

- [andrewwm/vegas-freedom](https://github.com/andrewwm/vegas-freedom) (36 stars): SIM-unlock scripts for `md1img` and LK on `-4-2`. Verified compatible on the actual device by both Deep865 and fergatronanator logs. No `--experimental-relocate` needed when modem is byte-identical between `-4-2` and `-4-3`.
- [jesussaves-dev/moto-g-power-2026-root](https://github.com/jesussaves-dev/moto-g-power-2026-root): Val Protocol unlock + custom AVB key + Magisk + GSI route.
- [parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide) (69 stars): Original community guide.
- [XP1/vegas26-openeuicc](https://github.com/XP1/vegas26-openeuicc): MediaTek MIPC/OpenEUICC eSIM support for unmodified GSIs. Research lead only.
- [jnsi3rra/pixelos-vegas26](https://github.com/jnsi3rra/pixelos-vegas26): PixelOS 17 for `-4-3`, slot A.
- [TheRealMatthew4/mt6835-mainline](https://github.com/TheRealMatthew4/mt6835-mainline): Mainline Linux 6.19 bring-up for MT6835/vegas — not an Android install path.
- [jimmielin/android_device_motorola_vegas26](https://github.com/jimmielin/android_device_motorola_vegas26): LineageOS 23.2 device tree credited by both fergatronanator and Deep865.

---

## Decision-relevant summary (what changed vs first-pass note)

| Topic | What we now know |
|---|---|
| Slot-B fallback | Confirmed drilled on a real XT2617V. Required parity prep + exact-build images. Stale backups caused a real boot failure that recovered without BROM tools. `fastboot --set-active=b` then returned to A. |
| Recovery touch on `77600` | ILITEK firmware/display modules in tree; no ILITEK touch driver in the self-test. Touch behavior on `77600` panel requires a live recovery boot — Gate 3, spare hardware. |
| `fastboot flash super` | Requires bootloader (non-userspace) mode, not fastbootd. Takes ~4.5 min for 11.5 GB. |
| `fastboot flash init_boot` | Rejected by this unit. Must use `dd` from recovery. |
| MIUI GSIs | Confirmed not working (`init_user0_failed`). AOSP/TrebleDroid family confirmed working. |
| VoLTE/radio | Live QCI-1 on AT&T confirmed on exact device. Requires LTE network mode setting after every install. Physical-SIM test is Gate 4 work. |
| mtkbootcmd | Does not support the no-auth/no-DA claim. Source confirmed. |
| Empty slot B | Confirmed on another XT2617V: 20 partitions empty after stock slot-A flash. Never assume slot B is populated. |
| No BROM rescue | Stated explicitly by three independent sources (jimmielin community notes in memory, fergatronanator handoff, Gavin-Guiii README). |

**HOLD remains in force.** No repository code was cloned, executed, or adopted.
