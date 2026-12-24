# New Findings — 2026-12-24 second pass

**Reviewed:** 2026-12-24 (second comprehensive internet pass)
**Scope:** Gaps from KNOWLEDGE-BASE.md §22, new December 2026 activity, troubleshooting details, kernel upstreaming.
**Sources:** Deep865 troubleshooting doc, Deep865 Nov 22 release notes, crabcakes97 stock tree, jimmielin mainline patchwork, linux-mediatek mailing list, PhoneArena review.

---

## 1. Deep865 troubleshooting doc — ILITEK display clarified (not touch)

Source: `docs/04-troubleshooting.md` → "Display glitches / black screen" section.

**What the ILITEK modules in the recovery tree actually cover:**

The three DSI panel module files shipped in the recovery ramdisk:
- `dsi-panel-mot-vdo-tm-ili77600a-1080-2388-*` — ILITEK **display** (DSI panel driver)
- `dsi-panel-mot-vdo-txd-ft8725-1080-2388-*` — FocalTech display
- `dsi-panel-mot-vdo-txd-nt36672c-1080-2388-*` — Novatek display

These are **DSI display panel modules only** — they drive the LCD framebuffer. They are separate from the **touch controller driver** (`focaltech_0flash_mmi_v3.ko`).

**Conclusion on `77600` panel + recovery:** The ILI77600A display panel is handled by its own DSI module in the recovery image — the **screen** will light up and show content on a `77600`-panel unit. Whether the **FT8725 touch driver** works on a `77600` panel unit depends on whether that unit also has an FT8725 touch IC (possible — the touch IC and display panel can be sourced separately). The productinfo string `77600` is from the display panel, not the touch IC.

**Updated open question:** On Brad's `77600` unit, run:
```sh
adb shell su -c 'cat /sys/bus/i2c/devices/*/name 2>/dev/null'
# If ft8725 appears, touch will work in recovery
# If ili* or other appears, touch is an open question
```

**Touch troubleshooting in recovery (from doc):**
```sh
mount -t erofs -o ro /dev/block/dm-6 /mnt/vdlkm
rmmod focaltech_0flash_mmi_v3
insmod /mnt/vdlkm/lib/modules/focaltech_0flash_mmi_v3.ko
cat /proc/bus/input/devices   # expect fts_ts → event2
getevent -lt /dev/input/event2  # ABS_MT_POSITION_X/Y when touched
```

---

## 2. OrangeFox boots to log/console (no nav keys) — fix

From `docs/04-troubleshooting.md`. The Nevada-sized theme can open on its console page (not main UI). Fix:
```sh
mv /sdcard/Fox/.foxs /sdcard/Fox/.foxs.bak
sync
reboot recovery
```
Then enter recovery via bootloader menu. Main menu returns. `/sdcard/Fox/BACKUPS` untouched.

---

## 3. Deep865 Nov 22 release — GSI SHA-256 and kit contents confirmed

**Full kit SHA-256 (2026-11-22):**
| Item | SHA-256 |
|---|---|
| OrangeFox-R12.0-vegas26.img | `873b5614bbb5e378c972f7c78962eab658f5e55a6f3002bac6bc968597b6b5fc` |
| TWRP-3.7.1-12-vegas26.img | `0a241558f40d4cd18b0b2299d0018ac0154362045691b329c8bfb4a6d562c5d7` |
| PBRP-4.x-vegas26.img | `c899f61ee38ad14ecccd352fa06fcf9e61737698487eb83001ec4a3d95d977cb` |
| LineageOS-23.2-2026.11.18-microG-gsi.img.xz | `4f96112b25f279c6e3e3be1f608edd488b717a6f0fff537cee85478910bd2fb5` |
| recovery pack | `0f16d6ed960e10470e18d98c2c7c8b95c0c66afaca055c6e25711b6e18f9a8c9` |
| root APKs | `e03190adf0920ecee5089a8461439b0d24d9ee929d153e6376758689a21b6ef1` |

GSI: `LineageOS-23.2-2026.11.18-microG-gsi.img.xz` — 1.09 GB compressed, **2.9 GB decompressed**. Includes `com.mediatek.ims` for VoLTE.

**Kit does NOT include:** `md1img`, `nvram`, `nvdata`, `seccfg`, `persist`, `frp`, `protect*`, `super.img`, any IMEI, serial, or unlock keys.

**Nov 22 release step 1 says:** "Stop updates and confirm the XT2617V / `-4-3` build." — This confirms the guide was validated on `-4-3`, not `-4-2`. Both builds share the same LK exploit window. The `-4-3` modem is byte-identical to `-4-2` per vegas-freedom.

---

## 4. MT6835 mainline Linux kernel patches — December 2026

