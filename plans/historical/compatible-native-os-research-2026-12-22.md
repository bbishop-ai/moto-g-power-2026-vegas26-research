> **SUPERSEDED — historical research only.**  
> The authoritative current document is `HOLD-PLAN.md` in the repo root.  
> Do not use the step-by-step instructions in this file; they contain superseded  
> statements about lock state, vbmeta, OTA, LK, and rollback procedures.

---

> SUPERSEDED 2026-12-22 by 2026-12-22_153658-vegas26-crdroid-adapted-with-ota.md. Do not execute.

# vegas26 Compatible Native OS Rebuild Plan

> **For Hermes:** Use subagent-driven-development skill to implement this plan task-by-task.

**Goal:** Build and validate a native, device-specific Android OS for phone #1's exact XT2617V / `vegas26` -4-2 firmware baseline, preserving the carrier-unlock modem and avoiding unproven -4-7 / empty-slot-B crDroid assumptions.

**Architecture:** Do not rebuild Android 17 crDroid first. Its maintainer requires -4-7, matching preloaders and populated B firmware; phone #1 has none of those prerequisites. Instead, establish a reproducible Android 16 / LineageOS 23.2 native base derived from the exact -4-2 stock backup, then selectively port only the crDroid-style features Brad actually wants. The build is a host-only deliverable until separate flash approval; it is not a rescue mechanism.

**Tech Stack:** LineageOS 23.2 / Android 16 sources, exact `W1WEOS36.48-22-3-3-4-2` proprietary blobs from phone #1's archived stock images, existing `jimmielin` MT6835 device/vendor/kernel sources as references, Android build system, AVB tooling, static image inspection, G14 build storage.

---

## Decision record

### Recommended route

Build a native Android 16 compatible OS first, not a new Android 17 crDroid fork.

Why:
- [Certain] Phone #1's current boot chain is -4-2. Its carrier-unlock modem patch is based on that baseline.
- [Certain] Gavin-Guiii's Android 17 crDroid instructions require -4-7 firmware, matching -4-7 preloaders in both slots, and populated B firmware.
- [Certain] The current -4-7 vendor package targets CID 0x0032 while phone #1 reports CID 0x33, and its standard XML procedure touches GPT/preloader/LK/TEE/modem and erases data.
- [Likely] A native Android 16 build based on phone #1's own -4-2 blobs gives the best chance of preserving radio, TEE, fingerprint, PIN/keystore, NFC and eSIM behavior without replacing modem or boot-chain firmware.

### Rejected as current plan

- Install the released Android 17 crDroid on phone #1 now.
- Treat the old -4-2 stock super backup as a guaranteed restore.
- Use the vendor -4-7 XML package as a generic restore procedure.
- Populate B by writing firmware before exact-unit restore behavior is demonstrated.
- Claim that a read-only preloader/DA connection proves any write or boot recovery path.

## Binding safety constraints

- No phone flash, wipe, slot activation, relock, preloader/LK/TEE/modem write, GPT write, `misc` write, FRP/seccfg write, or B-slot firmware copy is included in this plan.
- No automatic host setup, multi-gigabyte Android source sync, or public-repo clone begins until Brad approves execution after review.
- Carrier unlock remains a protected asset: never overwrite `md1img_a`; preserve its current hash in every build/flash manifest.
- A build that passes static checks proves only build/artifact quality, not phone bootability or production readiness.
- A dead preloader/LK recovery guarantee does not exist. Treat fastboot reachability as an operational boundary, not an unbrick guarantee.

## Verified inputs and evidence

- Phone #1: XT2617V, `vegas26`, active A, bootloader string ending `W1WEOS36.48-22-3-3-4-2-36210f`.
- Exact stock backup exists: `C:/Users/Jarvis/tools/moto-pod/backups/[SERIAL-PHONE1]/temp-root-20261130/super.img`, 11,475,615,744 bytes, SHA-256 `961fd69f3bd3ce8906ec449075af82383f49a38fc4ab882b67e2e283846ffcce`.
- Selected pre-crDroid backup exists at `C:/Users/Jarvis/tools/moto-pod/backups/[SERIAL-PHONE1]/pre-crdroid-20261222/`.
- Current modem is carrier-unlock patched and must not be replaced casually.
- Exact upstream reference candidates:
  - `jimmielin/android_device_motorola_vegas26`, branch `lineage-23.2`, last observed commit `2f272f6001fe50e41449dba42c88d4f8f7d6c793`.
  - `jimmielin/android_device_motorola_mt6835-common`, branch `lineage-23.2`, last observed commit `7165604e8239615da71cb0133c5e71f84738b2cf`.
  - `Gavin-Guiii/android_device_motorola_vegas26`, Android 17 branches are reference-only; no direct copy/adoption before security review.
