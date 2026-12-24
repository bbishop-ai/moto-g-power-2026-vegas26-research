> **SUPERSEDED — historical research only.**  
> The authoritative current document is `HOLD-PLAN.md` in the repo root.  
> Do not use the step-by-step instructions in this file; they contain superseded  
> statements about lock state, vbmeta, OTA, LK, and rollback procedures.

---

# vegas26 crDroid Recovery Gate Implementation Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Determine whether a safe recovery path can be evidenced for phone #1 before considering any native crDroid write. This plan cannot prove recovery from a damaged preloader/LK.

**Architecture:** Capture the exact device's low-level read/security evidence while healthy, verify stock restore artifacts and their compatibility limits, then independently review the proposal. The native ROM developer requires stock -4-7, both slots' matching firmware/preloaders and a normal install path; this slot-A-only proposal intentionally departs from those prerequisites and is therefore unproven. No OTA sideload, slot activation, firmware write, erase or ROM flash belongs to this gate.

**Tech Stack:** G14 Windows, mtkclient V2.1.4 source, isolated Python 3.11 venv, Android platform-tools 35, SHA-256 manifests, phone #1's own preloader.

---

## Binding scope

### In scope
- Phone #1 only, serial `[SERIAL-PHONE1]`, XT2617V / vegas26.
- Powered-off USB security-flag and partition-table reads.
- Hash verification and restore-command preparation.
- Independent adversarial review after the read result is known.

### Deferred
- Buying or using an exact-model blankflash if the free loader is rejected.
- Copying firmware to slot B; this needs a separate explicit exception.
- Backing up or preserving current apps/accounts/eSIM/userdata.
- Any native-ROM installation, format, wipe or slot change.

### Out of scope
- Other phones.
- Exploit/security-bypass modes, autodetected loaders, write/erase/reset commands.
- Claims of guaranteed recovery from a damaged preloader or LK.

## Verified current state

- Phone #1 is healthy on LineageOS 23.2, active slot A; preloader/LK/modem remain in place.
- Slot B is not a valid fallback: several logical B partitions are empty, while `system_b` still has allocated extents and `preloader_b` is populated. It is flag-bootable/not-successful. The preloader contains two opposite-slot LK-invalid strings ending "for a/b recovery by manual"; neither establishes automatic rollback, and the empty-B assumption must never be described as complete.
- The ROM developer's published prerequisites are stock -4-7, the matching -4-7 preloader in both slots, and populated B firmware. Phone #1 fails those prerequisites (-4-2, mismatched/unknown B state); no exact evidence validates the proposed departure.
- Selected backup: `C:/Users/Jarvis/tools/moto-pod/backups/[SERIAL-PHONE1]/pre-crdroid-20261222/`; 34 selected images, all three-stage hashes matched. It is not a complete firmware or data backup.
- Full STOCK super: `C:/Users/Jarvis/tools/moto-pod/backups/[SERIAL-PHONE1]/temp-root-20261130/super.img`, 11,475,615,744 bytes. Re-hashed 2026-12-22 as `961fd69f3bd3ce8906ec449075af82383f49a38fc4ab882b67e2e283846ffcce`, matching the original manifest.
- Native ROM: `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/rom.zip`, SHA-256 `454c47e264db73270547dcd423349e9a7c4a2523f6b87880eb7a6b8c62ae862c`; nine payload images reconstructed and metadata-verified.
- ROM vendor is -4-7; phone #1 vendor is -4-2. Of 34 compared Trustlet/DRM entries, 30 differ and 4 match.
- The exact-model stock -4-7 zip has no Download Agent, auth or blankflash. Its XML targets CID 0x0032 while phone #1 reports CID 0x33; compatibility is unverified. The vendor restore recipe also flashes GPT/preloader/LK/TEE/modem and erases nvdata/userdata, so it is NOT an approved or safe restoration procedure for this phone. No public exact-model dead-phone rescue was demonstrated.
- The old full-stock backup comes from -4-2. A same-model field report documents a rollback-index-5 image failing on a device whose index had risen to 7. The ROM's effect on phone #1's stored rollback index is unverified; the backup must not be described as a guaranteed bootable restore.
- Tool staged at `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/mtkclient/`; venv at `dist/crdroid/mtkvenv-win/`; own preloader at `dist/crdroid/preloader.bin`.
- mtkclient source check: `gettargetconfig` performs preloader initialization and flag reads. For DA commands, `--stock` alone is insufficient; an explicit `--loader` is mandatory because protected-preloader autodetection can enter `bypass_security()` even in stock mode.

### Task 1: Capture the healthy-phone baseline

