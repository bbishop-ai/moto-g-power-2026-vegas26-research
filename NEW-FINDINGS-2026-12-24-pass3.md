# New Findings — 2026-12-24 third pass (full sweep)

**Reviewed:** 2026-12-24 (third comprehensive pass)
**Scope:** 30 search queries covering every angle — firmware, tools, hardware details, play integrity, debloat, sibling variants, aosp-academy details.
**Sources:** HalabTech firmware tags, riptidewave93 gist, aosp-academy docs (validation, DSU, image), Reddit debloat/integrity threads, XDA Nevada/Cricket threads.

---

## 1. HalabTech firmware — XT2617V build `-4-9-2` found (new build number)

Source: `support.halabtech.com/index.php?a=downloads&b=tags&tag=XT2617V`

New build listed that was not in the previous firmware matrix:

```
XT2617V_vzwpre_VEGAS_OG_SYS_W1WEO36.48-22-3-3-4-9-2_subsidy-VZW_EXT_RSU_regulatory-DEFAULT_cid51_CFC.xml.zip
```

- **Build:** `W1WEO36.48-22-3-3-4-9-2` (note: `W1WEO`, not `W1WEOS` — slight variant in string)
- **Carrier:** `vzwpre` — Verizon prepay
- **Subsidy:** `VZW_EXT_RSU` — Verizon Extended RSU (Remote SIM Unlock)
- **Status:** Not downloaded or verified

Previously known builds for XT2617V: `-4-2`, `-4-3`, `-4-7`, `-4-9`. The `-4-9-2` suffix suggests a carrier-specific sub-revision of `-4-9`, likely with Verizon-specific RSU (remote SIM lock) components.

**XT2617 sibling variants also confirmed on HalabTech (from XT2617 tag, not XT2617V):**
- `XT2617-2_attpre_VEGAS_OG_SYS_W1WEOS36.48-48-12` — AT&T prepay, **build `-48-12`** (much higher build number — different version numbering scheme for this variant)
- `XT2617-3_cricket_VEGAS_OG_SYS_W1WEOS36.48-48-12` — Cricket Wireless

The `-48-12` builds for AT&T/Cricket variants are on a different versioning track and do NOT apply to Brad's XT2617V unit.

---

## 2. riptidewave93/patch-modem.py — alternative modem patcher (new, Nov 22)

Source: `gist.github.com/riptidewave93/1dbe0f2e2b2c835b71b7f21a5812ce30` (created 2026-11-22)

A standalone Python script to build a SIM/network-unlocked modem from a stock `md1img` extracted from a factory zip. Designed for use inside a builder container (`tools/apply-local-patches.inner.sh`).

**Key properties:**
- Fetches `sign_mtk_cert.py` and `parse_mtk_certs.py` from val-protocol at pinned commit `dc7f41f9b1a32da1a78ef327bb62d2bef17d7bd0` (SHA-256 verified)
- Verifies stock `md1img` SHA-256 before patching (`stock_sha256` in patch file)
- Applies byte patches at specific offsets with before/after verification
- Recomputes CERT2 hash override with val-protocol's sign tool
- Requires exact `output_sha256` match after signing
- Idempotent: if already-unlocked modem is detected, skips and updates SHA-1 in `Android.mk`
- Handles stale patched images by reverting to `md1img.stock.img` backup before repatching

**Relationship to vegas-freedom:** This is a **builder-integration wrapper** around the same val-protocol signing tools. It's designed for ROM builders who want to include modem unlocking in an automated build pipeline, not for end-user flashing. The underlying unlock mechanism is identical to `andrewwm/vegas-freedom`.

**Author:** `riptidewave93` — not previously seen in this ecosystem. No other vegas26-specific repos from this author found.

---

## 3. aosp-academy — full DSU/validation/image details

Source: jim-wyatt.github.io (validation, DSU, image pages)

**Validation checklist** (what `./aosp-academy deploy` checks automatically):
- Fetch: all parts + joined image SHA-256 match; `build.prop` fetched
- Install: DSU installer reaches `READY`
- Boot: `ro.product.name=aospacademy_arm64`, `gsi status` says `running`
- Authorisation: ADB keys built-in (no Allow tap required)
- Report: `done failures=0` with 16 icons, Fossify Launcher as HOME, 16 MiB log buffers, charge limit `upper_limit=80`, network validated against `connectivitycheck.grapheneos.network` + NTP `pool.ntp.org`, crash log empty
- `device test`: 15 of 15 (device, root, logs, native, app, debug, JDWP, trace, Frida, mirror)

**What `adb root` works on:** The image is `userdebug` build type — `adb root` works, debugger can attach to any process. This is an engineering image for development work.

**Charge limit feature:** Sets `upper_limit=80` on the charging controller. Verified via `adb shell su 0 cat /sys/module/qpnp_adaptive_charge/parameters/blocking` — value is 1 and "Not charging" when above 81% with limit at 80. Phone sits at ~84–86% after charging past the limit. **Never read `upper_limit` or `lower_limit` directly, never list the parameters directory** (causes instability).

**Known unresolved issue (in backlog):** SystemUI crash on first boot — noted, not blocking.

