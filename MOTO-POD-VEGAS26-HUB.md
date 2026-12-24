---
type: project
status: active
area: Making and Side Projects
owner: jarvis
created: 2026-11-30
updated: 2026-12-23
sensitivity: internal
tags: [moto-pod, android-rooting, lineageos, hardware]
---

# Moto Pod vegas26

Conversion of the Walmart/Straight Talk **Moto G Power 2026 (XT2617V**, codename `vegas26`) into a second always-on Jarvis pod candidate (voice client/display), fully rooted and carrier-free. Executed live with Brad driving the taps on **2026-11-30 (17:15–22:00 PST)**.

> Device-private detail (serial [SERIAL-PHONE1], keys.txt) lives at
> `C:/Users/Jarvis/tools/moto-pod/phase4/keys.txt` locally only. Never paste IMEI/keys here.

## Phone owners (confirmed by Brad, 2026-12-22)

| Phone | Owner | Serial |
|---|---|---|
| Phone #1 | Brad | [redacted] |
| Phone #2 | Fran | [redacted] |
| Phone #3 | Brad's brother | [redacted] |

Use the owner's name together with the phone number in handoffs, reports and support notes. These numbers identify three different units; do not interchange them.

## Result (as of 2026-11-30)

| Requirement | State |
|---|---|
| Bootloader unlocked | ✅ val-protocol patched LK (`unlock-serial` preset), serial-derived key, OEM wall bypassed via last-byte-of-`frp` trick |
| Permanent root | ✅ Magisk 31.1 in patched `init_boot_a` written by dd (fastboot rejects init_boot on this unit); survives GSI boot + factory reset |
| Network/carrier unlocked | ✅ flashed `vegas-freedom` patched md1img_a (hash-verified in situ); radio test awaits physical prepaid SIM |
| LineageOS | ✅ LOS 23.2 GAPPS EXT4 GSI (Android 16, patch 2026-05-01) on system_a |
| Google apps / RCS path | ✅ full-GApps variant (only build with documented RCS/VoLTE viability) |
| OTA updates dead | ✅ 3 layers: settings flag, wifi_ota_guard Magisk module, verity/verification-disabled vbmeta |
| Recovery safety net | ✅ OrangeFox R12.0 in vendor_boot_a — booted & verified GUI+MTP+data decryption same night |
| Backups | ✅ 24 partitions + full super.img (~11 GB), all SHA MATCH, at `tools/moto-pod/backups/[serial]/temp-root-20261130/` |

## Process record

- Plan v1 → Opus 5.5 adversarial review verdict **NOT_READY** (3 Blockers incl. missing frp bypass/backup, OrangeFlash-vs-wipe ordering) → v2 revision applied all 11 findings. Both preserved under `tools/moto-pod/reviews/` (plan-snapshot-v1.md, moto-plan-opus55-review.md, plan-v2-full.md).
- Key sequence: Test DPC QR setup skip ×2 (post-wipe repeat required) · DFRoot/KSU temp root · hash-verified dd backups · lk_auto_patch VALID gate · frp byte 0x01 · `fastboot oem unlock <key>` wipe · re-setup · Magisk patch of *own backed-up* init_boot_a · magisk FAB grant for Shell · GSI via fastbootd (resize system_a to 3.6 GB because GSI was 1.8 MB larger than stock logical partition!) · recovery factory-reset (never `fastboot -w`) · post-reset rebuild of app layer.

## Gotchas that cost real time (archive for next device)

- `com.motorola.ccc.ota` reports **non-disable** even as root shell — Module C covers it instead.
- Background `fastboot flash` of a >max-download-size image silently split/restarted once; foreground run + explicit `resize-logical-partition system_a <bytes>` fixed it.
- KernelSU temp root dies on EVERY reboot by design (including post-unlock-wipe).
- ~~GSI lacks euicc/LPA → eSIM provisioning impossible under LOS~~ **Corrected 2026-12-22:** eSIM works with the patched OpenEUICC module, see "eSIM and Turbo button" below.
- The adb-side "Just a sec…" hang during six-tap setup = Wi-Fi must connect BEFORE the DPC QR scan on this build.
- Stock reference hashes in third-party docs may not match your unit's; always hash against YOUR dd-read backup (ours differed from a documented reference deliberately due to patched variant).

## Daily-driver phase (2026-12-01)

Brad's call: make it a usable daily driver first; kiosk/pod work paused.