- Existing source evidence is inconsistent across third-party notes: some -4-3 native source builds succeeded on another unit, but this does not validate -4-2 on phone #1. Treat those reports as reference, not a starting truth.

## In scope

- Host-only forensic inventory of the exact -4-2 stock backup.
- Source, blob and build provenance analysis.
- A fresh native Android 16 build workspace, reproducible manifests, static image/AVB validation and feature-port feasibility work.
- A model-specific test matrix and a future phone-session gate.
- Independent review of the build plan and produced artifacts.

## Deferred

- Android 17 native crDroid port.
- Official-looking crDroid branding, updater/OTA or inactive-slot updates.
- B-slot firmware synchronization.
- Any actual flash to phone #1.
- eSIM migration, user-data/app backup and full daily-driver conversion test.

## Out of scope

- Bypassing carrier, bootloader or chipset security.
- Rebuilding/replacing the preloader, LK, TEE, modem, GPT or calibration partitions.
- Promising full recovery from a boot-chain failure.

---

## Phase 0 — Define the product target before build

### Task 0.1: Create the feature contract

**Objective:** Identify which crDroid outcomes Brad wants so the project ports only necessary features instead of importing a mismatched ROM wholesale.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/docs/native-os/FEATURE-CONTRACT.md`

**Contents:**
- Must-have: calls/SMS, LTE data, current SIM unlock, eSIM, NFC, fingerprint/PIN, double-tap wake, G8 controller, Turbo tile, Magisk support.
- Nice-to-have: crDroid visual controls, privacy controls, battery/charge controls, status-bar/customization features.
- Explicitly deferred: updater/inactive-slot OTA, Android 17, vendor firmware update.
- Acceptance metrics: cold boot, five reboot cycles, radio/eSIM/NFC/camera/biometric checks, thermal and battery baseline.

**Exit gate:** Brad confirms the must-have list. No source download or phone action.

### Task 0.2: Choose the base with a written evidence table

**Objective:** Decide Android 16 LineageOS 23.2 base versus stopping the project.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/docs/native-os/BASELINE-DECISION.md`

**Steps:**
1. Compare LineageOS 23.2 source branch requirements to exact -4-2 boot/vendor images.
2. Identify every proprietary blob expected by `proprietary-files.txt` and whether it can be sourced from the archived -4-2 images.
3. Record every dependency on -4-3 or -4-7 as a blocker, not a substitution opportunity.
4. Verdict: `BUILD_16_BASE`, `RESEARCH_ONLY`, or `NO_GO`.

**Exit gate:** `BUILD_16_BASE` only if the blob inventory has no missing boot-critical files and no undocumented firmware-version assumption.

## Phase 1 — Reproducible -4-2 stock source inventory

### Task 1.1: Make immutable input manifests

**Objective:** Prove every source image and partition used by the build comes from phone #1's exact archive.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/input-manifest.sha256`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/input-manifest.json`

**Steps:**
1. Hash the full -4-2 `super.img`, selected boot-chain backups, and current protected modem hash.
2. Record source path, partition name, byte size, SHA-256, stock build string and CID observation.
3. Mark each item `READ_ONLY_BUILD_INPUT`, `PROTECTED_NEVER_FLASH`, or `NOT_A_BUILD_INPUT`.
4. Fail if a filename is ambiguous, duplicated or does not match its manifest hash.

**Validation:** rerun hash job; manifests must be byte-identical.

### Task 1.2: Extract only build-relevant read-only partitions

