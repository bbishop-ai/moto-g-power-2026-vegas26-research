# vegas26 crDroid — consolidated HOLD plan

> **For Hermes:** This is the authoritative project plan as of 2026-12-23 18:08 PST. It is a HOLD/gate document, not an executable flashing script. Do not dispatch implementation or perform device writes from this file. Any future write requires a separate reviewed execution plan and Brad's explicit approval.

## Goal

Preserve a working slot-A system and verified recovery assets while determining whether crDroid on slot B can ever be installed with a demonstrated way back. Basic root/custom Android already exists; crDroid and OTA are optional improvements, not a reason to accept an unbounded brick risk.

## Current state

- Phone 1 is the expected XT2617V, currently on slot `_a`, Android 16, build display `BP4A.251205.006`, with the existing LineageOS GAPPS GSI and root.
- Physical-SIM/VoLTE operation is not validated. Do not call the current setup a proven daily driver.
- December 22 backup: 34/34 images match the saved manifest. The stock `super.img`, original ROM, and TEST2 package also match their recorded hashes.
- Hash matches prove integrity only. No stock restore, slot-B boot, slot fallback, crDroid boot, or OTA has been demonstrated on this unit.
- The existing phone-conversion automation passes its offline self-test 59/59. That does not validate the separate crDroid concept.
- Touch panel ID read from phone 1: `77600`; local device documentation identifies this as ILITEK. No recovery image has been booted to test it.
- The seven previously missing XDA pages are archived in the vault under `02 Projects/Moto Pod vegas26/Sources/`, indexed by `XDA later pages - archive index.md`.

## Binding decisions

1. **HOLD all device writes.** No flashing, wiping, slot switch, reboot-to-bootloader/recovery, relock, or low-level write is authorized.
2. **Keep the current slot-A GSI.** Do not replace a functioning custom system merely to satisfy an unfinished crDroid plan.
3. **OTA is out of scope.** Remove it from acceptance criteria. A later maintainer build uses a different vendor approach, and maintenance continuity is uncertain.
4. **Do not write LK or preloader in the next iteration.** Walmart post #22 documents a fastbootless/BROMless boot loop after a patched `lk_a` write on `-4-9`. Different preconditions, but sufficient reason to avoid optional LK risk here.
5. **Do not bypass preflash validation.** AIK repacking and older-Magisk workarounds in the thread are community claims, not approved procedures for this unit.
6. **Never relock on a GSI/modified boot chain.** Do not use a lock-property value as proof of lock state.
7. **Do not use `fastboot -w` as a recovery strategy.** Factory reset erases user state and is not a substitute for a tested rollback.
8. **Do not assume OrangeFox is a rollback.** Recovery post #84 reports restore crashing at `product_image`; touch and fastbootd behavior are variant/build dependent.
9. **vbmeta documentation:** the earlier `0x14C…`/one-bit statement is superseded by the later `0x03`/one-byte correction. Any future execution plan must restate the current values from verified artifacts, not copy the old sentence.
10. **Verification must not require `cmdline orange`.** The existing phone-2 runbook documents missing `androidboot.*` cmdline values on this kernel; use `/proc/bootconfig` where applicable and explicit functional checks.
11. **The current GSI is GAPPS, not microG.** Live Play Store and Google Play Services package presence confirms this. Do not base VoLTE assumptions on the old microG sentence.

## Evidence that changes the risk model