**Objective:** Record the identifiers and hashes against which the low-level probe will be judged.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/probe/target-config.txt`
- Create: `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/probe/printgpt.txt`
- Read: `C:/Users/Jarvis/tools/moto-pod/backups/[SERIAL-PHONE1]/pre-crdroid-20261222/manifest.txt`

**Steps:**
1. Confirm phone #1 is the intended unit from its live Android serial before disconnecting it.
2. Charge/confirm adequate battery, then have Brad power it off and connect its USB cable to the G14.
3. Record Windows USB enumeration without binding or installing a new driver unless separately approved.
4. Start no background poller and run only the bounded commands in Task 2.

**Exit gate:** the phone is powered off, connected to the G14, and no ROM/flash command has run.

### Task 2: Read security flags without a DA upload

**Objective:** Learn the exact unit's SBC/DAA/SLA state before uploading any loader.

**Command:**
```bat
cd /d C:\Users\Jarvis\tools\moto-pod\dist\crdroid\mtkclient
..\mtkvenv-win\Scripts\python.exe mtk.py gettargetconfig --stock --preloader ..\preloader.bin > ..\probe\target-config.txt 2>&1
```

**Expected:** a bounded result identifying MT6835/hw_code 0x1209 and explicit target security flags, or a transport/timeout failure.

**Stop conditions:** unexpected command behavior, repeated reconnect loops, a request to crash/bypass the device, or no trustworthy USB identity. Do not improvise a bypass.

### Task 3: Attempt the pinned read-only GPT probe

**Objective:** Determine whether the exact phone accepts the generic V6 loader and permits storage reads.

**Entry condition:** Task 2 produced a trustworthy exact-device connection.

**Command:**
```bat
cd /d C:\Users\Jarvis\tools\moto-pod\dist\crdroid\mtkclient
..\mtkvenv-win\Scripts\python.exe mtk.py printgpt --stock --preloader ..\preloader.bin --loader mtkclient\Loader\MTK_DA_V6.bin > ..\probe\printgpt.txt 2>&1
```

**PASS:** loader upload succeeds and a plausible GPT matching phone #1 is printed.
**FAIL-STOP:** signature/auth rejection, echo mismatch, unsupported security state or unreliable transport. No retry with patches, exploits or random DAs.

### Task 4: Prove a real partition read

**Objective:** Go beyond a successful handshake and read a small partition without modifying storage.

**Entry condition:** Task 3 PASS only.

```bat
cd /d C:\Users\Jarvis\tools\moto-pod\dist\crdroid\mtkclient
..\mtkvenv-win\Scripts\python.exe mtk.py r misc ..\probe\misc-lowlevel.img --stock --preloader ..\preloader.bin --loader mtkclient\Loader\MTK_DA_V6.bin > ..\probe\read-misc.txt 2>&1
certutil -hashfile ..\probe\misc-lowlevel.img SHA256
```

Compare size and hash with the selected backup. A changed `misc` hash can reflect normal slot metadata changes; inspect it rather than treating a mismatch alone as corruption. The required proof is a complete, correctly sized low-level read.

### New hard gate before any restore draft

**Critical boundary:** A low-level read proves neither that a loader may write nor that a restored image will boot. The historical backup's rollback index, CID compatibility, and exact restore image set must be established before drafting any restoration procedure.

### Task 5: Freeze the result and prepare—not run—the stock restore

**Objective:** Convert the probe outcome into an explicit go/no-go record.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/probe/RESULT.md`
- Create: `C:/Users/Jarvis/tools/moto-pod/dist/crdroid/RESTORE-STOCK-DRAFT.cmd`

**Steps:**
1. Rehash the stock `super.img` immediately before drafting the restore.
2. Record fastboot/fastbootd version and live `getvar` support only when the phone is deliberately booted to those modes later.
3. Do NOT draft or run restoration until rollback-index and CID compatibility are independently established. In particular, never restore old `seccfg`, `frp` or `misc` by default; they are stateful, not generic calibration images.
4. If a later independent review clears a candidate restore set, label it DRAFT/UNREHEARSED. It would restore stock, not the current GSI, apps, accounts or eSIM state.
5. If Tasks 2–4 fail, write `NO-GO: no exact-unit low-level read path`; if they pass, write only `PARTIAL: read path evidenced, write/boot restore still unproven`. Do not draft an install.

### Task 6: Independent adversarial review

**Objective:** Review the actual probe evidence and the proposed slot-A-only procedure before any flash approval.

**Reviewer:** `reviewer`, with the probe logs, manifests, ROM inventory and `moto-pod-automation/references/native-rom-crdroid.md`.

**Required verdict:** READY / READY_WITH_FIXES / NOT_READY, with explicit treatment of:
- Empty slot B and retry/fallback behavior.
- The exact read probe's limitations; read success is not write success.
- Fastboot vs dead-preloader recovery.
- vbmeta/dtbo handling omitted by the ROM package.
- -4-2 versus -4-7 Trustlet/DRM compatibility.
- One-boot failure handling and the stock-restore boundary.
- No hidden bypass, autodetected loader, firmware write or slot activation.

### Task 7: Present a separate execution decision

**Objective:** Keep research approval separate from destructive approval.

Report the read result, reviewed restore boundary and remaining compatibility risks. Ask separately for:
1. Whether to proceed with a detailed A-only installation plan if the gates passed.
2. Any slot-B firmware-copy exception; default NO.
3. Any blankflash purchase if the generic loader failed; default NO purchase.
4. The required wipe; default NO wipe.

## Acceptance criteria for this recovery-gate plan

- Exact-device security flags captured or a clean FAIL-STOP recorded.
- GPT and one small partition read verified, or a clean FAIL-STOP recorded.
- Existing stock super hash revalidated.
- No storage write, erase, reset, exploit, flash, slot activation or wipe performed.
- CID, rollback-index and restore-image compatibility are evidenced before any restore procedure is drafted.
- The developer's -4-7 / populated-B / matching-preloader requirements are met or an exact-model alternative is independently proven.
- Independent review completed before any native-ROM execution plan is approved.
- Final user message states plainly whether the read path is evidenced, whether recovery is still unavailable, and that preloader/LK recovery is never proven by this plan.

## Open questions before execution

- Brad must physically power off phone #1 and connect it to the G14 for Tasks 1–4.
- If the pinned generic loader is rejected, does Brad want to investigate/purchase the unverified exact-model blankflash? No purchase is authorized here.
- No approval exists for a ROM flash, full wipe, slot-B firmware copy or any firmware write.