- **Ad blocking works** (verified 2026-12-01): AdAway 6.1.4 hosts list live via Magisk systemless overlay on `/system/etc/hosts` (~80,600 entries); `ad.doubleclick.net` → 127.0.0.1, `google.com` resolves normally. gloeyisk Systemless Hosts v17.0 module was also installed but was likely unnecessary — AdAway was already working when checked.
- **Remote access hardening** (after a reboot locked Jarvis out — Tailscale didn't reconnect and the wireless-debugging port rotated):
  - Magisk boot script `/data/adb/service.d/99-adb-tcp.sh` → wireless ADB on **fixed port 5555** after every boot. Connect: `adb connect <phone-tailscale-ip>:5555` (Tailscale name `moto-power`; G14 already paired as "Jarvis"). Tested live.
  - Tailscale (`com.tailscale.ipn`) set as **always-on VPN**, lockdown off (internet still works if Tailscale stalls).
  - ⚠️ Full reboot test of both still **pending**.
- **Optimization pass (2026-12-01):** audit found 120 Hz already on, 4 GB zram, 99 GB free, ~5 GB RAM available, CPU idle (load average ~12 is a permanent MTK kernel artifact, NOT I/O wait or real load — 11 kernel threads sleep in uninterruptible D state and Linux counts D state in loadavg: wdtk-0..7 watchdog kickers in `kwdt_thread`, `hang_detect` + `ccci_poll` in `msleep`, `tee_irq_bh`; re-verified 2026-12-02 via /proc/stat delta = 92% idle, iowait ~0, temps 22–28 °C. Judge this phone by /proc/stat idle + thermals, never loadavg). Applied: animation scales 0.5 (all three), adaptive brightness on, full background app compile (`cmd package bg-dexopt-job`). Missing core Google apps (Gboard, Google Messages for RCS, Phone, Contacts, Photos, Gmail, Maps, Calendar, Clock); still on stock Launcher3 + AOSP keyboard — pending Brad's pick. Virtual RAM stays at stock 4 GB zram (Brad's call 2026-12-01; an 8 GB boot script was tried and removed).
- **Apps & look (2026-12-01):** all 10 installed (Messages, Gboard, Phone, Contacts, Photos, Gmail, Maps, Calendar, Clock, Lawnchair) + Lawnicons. Defaults set: Gboard keyboard, Google Messages SMS, Google Phone dialer, Lawnchair home (Play build `app.lawnchair.play`). Brad wants **Pixel-style theme, not iPhone** → Lawnchair; themed (monochrome) icons were tried then turned OFF at Brad's request 2026-12-01 — normal full-color system icons now. Duplicates disabled with `pm disable-user` (reversible via `pm enable`): Etar, AOSP Deskclock, Jelly, AOSP Messaging, Glimpse, Gallery3d, AOSP Dialer (`com.android.dialer`), AOSP Contacts (`com.android.contacts`). Kept Twelve, Recorder, Launcher3 (fallback home).
- **Camera (2026-12-01):** GCam LMC 8.8 R2 (`com.camera.lmc88r2`) beat Aperture in Brad's side-by-side (cleaner, neutral WB, ISO ~1100 vs 3200) → main camera. Aperture hidden, not removed: disabled components `.CameraLauncher` + `.CameraActivity` (camera button / double-tap now opens GCam); kept `.CaptureActivity` + `.VideoCamera` because the GCam port does NOT handle IMAGE_CAPTURE/VIDEO_CAPTURE ("take photo" from other apps). Aperture Lens stub `com.google.android.apps.googlecamera.fishfood` disabled. Undo: `pm enable org.lineageos.aperture/.CameraLauncher` etc. Research: `C:/Users/Jarvis/research/vegas26-camera/`. GCam was accidentally uninstalled from Lawnchair 19:05 and reinstalled (same sha 30088d2e…); launcher label is "LMC8.8"; docked in Contacts' old slot (Contacts moved to home screen).
- **System color theme (2026-12-02):** Brad wanted the whole Settings UI to look like Gboard's classic light theme (neutral gray bg, white cards, Google blue #1A73E8). Built-in styles can't (A16 ties neutral tint to seed; FIDELITY invalid; `system_palette` gray seed ignored). **Final:** `theme_style=MONOCHROMATIC` (pure gray neutrals, e.g. neutral1_50 #F1F1F1) + 103 root-fabricated overlays (`com.android.shell:gb_*`, `cmd overlay fabricate … 0x1c`, priority highest) putting Google blue on accent1/accent3 ramps, primary/tertiary roles, control_activated, shade_active. Script `/data/adb/gboard-theme.sh` (`off` arg disables all); boot re-apply `/data/adb/service.d/97-gboard-theme.sh` (waits boot_completed + 60 s; runs ~26 s). `--file` fabricate does NOT take XML on this build. Light mode only (dark variants not tuned). Verified visually: Wi-Fi page, Network page, QS = neutral gray + bright blue. Reboot persistence TESTED 2026-12-02: overlays drop on boot. **v3 boot script** (`97-gboard-theme.sh`) waits only for the overlay service (~23 s uptime), re-enables + set-priority highest, verifies via `cmd overlay lookup … system_primary_light == #ff1a73e8`; watcher re-raises if SystemUI's `systemui:dynamic/accent/neutral` jump back on top (happens once ~40 s after boot) — checks every 2 s for 10 min then every 30 s. Tested: blue by 34 s uptime, re-fixed by 44 s, stable through 200 s. Log `/data/adb/gboard-theme.log` (last 40 lines). **v4 (2026-12-02 21:40):** watcher now stops after the 10-min 2 s window (logs "watcher done") — 8 h of 30 s polling never fired after boot; v3 kept at `/data/adb/97-gboard-theme.sh.v3bak`. If colors revert later (wallpaper/theme change): `su -c 'sh /data/adb/gboard-theme.sh'` or reboot. v4 not yet reboot-tested. v1 (boot_completed+60 s) and v2 (count-based check; missed priority loss) superseded. Full undo: `sh /data/adb/gboard-theme.sh off`, delete 97 script, restore old theme JSON (wallpaper/TONAL_SPOT, in scratch theme_backup.json).
- **(superseded)** earlier attempt: Brad wanted the whole phone to match Gboard's classic light look (Google blue #1A73E8 action key). `theme_customization_overlay_packages` set to `color_source=preset`, `system_palette`/`accent_color=FF1A73E8`, `theme_style=VIBRANT` (FIDELITY → "Invalid style name" on this build; TONAL_SPOT too muted). Light mode. Gboard stays on `system_auto` so it follows. Wallpaper no longer drives colors. Undo: restore `{"android.theme.customization.color_source":"home_wallpaper","android.theme.customization.theme_style":"TONAL_SPOT","android.theme.customization.color_both":"1"}` (backup in scratch theme_backup.json).
- **SD Maid SE setup (2026-12-02):** root granted via Magisk policy (uid 10225), all-files + usage access, battery-exempt, ADB access = off (root used). First scan: CorpseFinder 0, SystemCleaner 271 items/5.8 MB deleted, AppCleaner 103 MB found but **deleting = paid upgrade**; Scheduler also paid (left off). Free tier = manual scans only. **Free replacement:** `/data/adb/service.d/98-weekly-cache-trim.sh` (Magisk boot script) runs `pm trim-caches 999G` once per 7 days between 3–6 AM, log `/data/adb/cache-trim.log` (last 52 lines), stamp `/data/adb/cache-trim.last`. First run 2026-12-02 09:24 manual: app caches ~100 MB → 2 MB. Undo: delete script + reboot.
- **Root tools (2026-12-02, from awesome-android-root list):** SD Maid SE 2.2.3-rc0 FOSS (`eu.darken.sdmse`, GitHub release). **Play Integrity Fork v19 tried and REMOVED same day at Brad's request** (never got "certified"; Zygisk set back to 0; verified after reboot: module gone, real Moto fingerprint back). Notes from the attempt: Play Integrity Fork v19 (osm0sis, module id `playintegrityfix`) + Magisk Zygisk enabled (`settings zygisk=1`); autopif4.sh loaded Pixel 10 Pro XL canary fingerprint ZP11.261016.008 (est. expiry 2026-12-16 → re-run `sh /data/adb/modules/playintegrityfix/autopif4.sh`). Logcat confirms PIF spoofing DroidGuard. Verdict not yet checked (phone locked after reboot; Play Store data cleared to refresh certification). Check 2026-12-02: Play Store About = **"Device is not certified"** even after `spoofVendingSdk=1` (backup at custom.pif.prop.bak) + Play Store data clear. Geekbench 6 "Item not found" is NOT certification — `com.primatelabs.geekbench6` returns 404 on play.google.com web too. Module description says it fixes **<A13 verdicts + Wallet/RCS** — on Android 16, strong/device verdicts may still fail without a keybox (not pursued).
- **Moto Turbo module (2026-12-02 23:55):** stock Moto "Turbo" = GameTime (Moto Gametime app) performance profile (Battery saver / Balanced / Turbo) — can't be ported to the LOS GSI (platform-signed Moto framework app). Rebuilt as Magisk module `/data/adb/modules/moto-turbo` (installed by direct copy, no reboot needed): Magisk → Modules → Moto Turbo → **Action** toggles; also `su -c 'sh /data/adb/modules/moto-turbo/turbo.sh on|off|status'`. ON = CPU floors to max (2.0/2.4 GHz) + GPU floor to OPP 0 (1072 MHz) via `/sys/kernel/ged/hal/custom_boost_gpu_freq`; guard re-asserts every 2 s and auto-OFFs at battery ≥42 °C or soc_max ≥85 °C. **v1.1 steady fix (2026-12-03 00:00):** the GPU floor flicker came from MediaTek `libPowerHal` (mtkpower@1.0-service, pid ~1572, root uid but CapEff 0x1000 only — no DAC_OVERRIDE) rewriting `custom_boost_gpu_freq` on touch/launch hints; ON now does `chown root:root` + `chmod 0444` on that node (HAL logs "Could not open", our su shell still writes), OFF restores `system:system 0664`. Verified: 30/30 one-second samples at 1072 MHz + floor 0, held through swipes; OFF restores perms + floor 42. Heat-cutoff path not live-tested (needs real heat). thermal/PPM ceilings untouched; every boot starts OFF. Measured: single-thread loop 1010 ms OFF vs ~1050 ms ON = **no gain** (schedutil already hits max under sustained load); value is only bursty/frame-paced loads (emulators, games). State/log `/data/adb/moto-turbo/`. Undo: Magisk remove module.
- ✅ **"HyperSmooth" = Turbo ON now (2026-12-03, shipped v1.2.2):** Brad chose gaming-only pinning. Moto's stock "HyperSmooth" mode is gone with the GSI (platform-signed, unportable — same wall as GameTime), so turbo.sh v1.2+ pins it instead: ON = CPU/GPU floors + `settings put system min_refresh_rate 120.0; peak_refresh_rate 120.0` (verified live: mActiveModeId=1, renderFrameRate 120.00001); OFF = `min_refresh_rate 60.0` / `peak_refresh_rate Infinity` (verified). Every OFF path covers restore: manual off, guard heat auto-off (≥42 °C battery / ≥85 °C chip, not live-tested), and boot (service.sh runs `turbo.sh off`). v1.2.1/2 detach the guard's stdio (`>/dev/null 2>&1 </dev/null &`) so a killed caller can't take the guard down. Known wart: an adbd-pty quirk makes Jarvis-initiated `su -c turbo.sh on` linger after finishing (work completes fine, transport closes late); OFF and status return promptly — invoke ON via background shell if scripting it. Magisk-app Action toggle unaffected (synchronous, Brad's normal path). During the work adbd froze ~4 min and self-recovered (watchdog v2 blind spot: running-but-frozen adbd passes its checks — candidate for v3). Backup: `/data/adb/modules/moto-turbo/turbo.sh.bak-20261203-v1.1` (sha cc63f180). 
- ✅ **Reboot test PASSED 2026-12-02:** after `adb reboot`, Tailscale + adb on 5555 back in ~80 s with no user action, root OK, before first unlock.
- **ADB self-heal watchdog (2026-12-02 23:02):** lockout cause found — USB debugging was switched off in the Settings app (~23:00, `adb_enabled=0` by com.android.settings, no reboot) → adbd stopped → 5555 refused. `99-adb-tcp.sh` v2 now loops every 60 s and, if adbd is stopped / nothing LISTENs on 5555 (/proc/net/tcp6 `:15B3 … 0A`) / tcp prop lost, forces `development_settings_enabled=1`, `adb_enabled=1`, port props 5555, restarts adbd; also sets `adb_allowed_connection_time 0` (PC key never auto-revoked). Log `/data/adb/adb-watchdog.log`. **Tested live:** turned off both USB + wireless debugging → back on 5555 by ~70 s, `adb_enabled` restored to 1. Old v1 at `/data/adb/99-adb-tcp.sh.v1bak`. Wireless debugging toggle itself not needed (TCP port prop serves 5555). Reboot test of v2 pending. Hard limits: can't help if Tailscale is off/disconnected, phone powered off, or Magisk/root removed.
- **App stores (2026-12-02):** Aurora Store 4.8.4 (`com.aurora.store`) + Obtainium 1.7.4 (`dev.imranr.obtainium.fdroid`) installed from official F-Droid repo, sha256 verified vs index; Play Protect adb-verify toggled off only for the install, restored (1/1).
- **Perf test (2026-12-01, hands-on; Geekbench 6 "Item not found" on Play for this GSI):** storage 502 MB/s write / 505 MB/s read (1 GB dd, caches dropped); CPU max 2.4 GHz ×2 + 2.0 GHz ×6, no throttling over 25 all-core rounds (~480 ms flat, SoC 35→41 °C); cold launches Settings 588 ms, Messages 574, Photos 512, GCam 861, Chrome 1335; scrolling at 120 Hz: Settings 0.48% jank (p95 13 ms), Lawnchair drawer 0.26% (p95 7 ms).
- Lockout recovery if it ever happens: open Tailscale on the phone → Developer options → Wireless debugging on → screenshot to Jarvis. Phone on a different Wi-Fi than the G14 is only reachable through Tailscale.