**Persistent boot failure recovery — NOT documented:** If a persistent (non-`--single-boot`) DSU image fails to boot and ADB can't reach it, there is **no tested recovery path documented**. This is the one real risk of `aosp-academy gsi boot` without `--single-boot`. Always use `--single-boot` for first test.

**Image is ~1.8 GB decompressed.** Built from `android-17.0.0_r2` (Android 17 QPR2), security patch `2026-10-05`.

**Google endpoints check:** Validation explicitly verifies **no** `gstatic`, `www.google.com`, or `time.android.com` traffic in logcat — the image uses `connectivitycheck.grapheneos.network` and `pool.ntp.org` instead.

---

## 4. Hardware specs — additional confirmed details

From HalabTech specs page (confirmed alongside GSMArena/PhoneArena):

| Property | Value |
|---|---|
| GPU | Mali-G57 MC2 |
| Audio | Stereo speakers with **Dolby Atmos**, **24-bit/192kHz Hi-Res audio** |
| 3.5mm jack | ✅ Yes |
| FM radio | ✅ Yes |
| microSDXC | ✅ Dedicated slot (not hybrid) |
| Barometer | ✅ Yes (confirmed sensor) |
| IP rating | IP68 **and** IP69 (dust tight, high-pressure water jets, immersible 1.5m/30min) |
| GPS | GPS + GALILEO + GLONASS |
| USB | Type-C 2.0 |
| Announced | 2025-12-16 |
| Released | 2026-01-08 |
| Retail price | $299.99 |

**Dolby Atmos** is stock — a Magisk module to add it is not needed. The stock Motorola vendor HAL includes Dolby. On GSIs, Dolby may not be active (vendor HAL loads but system-side Dolby app is absent).

---

## 5. Play integrity — rooted MT6835 state (not vegas26-specific)

Source: r/androidroot thread (Dec 2026, rooted MT6835 device)

The user tried: WebUI, ducktools, TEESimulator, PIF (Play Integrity Fix), Tricky Store, custom keybox, security patch spoofing — Google Wallet passes (basic/device level) but **MEETS_STRONG_INTEGRITY (full certification) is not achievable** on this generation of hardware with the current toolchain.

**Current state for unlocked bootloader + rooted MT6835:**
- Basic integrity: ✅ achievable with PIF + keybox
- Device integrity (Google Wallet, most apps): ✅ achievable
- Strong integrity (full hardware attestation): ❌ not achievable via software — requires hardware-rooted attestation keys

This is not vegas26-specific — it's the current ceiling for any non-Pixel, non-Samsung device with an unlocked bootloader. Most apps don't require strong integrity. Banking apps vary — some pass on device integrity, some require strong.

---

## 6. Debloat without root — confirmed working tools

Source: r/androidroot debloat thread (Dec 2026, confirmed on this exact phone)

**Without root, these two tools work:**
- **Shizuku** (`shizuku.rikka.app`) — grants ADB-level access to other apps via a background service
- **Canta** (`samolego.github.io/Canta/`) — debloat UI using Shizuku; tested on this phone, made "considerable difference in speed"

**Key rule:** Use `pm uninstall -k --user 0 <package>` not `pm disable` — disable is reversible by system; user 0 uninstall persists across reboots. After updates, some packages re-enable; re-run the commands.

**ADB-only debloat (no root, no Shizuku):**
```sh
adb shell pm uninstall -k --user 0 com.motorola.ccc
adb shell pm uninstall -k --user 0 com.motorola.omadm
adb shell pm uninstall -k --user 0 com.motorola.paks
# verify:
adb shell pm list packages -u -d | grep motorola
```

**Reapply after system updates** — OTA re-enables some packages.

---

## 7. No dedicated XDA subforum for Moto G Power 2026

XDA has `xdaforums.com/f/moto-g-2026.12980/` — this covers the **Moto G 2026** (XT2613), not the Moto G Power 2026. There is no dedicated XDA subforum for XT2617V. All Power 2026 discussion is spread across:
- XDA 4809158 (Walmart root Q&A)
- XDA 4801191 (unofficial LineageOS)
- XDA 4799348 (recovery thread)
- r/StraightTalk, r/androidroot, r/MotoG

---

## 8. Nevada sibling (XT2615V) — Cricket XT2615-2 thread closed

XDA thread 4813681 (Dec 19, 2026): Someone tried Cricket XT2615-2 unlock using "Moto MTool software" for $35 and an AI assistant. Thread closed by moderator for FRP bypass content and AI-generated post. No useful technical content — noted only as evidence of community interest in this device family from new users.

---

## 9. Confirmed gaps — still no new information found

| Item | Status |
|---|---|
| `u/Significant-Noise530` blankflash published | ❌ GhostLock post deleted; no files found |
| Telegram/Discord for vegas26 | ❌ No dedicated channel found |
| GCam port confirmed | ❌ No vegas26-specific report |
| Play strong integrity bypass | ❌ Not achievable on current toolchain |
| Any firmware beyond `-4-9` for XT2617V | ❌ `-4-9-2` is Verizon sub-revision only |
| New recovery build (Dec 2026) | ❌ No update from Deep865 or crabcakes97 |
| crDroid build published publicly | ❌ Still no public image |