- [Walmart #22 — patched LK, no fastboot/BROM](https://xdaforums.com/t/4809158/post-90867951): full backups did not solve the absence of a signed MT6835 DA/recovery channel.
- [Recovery #84 — restore crash](https://xdaforums.com/t/4799348/post-90829415): custom recovery touch success did not produce a successful full restore.
- [Recovery #79 — FocalTech variant](https://xdaforums.com/t/4799348/post-90818561): same-model hardware revisions need different recovery drivers.
- [LineageOS #21 — positive functionality report](https://xdaforums.com/t/4801191/post-90839945): useful evidence for another build, not TEST2 validation.
- [Valhalla #30 — exact-build unlock report](https://xdaforums.com/t/4797906/post-90841568): supports the earlier unlock window only.
- [Xfinity wrong-boot #18 — unverified no-auth/no-DA recovery claim](https://xdaforums.com/t/4800225/post-90732404): a sibling-model poster claims a preloader crash followed by stock restoration with mtkclient, but provides no command, logs, or vegas26 reproduction. This is a Gate 2 research lead only, not a recovery path. Full context and other dead ends are archived in the vault's `XDA supplemental sweep - recovery leads and dead ends.md`.
- **GitHub recovery source review:** Deep865's exact-device recovery tree includes ILITEK firmware/display modules, but its public self-test requires `productinfo == ft8725` and a loaded FocalTech module; Brad's `77600` unit would fail that touch gate. The self-test checks backup-directory presence, not a full logical-partition restore. Do not treat the advertised 17/17 as applicable to this phone.
- **Third-party A/B drill:** fergatronanator's action log documents a successful slot-B stock boot on another XT2617V after parity preparation, plus recovery from an incident caused by stale `-4-2` images. It is a reference for spare-device rehearsal, not validation of Brad's slots.
- **Slot-B population warning:** Gavin-Guiii's LineageOS 24 README reports 20 empty slot-B partitions after a stock slot-A flash. An existing slot letter is not a recovery path; matching populated slots and preloader must be proven.
- **Radio research:** derpasticous's exact-device GSI guide documents a reported VoLTE/QCI-1 path and a full-GApps IMS/RCS section. It is reserved for a later approved physical-SIM test; no telephony settings or packages were changed.
- **DSU (Dynamic System Updates) path identified — lower-risk alternative to `super` flash:** aosp-academy project (jim-wyatt/aosp-academy) boots Android 17 GSI from files in `/data` without touching slots, `init_boot`, recovery, or `super`. Requires only: persistent root (already done), ADB, and ~9 GB free in `/data`. Going back to stock is one command + reboot. Tested on two `-4-2` XT2617V units. **This should be evaluated as the Gate 3 / Gate 4 test vehicle before committing to any `super` flash.**
- Full custom ROM landscape in vault `CUSTOM-ROM-LANDSCAPE.md`: AOSP family works (LOS 23.2, Infinity-X 4.2 verified; Voltage/AOSP 16/SuperiorOS expected); MIUI family confirmed broken; no device-specific ROMs (crDroid/PixelOS/etc) exist for this device.
- **2026-12-23 evening internet sweep (8 findings):** (1) Lenovo MT6835 DA fails `DAA_SIG_VERIFY_FAILED` on Motorola units — independent Hovatek confirmation; (2) Pandora Tool 10.4.0 claims MT6835/Motorola DA packages (server-only paid tool, no public file, no community brick-rescue report); (3) exact pstore trace for `enablefilecrypto_failed` documents why `fastboot -w` breaks crypto; (4) wrong FocalTech `.ko` in earlier builds (412KB fails `ENODEV`; fix uses stock 234KB module from `vendor_dlkm`); (5) preloader confirmed on UFS boot LUNs `sda`/`sdb` 4 MiB each; (6) OrangeFox 14.1/16.0 bootloop confirmed + size-limit violation on this A16 vendor (12.1/R12.0 only); (7) exact no-service diagnostic commands and logcat filter; (8) shade-clock fix `adb shell settings put system statusbar_extra_padding_top 8`. All in vault `NEW-FINDINGS-2026-12-23.md`.

Full context is preserved in the vault's `XDA later pages - archive index.md` and its seven linked source notes.

## Gates before any new execution plan

### Gate 1 — Documentation (completed 2026-12-23)

- Archive all seven missing pages. **Done: 7 files, 89 posts.**
- Replace competing runbooks with this HOLD document. **Done.**
- Keep the December 22 plan as historical research only; do not execute its old 17-step block.

### Gate 2 — Strictly read-only engineering (not yet approved as a separate work order)

Allowed: host-side image/DTB/module inspection, hashes, manifests, existing logs, ordinary ADB property/sysfs reads, and source research.

Not allowed without separate approval: rebooting, entering fastboot/recovery, writing phone files, installing packages, changing settings/slots, flashing, erasing, locking, or testing a recovery image on the phone.

Required outputs:
- Determine whether the exact candidate recovery image contains the ILITEK `77600` driver/firmware path. **Partial answer from source review:** Deep865's public tree contains ILITEK firmware/display modules, but its self-test explicitly accepts only `ft8725` and a loaded FocalTech touch module. It is not validated for Brad's panel and must not be flashed unmodified. Apply the same source/self-test review to any other candidate.
- Identify a concrete signed low-level recovery route for this exact unit, or record that none is available.
- Map every proposed future write to slot-A, slot-B, shared boot, or userdata impact.
- Resolve preloader/slot-fallback uncertainty with evidence, not the word “moot.”
- Investigate the sibling-model claim in XDA thread 4800225 post #18: obtain the exact `mtkclient crash` command, logs, chipset/build, and restore scope. Do not test it on phone 1; any experiment belongs on spare same-family hardware after the procedure and attached tooling are audited.
- **`fastboot flash super` requires bootloader (non-userspace) mode**, not fastbootd — fastbootd returns "No such file or directory". Takes ~4.5 minutes for 11.5 GB. Source: Deep865 guide (confirmed on XT2617V).
- **`fastboot flash init_boot` is rejected by this unit.** Must use `dd` from recovery to `init_boot_a`. Source: fergatronanator handoff + Deep865 guide.
- **Parity drill procedure for Gate 3:** copy firmware from live good slot to target slot using `copy-firmware-to-other-slot.sh`-style logic before flashing. Never copy from pre-swap offline backups. Stale `-4-2` images caused a real slot-A boot failure on the reference XT2617V unit; it recovered using live slot-B `-4-3` copies without BROM tools.

### Gate 3 — Recovery proof

Do not use phone 1 as the first recovery experiment. Prefer spare/test hardware. A recovery claim must include an actual restore or slot fallback, not just a booted recovery or hash match. The fergatronanator handoff provides a third-party A/B drill to study: it required exact-build images and parity correction, and stale `-4-2` images caused a real boot failure. Reproduce only with matching populated slots; never assume an empty slot B is safe.

### Gate 4 — Execution design

Only after Gates 2–3: write a new step-by-step execution plan with exact artifact hashes, per-step failure handling, rollback rehearsal evidence, and functional acceptance criteria. Obtain Brad's approval before any write.

## Current recommendation

Pause crDroid on phone 1. The next valuable work is Gate 2 read-only analysis. If a signed recovery route and tested rollback cannot be established, leave the current GSI in place and treat crDroid as research rather than a deployment target.

## Superseded documents

- `/Users/bradleybishop/.hermes/plans/2026-12-22_153658-vegas26-crdroid-adapted-with-ota.md` — historical research; contains superseded microG, vbmeta, OTA, LK, and verification statements.
- G14 `C:\Users\Jarvis\tools\moto-pod\work\crdroid-build\plan4\PLAN4.md` — short research summary, not an execution runbook.
- G14 `docs/PHONE2-RUNBOOK.md` — existing conversion reference for a different phone/procedure; do not confuse its 59/59 self-test with crDroid validation.