## Gaming + streaming research (2026-12-03)

Full brief: [[2026-12-03_moto-g-power-2026-gaming-handheld-brief]] (sections 0–2) and [[2026-12-03_moto-g-power-2026-gaming-handheld-brief - part 2]] (sections 3–7), `07 Research & Learning/` — split 2026-12-09 for size, text unchanged. The superseded v1 brief moved to `05 Archive/07 Research & Learning/` on 2026-12-09.

**Reusable procedure → skill `sunshine-streaming-host`** (host capture + Moonlight launch recipe).

### Host reality (corrects an earlier bad premise)

- The client is Jarvis's G14 (ROG Zephyrus G14 GA401IV), and the streaming host is Brad's RX 9060 XT desktop. The iGPU (`AMD Radeon(TM) Graphics`, 0x1636, 495 MiB) owns the only attached output `\\.\DISPLAY1` 1920x1080 @120 Hz; the RTX 2060 has **no output**. Sunshine encodes via `amdvce` on the iGPU.
- **Never set `hevc_mode = 3`** on this host: `10-bit encoder is not supported by AMD GPU drivers versions lower than 23.30` → `Could not open codec [hevc_amf]`. Keep `hevc_mode = 2`, `av1_mode = 1`, `adapter_name = AMD Radeon(TM) Graphics`.
- **Root cause of the black stream: DXGI Desktop Duplication returns 0 frames on this host.** Proven twice (dxcam 12× `get_latest_frame()` → NONE; windows-capture 10× `acquire_frame()` → None) in the same process where WGC returned the real desktop (3 frames, YAVG 73.16, visually confirmed). GDI/gdigrab also fine (YAVG 78.92). Ruled out: display sleep (AC VIDEOIDLE=0), MPO/HAGS/GameDVR (registry keys absent), decode, encoder, network.
- **Fix: `capture = wgc` in `C:\Program Files\Sunshine\config\sunshine.conf` + restart SunshineService.** Sunshine tries `ddx` first and only reaches WGC if ddx *init* fails (`display_base.cpp:1029-1064`); ddx init succeeds here, so no automatic fallback. Config is parsed once at startup (`config.cpp:2103`) — `POST /api/config` writes the file but does **not** apply in memory. Not yet applied: Program Files write needs elevation + service restart was blocked for lack of consent. Backup + staged revert ready.
- Two follow-ups if `wgc` still shows black: the shared `test_dxgi_duplication()` enumeration gate (`display_base.cpp:379`), and the MinHook on `NtGdiDdDDIGetCachedHybridQueryValue` that Sunshine installs to stop DXGI output reparenting — the classic hybrid-GPU DDA killer, and this laptop is exactly that shape.
- Known-benign noise: `Failed to sync desktop to thread [0x000000AA]` (ERROR_BUSY, every capture mode), `Currently available display devices: []` (display_device config subsystem, not capture).

