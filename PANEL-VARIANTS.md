# Panel Variants — Touch Driver Notes for Recovery on vegas26 / XT2617V

The Moto G Power 2026 (XT2617V) ships with at least two different touch controller revisions. Recovery images built for one panel may have no touch on a unit with the other panel. **Check your panel before flashing any recovery.**

## How to identify your panel

With ADB and root (or from a booted recovery with ADB):

```sh
adb shell su -c 'cat /sys/class/touchscreen/primary/productinfo'
```

| Output | Controller | Driver needed in recovery |
|---|---|---|
| `ft8725` | FocalTech FT8725 | `focaltech_touch.ko` or similar FocalTech module |
| `77600` | ILITEK ILI77600 | ILITEK touch module (not currently in Deep865 self-test) |

Other values may exist on hardware revisions not yet reported.

## Status by recovery build

| Recovery | FT8725 touch | ILITEK 77600 touch | Source |
|---|---|---|---|
| Deep865 OrangeFox R12.0 | ✅ self-test verified | ⚠️ ILITEK firmware present in tree; not in self-test | [Deep865 recovery source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source) |
| Deep865 TWRP 3.7.1-12 | ✅ self-test verified | ⚠️ same as above | [Deep865 recovery source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source) |
| Deep865 PBRP 4.x | ✅ self-test verified | ⚠️ same as above | [Deep865 recovery source](https://github.com/Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source) |
| OrangeFox / TWRP (earlier community builds) | mixed reports | mixed reports | XDA recovery thread posts #77–#80 |

**⚠️ = presence of firmware files in the tree does not prove touch works at runtime.** The Deep865 self-test (`scripts/recovery-selftest.sh`) explicitly checks `productinfo == ft8725` and `lsmod | grep focaltech`. A `77600` unit passes those checks only if an ILITEK touch driver is loaded — this has not been publicly confirmed as of 2026-12-23. If you have a `77600` unit and can test a recovery build, please report results in the [XDA recovery thread](https://xdaforums.com/t/4799348/).

## Context from XDA recovery thread (posts #77–#80)

- **Post #77** ([link](https://xdaforums.com/t/4799348/post-90818502)): touch working on another XT2617V in OrangeFox
- **Post #78** ([link](https://xdaforums.com/t/4799348/post-90818546)): no touch on the same model variant — same build, different result
- **Post #79** ([link](https://xdaforums.com/t/4799348/post-90818561)): FocalTech `ft8725` variant documented with its specific driver/firmware requirements
- **Post #84** ([link](https://xdaforums.com/t/4799348/post-90829415)): touch working but restore crashing at `product_image` — touch ≠ full restore

## Restore limitations (separate from touch)

Even with working touch, full backup restore has a known failure point:

- Restore crashes at `product_image` restoration in OrangeFox/TWRP on this device (XDA recovery post #84)
- `fastboot flash super` works in **bootloader mode only** (not fastbootd) — takes ~4.5 minutes for the full 11.5 GB image
- `fastboot flash init_boot` is **rejected** by this unit — must use `dd` from recovery:
  ```sh
  adb shell dd if=/sdcard/init_boot_a.img of=/dev/block/by-name/init_boot_a bs=4M
  adb shell sync
  ```
- `fastboot -w` / CLI `mkfs` for `/data` causes `encryptFstab` failures on next boot — use **stock recovery factory reset only**
- After writing `init_boot_a` via `dd`, always verify the readback hash:
  ```sh
  adb shell dd if=/sdcard/init_boot_a.img of=/dev/block/by-name/init_boot_a bs=4M
  adb shell sync
  # Verify write landed correctly:
  adb shell dd if=/dev/block/by-name/init_boot_a bs=4M | sha256sum
  # Must match the sha256sum of your init_boot_a.img file
  ```
