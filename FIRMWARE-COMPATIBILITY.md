# Firmware Compatibility — Moto G Power 2026 (XT2617V / vegas26)

Based on community reports collected through 2026-12-23. All entries are forum/repo claims unless marked "verified live." Nothing here constitutes a guarantee — always verify artifact hashes before flashing.

## Version compatibility table

| Firmware build | Val Protocol unlock | Modem unlock (`vegas-freedom`) | Custom ROM / GSI | Notes |
|---|---|---|---|---|
| `W1WEOS36.48-22-3-3-4-2` | ✅ confirmed multiple reports | ✅ confirmed (verified live XT2617V) | LOS 23.2 GAPPS + microG, Infinity-X 4.2 | Safest unlock window; never updated = best position |
| `W1WEOS36.48-22-3-3-4-3` | ✅ confirmed | ✅ byte-identical modem to -4-2; no `--experimental-relocate` needed | LOS 23.2 | Fergatronanator handoff drilled full A/B swap |
| `W1WEOS36.48-22-3-3-4-7` | ✅ (val-unlock reportedly works) | unknown | LOS 24.0 device tree (Gavin-Guiii) | Required base for LOS 24.0; 20 slot-B partitions empty after slot-A flash |
| `W1WEOS36.48-22-3-3-4-9` | ❌ **exploit patched** | ❌ **patched** | unknown | LK brick incident reported at [Walmart #22](https://xdaforums.com/t/4809158/post-90867951); bootloader-lock + LK write → no fastboot/BROM |

**Key rule (phvntvm, [Valhalla #60](https://xdaforums.com/t/4797906/post-90841553)):** Use platform-tools **37.0.1 or older**. Never use an `lk.img` older than the most recent firmware ever on the device. Val unlock and patched modem are supported up to `-4-7`; `-4-9` is currently unresolved.

## GSI compatibility

| GSI family | Result | Notes |
|---|---|---|
| AOSP / TrebleDroid (LineageOS, Infinity-X, Voltage, SuperiorOS) | ✅ boots | Works on this vendor stack |
| `/e/OS` | ✅ boots (5G broken) | Reported on Utah T-Mobile variant |
| MIUI / HyperOS 3 / ColorOS 16 / Realme UI | ❌ fails | `init_user0_failed` / `encryptFstab` — MIUI vold incompatible with this vendor's KeyMint |

**Post-GSI-install gotcha:** fresh installs default to `preferred_network_mode=0` (WCDMA/3G). US 3G is shut down — set to `9` (LTE) manually after every install or factory reset. Looks exactly like a broken modem if missed.

## Tools version notes

| Tool | Version known to work | Notes |
|---|---|---|
| Android platform-tools (`fastboot`) | **37.0.1 or 35.0.0** | `37.0.3` confirmed broken (stalls on flash); never use `37.0.2` or newer |
| `lmnflash` | any current | Mentioned in Gavin-Guiii's device tree as a `fastboot` replacement for complete packages; **not independently tested on XT2617V** |
| `mtkclient` | current main | Recognizes MT6835 (0x1209) but no bundled Motorola-signed DA; BROM rescue unproven |

## Firmware sources

- **-4-2 and -4-3:** [XDA thread 4810679](https://xdaforums.com/t/4810679/) (community-found firmware)
- **-4-7 and others:** [lolinet mirrors — vegas26 RETUS](https://mirrors.lolinet.com/firmware/lenomola/2026/vegas26/official/RETUS/)
- **Stock firmware flash (keep-radio):** archived in `sources/` from the Nevada/Xfinity thread