### Phone reality

- **120 Hz is already on** — `mActiveModeId=1` (1080x2388 @120.00001), `peak_refresh_rate=Infinity`. Nothing to unlock. (Turbo module already pins `min_refresh_rate 120.0` when ON.)
- **Decoder ceiling is exactly 1080p60.** `c2.mtk.hevc.decoder` = 489,600 blocks/s; 1080p60 = 100 % of cap, 1080p120 = 200 % → **1080p120 HEVC is impossible**. No AV1 hardware decoder (software only). No HDR (`supportedHdrTypes=[]`).
- **USB host mode is OFF**: `sys.usb.config=adb`, `usb_config=null`, zero gamepads in `dumpsys input`. This is the real controller blocker on a GSI, ahead of any driver issue.
- `cmd game list-modes com.limelight.root` → `[standard,custom]` — **no `performance` mode** on this GSI.
- Moonlight `com.limelight.root` 12.2 (315), root build — required for the lock-task workaround.
- Tailscale is fine for streaming (0 % loss, 14/29/77 ms RTT); its documented breakage is mDNS *discovery*, which we don't use.

## Open items

1. **Physical AT&T-family prepaid SIM purchase** → live network-unlock verification + Phase 9.4 stop-and-ask gate (RCS vs temporarily-rootless tradeoff, Brad decides from observed behavior).
3. ~~LOS 24 EROFS GApps experiment~~ **CLOSED via deep research (FINDINGS.md, `C:/Users/Jarvis/research/vegas26-a17-gsi/`):** kernel/fstab fully support EROFS (proven twice over), so the eyzner build's loop is NOT fs-vs-fstab — leading cause ≈65%: `/data`+`/metadata` metadata-encryption provisioning state mismatch for an A17 framework over the A16 vendor (`init_user0_failed` / `vdc cryptfs encryptFstab → Encryption failed` signature, documented in Deep865's own failed-A17 attempts); ~20% verity still demanded on vbmeta_system. **The Android-17 path EXISTS**: **Infinity-X 4.2 GAPPS arm64-ab tag `2026-11-27` — EXT4 (superblock magic read off the image) AND device-verified on vegas26 2026-11-30 with microG working unpatched, 41/41 checks (single-sourced)**. Backups if wanted: MistOS 5.2, VELIQEN (the only ext4 *LineageOS-branded* A17 is Aizner vanilla). ⚠️ Standing caveat: **no A17 GSI ships `com.mediatek.ims` → no VoLTE under any Android-17 build on this MTK device today.** For a daily driver, LOS 23.2 stays king until an IMS-carrying A17 appears or GSI VoLTE support matures.
4. Optional polish overlays/density per qfertig Part 5 (p10 in tracker).
5. **Reuse playbook for the NEXT phone this week** — with the fixes below baked in, expect ~35–45 min device-side:
   - Install the Google USB driver package FIRST (`pnputil` elevated via UAC or Device Manager Have-Disk from `tools/moto-pod/dist/usbd/usb_driver/android_winusb.inf`) — fastbootd re-enumeration silently dies every time until this bind exists; replug does not fix it.
   - Do all large GSI writes in **foreground** fastbootd sessions; check `getvar partition-size:system_a` and `resize-logical-partition system_a <img_bytes+margin>` BEFORE flashing.
   - (Corrected 2026-12-22) eSIM works on LOS 23.2 with the patched OpenEUICC module; a physical SIM is no longer required. See "eSIM and Turbo button" below.
   - Flash only ext4 GSIs on vegas26. Test DPC six-tap needs Wi-Fi connected BEFORE scanning the QR.
   - `fastboot flash init_boot` rejected → Magisk goes in by dd over temp-root; Magisk "Superuser" grant for Shell done via the ＋ FAB (fresh-reset builds never show the popup because notifications are disabled).