**Objective:** Produce a mountable, read-only stock source tree without modifying original images.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/extracted/`
- Create: `C:/Users/Jarvis/tools/moto-pod/scripts/extract-vegas26-4-2.py`
- Test: `C:/Users/Jarvis/tools/moto-pod/tests/test_extract_vegas26_4_2.py`

**TDD requirements:**
1. Test rejects an image whose SHA-256 is absent from `input-manifest.json`.
2. Test rejects an extractor output path outside `native-os/extracted`.
3. Implement read-only mapping/extraction with no write capability to the source image.
4. Test that expected `vendor`, `product`, `system_ext`, `odm` and boot-image metadata are catalogued.

**Validation:** compare filesystem type, sparse/dynamic metadata and extracted file count against a generated read-only report. Keep raw source images immutable.

### Task 1.3: Generate blob provenance, not a blind vendor tree

**Objective:** Convert the stock source inventory into a traceable proprietary-blob candidate set.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/blob-provenance.csv`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/BLOB-GAPS.md`

**Steps:**
1. Parse Lineage device/common `proprietary-files.txt` candidates from reference repos.
2. Map each requested path to its exact -4-2 source partition and SHA-256.
3. Separate ordinary APK/HAL/library blobs from firmware, modem, trustlet and calibration components.
4. Block the build if it expects a firmware blob unavailable in the archive or only present in a mismatched release.

**Validation:** every included binary has source partition + source hash + license/provenance note; no `md1img`, preloader, LK, TEE, NVRAM, CID or other protected partition content enters a flashable build package.

## Phase 2 — Source intake and security gate

### Task 2.1: Survey and classify all reusable source blocks

**Objective:** Satisfy research-before-build before any source adoption.

**Building blocks:**
1. MT6835 / vegas26 Android 16 device and common tree.
2. Proprietary-blob extraction tooling and Android build manifests.
3. Feature-layer implementation (settings/customization) to replace desired crDroid features.
4. AVB/image validation tooling.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/docs/native-os/OSS-SURVEY.md`

**Steps:**
1. Search GitTrend then GitHub API using at least two queries per block.
2. Record full repo, commit, license, maintainer activity, intended use and ADOPT/REFERENCE/PATTERN/SKIP decision.
3. Treat no-license repositories as reference-only.
4. Run the public-repo security checkpoint before any clone, package install, vendoring or copy.

**Exit gate:** only security-cleared, pinned sources can enter the workspace.

### Task 2.2: Create a fresh source manifest

**Objective:** Make rebuilds repeatable and reviewable.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/.repo/local_manifests/vegas26-4-2.xml`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/SOURCE-LOCK.json`

**Steps:**
1. Pin every Android/device/vendor/common/kernel repository to a full commit SHA.
2. Put local changes only in a new `vegas26-4-2` device overlay/repository—never edit reference sources in place.
3. Record exact Android build tag, host OS/toolchain revision and Java revision.
4. Make the source-sync script refuse a non-pinned branch name.

**Validation:** clean checkout from manifests reproduces the exact commit list.

## Phase 3 — Build the compatible native base

### Task 3.1: Build configuration smoke test

**Objective:** Fail early on source/blobs/config incompatibility.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/device/motorola/vegas26-4-2/BoardConfig.mk`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/device/motorola/vegas26-4-2/lineage_vegas26_4_2.mk`
- Test: `C:/Users/Jarvis/tools/moto-pod/native-os/tests/test_build_contract.py`

**TDD checks:**
- build configuration asserts `XT2617V` only;
- input manifest requires -4-2;
- output excludes firmware partitions;
- updater/inactive-slot OTA is disabled;
- release name cannot be `crDroid` until it is an upstream-compatible crDroid tree.

**Validation:** lunch/configuration completes without substituting blobs from -4-3/-4-7.

### Task 3.2: Produce a first unsigned development build

**Objective:** Produce host artifacts for structural analysis only.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/dist/<build-id>/`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/dist/<build-id>/BUILD-MANIFEST.json`

**Steps:**
1. Build the native base on G14/WSL only after Phase 2 gate passes.
2. Capture full build logs, toolchain metadata and artifact hashes.
3. Do not generate an OTA, updater payload or any B-slot activation artifact.
4. Do not connect a phone during the build.

**Validation:** build completes; artifacts have reproducible hash manifests and no untracked input sources.

### Task 3.3: Static safety and compatibility analysis

**Objective:** Verify the build's partition set and boot-chain expectations without a phone write.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/dist/<build-id>/STATIC-VALIDATION.md`
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/tools/validate_output.py`
- Test: `C:/Users/Jarvis/tools/moto-pod/native-os/tests/test_validate_output.py`

**Assertions:**
- only allowed build artifacts are emitted: logical partitions and explicitly reviewed boot-facing images;
- no preloader/LK/TEE/modem/GPT/NVRAM/NVDATA/SECCFG/FRP payload is present;
- AVB descriptors, rollback indexes and security patch values are parsed and compared against live phone data before any future test;
- dtbo/vendor_boot kernel/DTB compatibility is documented;
- included vendor/HAL blobs trace to -4-2 manifest;
- no automated updater or `postinstall` can set another active slot.

**Exit gate:** any mismatch is `NO_GO`, not a flash workaround.

## Phase 4 — Port features, not an incompatible ROM brand

### Task 4.1: Convert feature contract to a minimal patch list

**Objective:** Implement only desired user-facing capabilities that are independently buildable on Android 16.

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/native-os/docs/FEATURE-PORT-MATRIX.md`