**Author:** Haipeng Lin (`jimmielin`, `jimmie.lin@gmail.com`) — same person as the LOS 23.2 device tree author for vegas26.

**Patches submitted Dec 17, 2026 to linux-mediatek:**
- `[PATCH 0/6] arm64: dts: mediatek: add MT6835 SoC and Motorola Moto Pad 2026 (sycamore)`
- `[PATCH 0/3] pinctrl: mediatek: add MT6835 pin controller`

**What's upstreaming:**
- MT6835 SoC DTS: CPUs (6× A55 + 2× A76), cpufreq-hw, PSCI, GICv3, watchdog, architected timer
- MT6835 pin controller: 193 physical GPIOs + 20 virtual EINT-only GPIOs across 9 register bases
- Reference: `MotorolaMobilityLLC/kernel-mtk` branch `MMI-W1WEOS36.48-22-3-3-4-9` — Motorola's own DTS for the `-4-9` build, used as the upstream reference

**Working mainline port (XT2575 Moto Pad 2026, same SoC):** `jimmielin/xt2575-mainline-linux` — Linux 7.4-rc1 + ~290 patches boots Arch Linux ARM into KDE Plasma 6 with display, GPU, touch, Wi-Fi, audio, battery, and suspend working. This is the most advanced mainline MT6835 bring-up in the public.

**What this means for vegas26:** The MT6835 SoC support landing in mainline Linux means the kernel infrastructure for a future native Linux port on this phone is being built. Not relevant for near-term Android use, but confirms the community has long-term visibility on this SoC.

---

## 5. Release history confirmed — only two releases exist (Nov 22 and Nov 30)

No December 2026 release from Deep865. The repo has exactly two tagged releases:
- `2026-11-22` — initial kit (3 recoveries, LOS 23.2 microG, walkthrough)
- `2026-11-30` — alternate GSIs (Infinity-X 4.2), Magisk-only root, NFC fix, `postinstall-gsi.sh`

No newer firmware builds, no `-4-4` through `-4-9` specific guidance, no December 2026 update.

---

## 6. Hardware specs confirmed from multiple review sources

| Property | Value (confirmed) |
|---|---|
| Weight | 208.0 g |
| Dimensions | 166.6 × 77.1 × 8.7 mm |
| RAM | 8 GB (PhoneArena/GSMArena) — NOTE: KNOWLEDGE-BASE had 4 GB, **corrected to 8 GB** |
| Main camera sensor size | 1/2.88", f/1.8, 0.61 μm pixel |
| Ultrawide | 8 MP, f/2.2, 13 mm focal length, 1.12 μm pixel |
| Front camera | 32 MP |
| Gorilla Glass | Gorilla Glass 7i |
| Colors | Pantone Pure Cashmere, Pantone Evening Blue |
| No charger in box | Confirmed (PhoneArena review) |
| `RAM corrected: was 4 GB, is 8 GB` | See §6 — update KNOWLEDGE-BASE §1 |

---

## 7. crabcakes97 TWRP coverage — Power model included

`crabcakes97/moto_G_Play_2026_TWRP` description: "moto G (Play/**Power**/G '25/'26) TWRP". The Power model is explicitly in scope. Device tree is Nevada-based (XT2615V) but notes it covers the broader MT6835 moto family. The separate `stock_tree_recovery_nevada_base` repo (4 stars) is the stock tree base used for the TWRP build, with RGBX_8888 pixel format and known DRM+minui UI glitch workaround.

---

## 8. fastboot version note — 37.0.3 stalls on flash

Deep865 troubleshooting doc: use platform-tools **37.0.1** or **35.0.0**. `37.0.3` can stall on `flash`. Previously we had only "37.0.1-15733141" pinned from parsimo2010. Now confirmed: **37.0.3 is explicitly broken**. Use 37.0.1 or 35.0.0.

---

## 9. What was NOT found (confirmed gaps as of 2026-12-24)

| Item | Conclusion |
|---|---|
| Any December 2026 XDA activity on vegas26 thread | None found — last activity pre-Dec |
| `u/Significant-Noise530` published ROMs/blankflash | Still no public files — single Reddit comment only |
| `-4-4` through `-4-6` firmware builds | No public documentation; likely exist on-device but no community reports |
| Latest firmware build beyond `-4-9` | HalabTech shows no `-4-10` or later for XT2617 |
| GCam port confirmed working | No specific vegas26 confirmation — general MT6835 camera2 API likely compatible |
| Play integrity fix | Referenced in guides (Zygisk + YASNAC/SPIC module) but no vegas26-specific confirmed setup |
| Telegram/Discord community | No dedicated channel found |
| 4PDA thread | No XT2617V or vegas26 thread found |