6. **Phone-#2 kit READY (updated 2026-12-03):** `scripts/phone2-auto.py` fixed (OTA auto-cancel via UpdateHelper.dex, dry-run can no longer write PASS, refuses phone #1 [TAILSCALE-IP]:5555 / [SERIAL-PHONE1] and >1 device; selftest 56/56). `docs/PHONE2-RUNBOOK.md` current as of 2026-12-03: cold-boot Vol-+Power firmware read first, OTA auto-cancel gate, F-Droid 2.0.3 + AdAway 6.1.4 (GitHub release, NOT the F-Droid sha-mismatch APK), Google-apps wave (all 10: Messages/RCS, Gboard, Phone, Contacts, Photos, Gmail, Maps, Calendar, Clock, Lawnchair+Lawnicons), wireless ADB port 5555 boot script + Tailscale, SD Maid SE yes / Play Integrity Fork NO (removed, do not install). Zip (PDF + app, no secrets) emailed to bradsai818@gmail.com msg 1a2396246fcb2bef. Polluted state archived at `state/archive/phone2-state-polluted-20261202.json`.

## Artifacts

- Approved plan: `C:/Users/Jarvis/.hermes/plans/20261130_175516-moto-g-power-2026-full-freedom.md` (v2)
- Toolkit home: `C:/Users/Jarvis/tools/moto-pod/` (pt35 fastboot pin, dist APKs+kits, docs)
- Guides used: Deep865 walkthrough kit · parsimo guide kit · qfertig vegas26-gsi README · val-protocol · vegas-freedom (paths in toolkit repo)

## Related

- Deliberately linked from Home only (software/AI personal build without an honest Area match — see obsidian-vault-ops skill rule).
- [[Hermes Agent]] (runs the fleet tooling that orchestrated this)

## Phone #2 — Fran — 2026-12-02 ([SERIAL-PHONE2])

DONE 18:41-19:52: unlocked, Magisk 31.1 root, LineageOS 23.2 GApps GSI (system_a sha 321ff2fc verified on-device), wifi_ota_guard active after reboot. Modem: EXPERIMENTAL relocate build flashed to md1img_a (sha 76880246, boots); network unlock untested until a non-Straight-Talk SIM goes in. Backups: tools/moto-pod/backups/[serial]/phone2-20261202/. Lessons + script fixes: tools/moto-pod/docs/PHONE2-RUNBOOK.md section 2 and 5e.

## eSIM and Turbo button (as of 2026-12-22)

### Turbo button in Quick Settings
- Phone #1 has a lightning bolt tile next to Screen Record. Tap for Turbo on (blue), tap again for off. The Magisk Action button still works too.
- It is a small app, Moto Turbo (`com.jarvis.mototurbo`), that runs the existing module's `turbo.sh toggle` with root. The moto-turbo module must be installed first. It has a permanent Magisk root grant.
- Tested both ways on phone #1: on = CPU floors 2.0/2.4 GHz and 120 Hz; off = 650/700 MHz and 60 Hz minimum. Not tested after a reboot.
- **Not installed on phones #2 or #3.**
- Source, build script and APK: `/Users/bradleybishop/projects/moto-turbo-tile/` (Mac mini). Install steps: skill `moto-pod-automation`, `references/turbo-tile.md`.
- Place the tile with `cmd statusbar set-tiles`. Writing `sysui_qs_tiles` with `settings put` did not stick.
- Undo: remove the tile with the panel's pencil button, then `pm uninstall com.jarvis.mototurbo`.

### eSIM
- Phone #1 downloaded a free eSIMCircle trial (100 MB, 7 days) through a patched OpenEUICC module and got AT&T LTE data, roaming.
- New eSIMs stick on "Emergency calls only" until 4G/5G is allowed: `cmd phone set-allowed-network-types-for-users -s 1 11001101001110000111`.
- Calls, texts, and service bought directly from T-Mobile or Verizon are untested. Phones #2 and #3 have not been done.
- Procedure: skill `moto-pod-automation`, `references/openeuicc-esim.md`.

### Guides and files
- `/Users/bradleybishop/projects/moto-pod-guides/`: brother's setup guide (phone #3, redesigned, with the eSIM section and Turbo button), the eSIM install kit, and the scripts that build both PDFs.
- The brother's guide covers the bolt button and falls back to Magisk if the button isn't there.

## Community fixes and weekly scan (as of 2026-12-22)

### NFC (phone #1)
- NFC never started on LineageOS because one setting was missing; the NFC service crashed about every 16 seconds. Setting `persist.vendor.nfc.config_file_name=libnfc-nxp.conf` fixed it: NFC reads "on" and the crashes stopped. Source: https://github.com/derpasticous/vegas26-gsi/pull/2
- Survived a reboot on 2026-12-22 (NFC on, no crashes in the first 2 minutes). Not yet tested with a real tag. Tap to pay is not expected to be fixed by this alone.