**Rows:** feature, source/reference, compatibility, required privileged permission, test strategy, risk, accept/defer.

**Rule:** crDroid source is reference-only until license/security review. Do not copy themes, proprietary assets or code without a verified license and provenance record.

### Task 4.2: Implement each approved feature using TDD

**Objective:** Keep feature work isolated from hardware bring-up.

**Files:** per feature, create test first under `native-os/tests/`; patch only the matching overlay/package directory.

**Cycle per feature:**
1. Write a failing host/unit test.
2. Run and capture the expected failure.
3. Implement the smallest compatible change.
4. Run unit/build tests.
5. Update `FEATURE-PORT-MATRIX.md` and source provenance.

**Initial candidates:** status/navigation customization, privacy control UI, charge-limit interface only if stock kernel node exists, and display/wake settings backed by known device support. Do not port updater, slot manager, firmware updater, modem controls or unverified biometric behavior.

## Phase 5 — Test plan before any phone session

### Task 5.1: Create a hardware test specification

**Files:**
- Create: `C:/Users/Jarvis/tools/moto-pod/docs/native-os/PHONE1-TEST-SPEC.md`
- Create: `C:/Users/Jarvis/tools/moto-pod/docs/native-os/ROLLBACK-LIMITS.md`

**Required rows:** boot chain/fastboot visibility, touchscreen/display/audio/camera, cellular voice+SMS+LTE, current eSIM profile, NFC tag read, Wi-Fi/Bluetooth/GPS, fingerprint/PIN/keystore, encryption/reboot, double-tap wake, Turbo tile, G8, root, thermal/battery, five reboot cycles.

**Rollback section must say:** recovery from a failed OS is only potentially possible while fastboot/fastbootd remains reachable; no full unbrick promise is permitted.

### Task 5.2: Independent build and plan review

**Reviewer:** `reviewer` (Opus 5.6 high), using a non-operational brief that audits sources, pinning, static results, image inventory and test coverage.

**Required verdict:** `NOT_READY`, `READY_WITH_FIXES`, or `READY_FOR_A_SEPARATE_TEST_SESSION`.

**A separate test-session plan must not be drafted until:**
- exact `-4-2` blob provenance is complete;
- static output validation passes;
- no forbidden payload exists;
- rollback index/CID facts are captured from the exact device;
- the reviewer gives `READY_FOR_A_SEPARATE_TEST_SESSION`.

## Phase 6 — Separate future decision: phone #1 testing

This phase is intentionally not executable under this plan. It needs a new plan and Brad's explicit flash/wipe approval after review. The decision document must present:

1. Remaining unrecoverable risk.
2. Exact candidate image hashes.
3. Exact current and candidate rollback indexes.
4. Whether B is populated and why that is safe—not merely desired.
5. Carrier unlock preservation check (`md1img_a` hash unchanged).
6. A tested host connection in bootloader/fastbootd before the first write.
7. Immediate stop criteria after one failed boot.

## Acceptance criteria

- A clean, pinned, security-reviewed Android 16 build workspace exists.
- All proprietary blobs included in the build trace to phone #1's verified -4-2 archive.
- The output has no bootloader-chain, modem, GPT, calibration, lock-state or firmware payloads.
- A static validation report covers AVB, rollback index, dynamic partitions, slot behavior and hardware feature dependencies.
- Desired features are implemented only after their individual tests and provenance gate pass.
- An independent reviewer signs off on the build/test plan.
- No claim that the native OS is safe to flash is made until the separate phone-session gate is approved.

## Open questions before execution

1. Which three crDroid features matter most beyond the stable current Lineage GSI? Default recommendation: customization controls, privacy controls, and charge/display controls.
2. Does Brad want the Android 16 native base to retain Google apps and OpenEUICC/eSIM support as must-haves? Default: yes.
3. Is a physical second test unit available later? Default: no; if no, the plan remains more conservative and never hides that phone #1 is the only hardware test target.
4. Does Brad approve Phase 1–5 host-only research/build work on the G14 after the required external review? Default: hold until he approves this reviewed plan.
