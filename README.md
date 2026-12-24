# moto-g-power-2026-vegas26-research

Community research archive for the **Motorola Moto G Power 2026** (codename `vegas26`, model XT2617V / Walmart Straight Talk variant, MediaTek MT6835 Dimensity 6100+).

## What's here

| File/Folder | Contents |
|---|---|
| `MOTO-POD-VEGAS26-HUB.md` | Full project hub: device specs, rooting/unlock procedure log, current status, gotchas, app setup, and crDroid planning notes |
| `HOLD-PLAN.md` | Consolidated NO-WRITE / HOLD plan — 11 binding rules, 4 gates, and an evidence-based decision log. Read before attempting any flash/wipe/slot operation |
| `sources/` | Searchable Markdown archives of relevant XDA forum threads and GitHub research, with canonical post links |

## Device summary

- **Model:** XT2617V (Walmart/Straight Talk/TracFone US)
- **Codename:** `vegas26`
- **SoC:** MediaTek MT6835 Dimensity 6100+
- **Stock firmware:** `W1WEOS36.48-22-3-3-4-2`
- **Current state (as of 2026-12-23):** Bootloader unlocked (Val Protocol / `unlock-serial`), Magisk 31.1 root, LineageOS 23.2 GAPPS GSI (Android 16), carrier-unlocked modem (`vegas-freedom`). crDroid is researched but NOT installed — see `HOLD-PLAN.md`.

## Key warnings

- **No known BROM rescue path** for this chipset/device. A damaged bootloader chain can permanently brick the phone. This is stated independently by jimmielin, fergatronanator, and Gavin-Guiii.
- **Never flash `preloader`, `tee`, or `gz`** without a proven recovery channel.
- **Slot B may be empty after a stock slot-A flash.** One real XT2617V had 20 empty `_b` partitions. Verify and populate before treating slot B as a fallback.
- **`fastboot flash super` requires bootloader (non-userspace) mode.** Fastbootd returns "No such file or directory" for `super`.
- **`fastboot flash init_boot` is rejected** by this unit. Use `dd` from recovery instead.
- **MIUI/HyperOS/ColorOS GSIs do not work** on this device (init_user0_failed / KeyMint incompatibility). Use AOSP/TrebleDroid family.
- **LTE network mode must be set manually after every fresh GSI install.** Default is WCDMA/3G which shows as "Out of Service" in the US.

## Sources archived

| Thread/Repo | Coverage | Topic |
|---|---|---|
| XDA 4809158 (Walmart Q&A) | Posts #21–#22 | Root/unlock + post-#22 LK boot-loop incident |
| XDA 4797906 (Valhalla tool) | Posts #21–#35 | Val Protocol unlock procedure |
| XDA 4799348 (TWRP/OrangeFox recovery) | Posts #21–#86 (pages 2–5) | Recovery builds, panel variants, restore failures |
| XDA 4800225 (Xfinity wrong boot) | Posts #1–#20 | Preloader recovery claim (unverified) |
| XDA 4801191 (LineageOS unofficial) | Posts #21–#26 | Functionality reports |
| GitHub sweep | 28 repos | Recovery source, slot-B drill, LineageOS 24, radio guide |

## Related community projects

- [jesussaves-dev/moto-g-power-2026-root](https://github.com/jesussaves-dev/moto-g-power-2026-root)
- [parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide](https://github.com/parsimo2010/moto-g-power-2026-straight-talk-wifi-root-guide)
- [andrewwm/vegas-freedom](https://github.com/andrewwm/vegas-freedom)
- [Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source)
- [fergatronanator/vegas26-lineageos-handoff](https://github.com/fergatronanator/vegas26-lineageos-handoff)
- [Gavin-Guiii/android_device_motorola_vegas26](https://github.com/Gavin-Guiii/android_device_motorola_vegas26)
- [derpasticous/vegas26-gsi](https://github.com/derpasticous/vegas26-gsi)

## Disclaimer

This is personal research documentation. Device serials, keys, Tailscale IPs, and other private identifiers have been redacted. All XDA forum content is reproduced for archival/research purposes under the respective authors' public posts. No firmware blobs, signing keys, or proprietary files are included.