### Double tap to wake (phone #1)
- A small root helper listens to Motorola's double-tap sensor and wakes the screen, so no custom system build is needed. Brad confirmed it works on 2026-12-22, after a reboot. Uses about 50 MB of memory.
- Both fixes are in one Magisk module, "Moto G Power 2026 fixes" (`vegas26_fixes`). Active since the 2026-12-22 reboot; the double-tap helper starts by itself. Undo: turn off or remove the module in Magisk, then reboot.
- Source, build script and zip: `/Users/bradleybishop/projects/moto-vegas26-fixes/`. **Not installed on phones #2 or #3.**

### Tested and left off
- Moving screen drawing to the fast cores (https://github.com/derpasticous/vegas26-gsi/pull/3): no measurable gain. Uneven frames under load were 17-20% before and 16-23% after, over four rounds each.
- MT6835-PERFBooster: mostly writes settings this phone ignores, caps the screen at 90 Hz, turns off the loud-volume warning, and recompiles every app at each boot. Skip.
- MT6835 Optimizer: a cooling and battery tweak, not a speed boost. It makes the processor ramp up more slowly and turns off a graphics boost. Its Action button also closes all apps and deletes everything in `/data/local/tmp`. Skip the module.

### PS2 emulator (phone #1)
- ARMSX2 3.0.5 is installed and the MaliSX2 0.7.3 driver zip is in Download. Still needs a PS2 BIOS and games from Brad, then the driver picked in ARMSX2's custom GPU driver setting. Not run yet.

### Weekly scan
- Cron `8d6156676017`, Mondays 9 AM, texts Brad. Script: `~/.hermes/profiles/jarvis/scripts/moto_watch.py`. It replaced the unlock-only watch, whose 2026-12-21 run declined to do the research.

## crDroid options (researched 2026-12-22, nothing flashed)

**Do not sideload the native crDroid ROM on phone #1 as it is.** Phone #1 runs firmware -4-2 on slot A, and all 20 slot B firmware partitions the developer lists are empty. He says that will brick the phone and he knows of no recovery. Phones #2 and #3 have not been checked.

- **Native ROM (Gavin-Guiii, crDroid 13.2, Android 17):** made for this exact phone. Has Google apps, FM radio, eSIM app, camera-hole fix, a charge limit setting and updates in Settings. VoLTE and Wi-Fi calling are not tested in depth. Needs stock -4-7 on both slots, then the modem unlock redone. Replaces the kernel, so g8fix may need rebuilding and Turbo needs retesting. One outside user reports it running on -4-2 by hand-flashing slot B through fastbootd. https://github.com/Gavin-Guiii/android_device_motorola_vegas26
- **Generic build (Doze-off, crDroid 13.1, Android 17, 2026-12-02, Google apps version):** flashes to the system partition like the current LineageOS, keeps the stock vendor and kernel, and does not use slot B. First Android 17 build from this maintainer. No report found of it on this phone, but another Android 17 generic build (Infinity-X 4.2) is verified on it. https://github.com/Doze-off/crdroid_gsi_treble/releases
- **Calling, checked inside both builds 2026-12-22:** the native ROM includes Motorola's MediaTek calling app (`com.mediatek.ims`); its developer says VoLTE and Wi-Fi calling "should work" but are not tested in depth. The generic 13.1 image does not include it. Its Treble settings can download one (Install IMS APK for MediaTek R+ vendor), and the file is still online. That route is documented for this phone on Android 16 only, not on Android 17. Do it before signing in to Google.
- **Updates in Settings (native ROM only):** Settings > System > Updater, added 2026-12-19 and marked as a test. Each update goes to the other slot, so both slots need good firmware, and the unlocked modem must be on both. Updates never touch firmware or modem. For root, use Magisk "Install to inactive slot" before restarting. The generic build would need a computer for updates.
- **Native ROM extras found in its code:** single or double tap to wake, lift to wake, face unlock, charge limit, stock Motorola camera. Blur is off because the graphics chip stutters. Written with AI help; five releases between 2026-12-18 and 2026-12-22.
- **Generic build known bug:** Wi-Fi hotspot, per its release notes.
- A LineageOS 24 (Android 17) generic build restart-looped on phone #1 on 2026-11-30. Brad's 2026-12-20 rule is spare phone first, no wipe.
- **Native install, brick check 2026-12-22 (nothing flashed):** ROM `crDroid-13.2-gapps-20261222` downloaded and unpacked on the G14 (`tools/moto-pod/dist/crdroid`), all 9 images match the hashes in its payload. It contains no firmware, vbmeta or dtbo.
  - Phone #1's boot record: slot A good, slot B still marked bootable (7 tries, not successful) while its firmware is empty. Repeated failed boots of A could therefore fall through to an empty B. No public, demonstrated dead-phone rescue was found for this exact model.
  - Do NOT sideload the zip: it installs to B and switches to it. The two preloaders also differ. Static strings in the phone's preloader mention rolling back to A when B's LK is invalid, plus an emergency download mode; those are promising code evidence, not a tested rescue guarantee.
  - Lower-risk route, still unapproved and unrehearsed: write the ROM's images to slot A by USB, never switch slots, leave preloader, lk, tee and modem on A alone. Needs matching vbmeta and a full wipe. Only outside report (repo issue #1) is on -4-2 firmware but uses slot B.
  - Optional safety step: jimmielin's reviewed `copy-firmware-to-other-slot.sh` fills empty B. It writes lk/tee/modem-related images to B, so it needs a separate explicit exception to the firmware-write rule; its fallback benefit is unproven.
  - Fresh backup of phone #1: 34 selected partitions, all hashes match, at `backups/[serial]/pre-crdroid-20261222`. It is not a complete firmware backup and excludes super, userdata, connsys_gnss_a and connsys_wifi_a.
  - **Correction: a full stock super backup already exists.** `backups/[serial]/temp-root-20261130/super.img` is 11,475,615,744 bytes; its SHA-256 was rechecked on 2026-12-22 as `961fd69f3bd3ce8906ec449075af82383f49a38fc4ab882b67e2e283846ffcce`, matching the original manifest. This can support a STOCK restore while fastboot/fastbootd works; it does not preserve the current GSI, apps, accounts or eSIM state.
  - The model-exact stock -4-7 package was inspected remotely: 56 entries, including firmware and sparse super chunks, but no signed Download Agent, auth file or blankflash. It is a fastboot restore source, not a dead-preloader rescue. A paid exact-model blankflash is advertised elsewhere, but the seller has mixed reviews and no verified phone #1 success; do not count it as insurance.
  - ROM vendor is stock -4-7; phone #1 is -4-2. Of 34 compared Trustlet/DRM files, 30 differ and 4 match. PIN, fingerprint, keystore and calling compatibility remain unresolved.
  - Next gate: with phone #1 powered off and USB-connected, first run mtkclient `gettargetconfig`, then `printgpt` in stock mode with its own backed-up preloader AND an explicit `--loader mtkclient/Loader/MTK_DA_V6.bin`. Source check: `gettargetconfig` only initializes the preloader and reads flags; the explicit loader is required because a protected preloader with no loader can enter a bypass path even in stock mode. The `printgpt` command uploads the specified loader to RAM and reads the partition table, with no storage write. The tool is staged on the G14 and has not completed a phone test. If the exact phone rejects the loader, stop; no crDroid flash.
- **Target is phone #1 per Brad on 2026-12-22.** The earlier phone-#2-first wording is superseded only for target selection. No unlock, flash, slot activation, B-slot firmware copy or wipe has been approved.

## OS update status (2026-12-20)

- Current OS on all converted phones: **MisterZtr LineageOS-23.2-20260524-GAPPS-EXT4-GSI** (Android 16, May 2026 security patch). MisterZtr has posted nothing newer — ~7 months behind on security fixes.
- No iPhone-style OTA exists for these GSI builds; every update is a manual flash.
- Options found:
  - Deep865 LineageOS 23.2 **microG** 2026-11-18 (has `com.mediatek.ims` VoLTE) — but switching GAPPS→microG means a **full wipe**. Brad rejected that.
  - **3Rr0rExE404/LineageOS_gsi LineageOS 24.0 (Android 17)** GAPPS ext4 (bgN4), latest 2026-12-15 — continues MisterZtr's build and says **dirty flash from 23.2 is supported** (keeps apps/data). Risk: nobody has reported it on vegas26; VoLTE/data unproven.
  - kkhunter2/lineage_gsi 23.2 GApps (MindTheGapps) 2026-10-16 — different GApps package, dirty flash untested.
- **Brad's decision (2026-12-20):** hold. No wipe. When ready: dirty-flash test on the spare phone first, then main phone if calling works.
- **Reminder cron** `13db10adc9f6` runs 2027-01-03 10:00 PT (one-shot, research-only, delivers to the Bighelp app): rechecks whether anyone has run LOS 24 / Android 17 on vegas26 with VoLTE, and for any new MisterZtr build. Fact #1014.

## Community landscape (researched 2026-12-20)

- The $29.88 Walmart Straight Talk deal (after ETA Prime's video) made it a popular **Wi-Fi-only emulation handheld** — Reddit users buying 4–5 as Christmas gifts; runs up to N64/Dreamcast/PSP, some PS2/GameCube. Other uses: bedside distraction-free device, offline music/media player, cheap backup/gig-work phone.
- Public root/unlock guides: parsimo2010 (Wi-Fi + Magisk, Test DPC), jesussaves-dev (Val Protocol), Deep865 (full kit), derpasticous/vegas26-gsi (first VoLTE on GSI — our method's base).
- Our differentiator: modem carrier unlock + VoLTE + automated multi-phone conversion script (3 phones) + PC streaming over Tailscale. Among the furthest along in public, not unique on any single piece.
- Improvement backlog: (1) security update test on spare phone; (2) partition backup + one-page recovery sheet for the brother's phone; (3) prove Epic-game streaming and TV casting before he relies on them; (4) build automatic second-brain capture.

See also [[Game Streaming Setup]].

## crDroid project status (as of 2026-12-23)

Work since 2026-12-22 evening, targeting phone #1. **Nothing has been written to the phone — all verification and research.**

- **Custom TEST2 OTA built and triple-verified** (G14): the maintainer's crDroid 13.2 20261222 payload with the vendor partition swapped to phone #1's own stock -4-2 vendor, re-signed with our own OTA key. Payload `98b70ed5…d65b0e`, zip `a0587858…9a64e`. All 9 partitions hash-verified, signature conventions proven against the maintainer's own certificate. It is now only the **fallback** (its -4-2 vendor image); the unmodified 20261222 ROM images are the primary flash set.
- **Four independent review rounds (Opus 5.6 ×3, Fable ×1):** round 1 rejected our first hand-built payload (4 defects, all confirmed against the maintainer's cert); round 2 cleared the rebuilt TEST2; round 3 corrected the vbmeta reading (stock-signed Motorola vbmeta with one byte changed, flags=3, rollback index 5) and settled the route; round 4 (repo-informed) redesigned the install: **fastbootd route after deleting `product_a`** (4.2 GB of dead stock data the GSI never mounts) — which removes the 484 MB space shortfall; update_engine + cert-overlay route dropped.
- **Live phone probes (read-only, 2026-12-23):** slot A active, Magisk root live, bootloader unlocked; slot B confirmed fully blank (all 22 non-preloader partitions zero) except preloader_b (older 20250918 build) and stale system_b extents; super math confirmed; /data has ~84 GB free; both super metadata slots identical.
- **Key plan corrections from the community research (2026-12-23):** the preloader is never written on this model (it lives on the UFS boot LUs — "the riskiest write there is"); slot-B firmware fill via jimmielin's `copy-firmware-to-other-slot.sh` is the community's own remedy for exactly this phone's one-populated-slot state, and it includes the patched LK; automatic B↔A fallback is now **firsthand-confirmed** on this model (a failed boot fell back after ~200 s between populated slots); the phone can vanish from USB during a bootloop (replug recovers); `fastbootd` can't see vbmeta (bootloader-mode flashes only); never `fastboot -w` (recovery format only); FRP — remove Google accounts + screen lock before any future wipe; the phone's only line is a data-only eSIM, so a voice SIM is needed before calls can be tested.
- **OTA answer (verified inside the 20261222 images):** the flashed build trusts the maintainer's certificate and reads his update feed natively — future maintainer OTAs will be offered and should install on our -4-2 base; the first OTA overwrites slot A (the GSI). fastbootd per-partition install delivers the same result as the official sideload (same nine images, no extra steps the route would miss).
- **Authoritative current plan (HOLD, 2026-12-23 18:08):** `/Users/bradleybishop/.hermes/plans/2026-12-23_180824-vegas26-crdroid-consolidated-hold.md`. The December 22 seventeen-step document is historical research, not an executable runbook. **Device history PDF:** `Phone 1 - device history 2026-12-23.pdf` in this folder.
- **Still NO-GO for any write.** Next gates: post preloader questions on GitHub/XDA, prove USB fastboot + fastbootd from slot A, then Brad's explicit go for each write step.
- **Later XDA pages archived:** [[Sources/XDA later pages - archive index.md|7 forum pages / 89 posts]] with canonical post links. Source correction: the `fastboot boot` limitation is in the recovery capture, not Valhalla.
- **XDA thread research (Brad supplied PDF captures, 2026-12-23 evening):**
	- **Two public soft-brick cases, neither recoverable, neither our failure shape:** (1) tsscats — patched LK to *both* slots while **bootloader still locked** → no fastboot/BROM; mtkclient can't reach it; needs a Motorola-signed MT6835 Download Agent nobody has published (unanswered since Nov 28). (2) abhi82 — same shape on a **-4-9** locked unit; readback-verified LK still bootloops. Both locked-bootloader cases; phone #1 is unlocked with verified matched LK.
	- **Root window / LK rule (phvntvm):** lk.img must match **both** max-ever and current firmware; -4-2/-4-3/-4-7 supported, **-4-9 not** (exploit patched). Phone #1 (-4-2 only, never updated) is the safest possible position.
	- **Slot-B warning origin pinned:** it's RomLord14495's own install note for his LineageOS build ("flash slot B with stock firmware before switching, or you'll brick") — i.e., switching to an *unpopulated* B bricks; it does not condemn writing B firmware. Matches our plan exactly.
	- **Alternative ROM exists:** RomLord14495's LineageOS 24.0 UNOFFICIAL-vegas (Android 17) — confirmed **booting on a Straight Talk XT2617V** (kxrmajui38) after slot-B fill, with camera/euicc fixes documented. Backup option if crDroid disappoints; caveat: he quits Motorola dev in January.
	- **Platform facts confirmed:** `fastboot boot` does NOT work on these devices (recovery must be flashed to vendor_boot — validates our OrangeFox-in-vendor_boot_a); **no blankflash exists** for vegas (no hard-brick rescue source); our OrangeFox R12.0 is the community's recovery of choice for the family; the stock -4-2 firmware zip is now publicly shared (jaycomma) as an extra restore source.
	- Question list addition: ask RomLord14495 the basis of his slot-B warning and whether his vegas26 build supports the -4-2 base; watch the DA-file threads for a rescue tool.
- **Thread capture PDFs (full files):** `Sources/` in this folder —
	- [[Sources/XDA 4809158 - WalMart Special Root modem unlock Q&A.pdf|XDA 4809158 — WalMart Special root/modem-unlock Q&A]] (brick case #1: tsscats, both-slot LK while locked; RomLord14495's slot-B warning; BuckNut82 -4-7 confirmation)
	- [[Sources/XDA 4797906 - Valhalla Motorola MediaTek Bootloader Unlock tool.pdf|XDA 4797906 — Valhalla bootloader-unlock tool]] (tool thread; keep patched LK, never restore stock; fastboot boot removed on this platform)
	- [[Sources/XDA 4810679 - 4-2 stock firmware found thread.pdf|XDA 4810679 — -4-2 stock firmware found]] (public -4-2 zip; LK-match rule phvntvm; root window -4-2/-4-3/-4-7, not -4-9; brick case #2: abhi82)
	- [[Sources/XDA 4799348 - TWRP-OrangeFox recovery G Play-Power 2026.pdf|XDA 4799348 — TWRP/OrangeFox recovery thread]] (no fastboot boot on these devices; recovery must be flashed to vendor_boot; feature list our plan relies on)
	- [[Sources/XDA 4801191 - UNOFFICIAL LineageOS vegas26 build thread.pdf|XDA — UNOFFICIAL LineageOS vegas26 build]] (RomLord14495's Android 17 ROM, confirmed booting on a Straight Talk XT2617V; no blankflash for vegas)
	- [[Sources/XDA - STOCK FIRMWARE moto g play 2026 nevada XT2615-1 Xfinity+RETUS, keep-radio flash.pdf|XDA — STOCK FIRMWARE nevada (G Play 2026) Xfinity+RETUS]] (sibling-device firmware collection: full zips + 45 MB base-images pack + keep-radio flash script; nvdata warning; rollback-protection note)
- **Nevada stock-firmware thread rules (applies to our plan, AtoZ0to9, Nov 15):**
	- **Never erase/flash nvdata, nvram, protect1/2, persist, proinfo, seccfg or frp** on MediaTek Motos without your own backup — nvdata holds radio/calibration data; wiping it is the likely cause of "no signal / no IMEI / RIL broken" reports. Our plan's flash set touches none of these (jimmielin copy script covers firmware boot-chain partitions only).
	- **Anti-rollback is real on these builds:** never flash an older build than the phone has — validates our "ROM must not move rollback index below 5" check.
	- **Fastboot still working = the bootloader parts (preloader, lk, tee) are fine** — a fastboot-level unbrick never needs those; a phone stuck at "MediaTek PreLoader" only is a BROM-level brick, not fixable from fastboot. Matches our recovery assumption.
	- For root on these devices, **only init_boot matters** (patch it, flash it) — matches how phone #1's permanent root was done.
