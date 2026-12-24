# Quick Start — Moto G Power 2026 (XT2617V / vegas26)

**New here? Read these files in this order:**

1. **This file** — orientation (2 min)
2. **`FIRMWARE-COMPATIBILITY.md`** — confirm your firmware build is in the safe window before doing anything
3. **`PANEL-VARIANTS.md`** — identify your touch panel before flashing any recovery
4. **`KNOWLEDGE-BASE.md`** — the full reference; §1–§6 covers unlock, root, recovery, and flashing rules
5. **`HOLD-PLAN.md`** — read the 11 binding rules before attempting any flash/wipe/slot operation

---

## What this phone can do (confirmed working as of 2026-12-24)

| Goal | Status | Where to start |
|---|---|---|
| Root with Magisk | ✅ Confirmed | `KNOWLEDGE-BASE.md` §3 |
| Custom Android ROM (GSI) | ✅ Confirmed — LineageOS 23.2, Infinity-X 4.2/4.3 | `KNOWLEDGE-BASE.md` §12 |
| Test Android 17 without flashing | ✅ Confirmed — aosp-academy DSU | `KNOWLEDGE-BASE.md` §13 |
| Carrier unlock (eSIM / AT&T) | ✅ Confirmed | `KNOWLEDGE-BASE.md` §15–17 |
| VoLTE on AT&T | ✅ Confirmed | `KNOWLEDGE-BASE.md` §16 |
| Custom recovery (OrangeFox, TWRP, PBRP) | ✅ Confirmed — FT8725 panel only | `PANEL-VARIANTS.md` |

## What is NOT confirmed / blocked

| Item | Status |
|---|---|
| Recovery touch on ILITEK `77600` panel units | ⚠️ Unconfirmed — check your panel first |
| Brick recovery via BROM / mtkclient | ❌ No public free recovery path |
| Any firmware build `-4-7` or newer | ❌ Exploit patched; do not update |
| MIUI / HyperOS / ColorOS GSIs | ❌ Fail on boot (`init_user0_failed`) |
| Play integrity (strong level) | ❌ Not achievable on unlocked MT6835 |

## The single most important rule

**Do not update your firmware.** The bootloader unlock exploit (`Val Protocol`) works only on builds `-4-2` through `-4-7`. Builds `-4-9` and later have the exploit patched. There is no known free public rescue path for a soft-brick on this device — the BROM requires a Motorola-signed DA that is not publicly available.

If you are on `-4-2` or `-4-3`, stay there.

---

## First step: check your firmware

```sh
adb shell getprop ro.build.version.incremental
# Should return: W1WEOS36.48-22-3-3-4-2 (or -4-3)
# If it says -4-9 or later: do not attempt unlock
```

## Second step: check your panel

```sh
adb shell su -c 'cat /sys/class/touchscreen/primary/productinfo'
# ft8725 → FocalTech; recovery touch confirmed working
# 77600  → ILITEK; recovery display works, touch status unconfirmed
```

---

See `KNOWLEDGE-BASE.md` §22 for the full list of known gaps and open questions.
