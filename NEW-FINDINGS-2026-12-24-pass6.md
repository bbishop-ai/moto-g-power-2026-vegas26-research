# New Findings — 2026-12-24 sixth pass

**Reviewed:** 2026-12-24 (sixth pass — community activity sweep)
**Scope:** What real people are doing with the $30 Walmart phone. GitHub topic page, Reddit community threads, XP1 openeuicc fork, droidrooter guide, dgdroid privacy guide, carrier compatibility reports.

---

## Community overview: who is buying this phone

The $30 Walmart Black Friday deal created a large community of people working on this exact phone simultaneously. Key themes:

- **Budget dev/secondary device:** "I grabbed a couple of these, one still brand new in the box and have used the other as a gaming emulator"
- **Privacy-focused daily driver:** degoogle + LOS 23.2 microG (Deep865, derpasticous, jim-wyatt guides)
- **Carrier unlock:** Using the Walmart/Straight Talk unit on other carriers (Verizon, AT&T, Cricket, T-Mobile)
- **Gaming emulator / secondary phone:** multiple reports of people keeping it as a cheap Android device alongside iPhones
- **New to rooting:** Reddit is full of first-timers who bought the phone specifically because of the $30 price and the existing guides

---

## 1. GitHub topic page — 4 public repos tagged `moto-g-power-2026`

Source: `github.com/topics/moto-g-power-2026`

The four repos currently tagged:

| Repo | Purpose | Stars |
|---|---|---|
| `Deep865/moto-g-power-2026-xt2617v-walmart-unlock-degoogle-guide` | Complete user kit: Test DPC, root, recovery, LOS GSI, walkthrough | — |
| `Deep865/moto-g-power-2026-xt2617v-walmart-recovery-source` | OrangeFox/TWRP/PBRP build tree | — |
| `XP1/vegas26-openeuicc` | eSIM fork for MT6835 MIPC (created 2026-12-16) | 0 |
| `bbishop-ai/moto-g-power-2026-vegas26-research` | Research archive (this repo) | — |

---

## 2. XP1/vegas26-openeuicc — eSIM fix for LOS/AOSP GSIs (created Dec 16, 2026)

Source: `github.com/XP1/vegas26-openeuicc` (GPL v3, 0 stars — brand new)

**This is the most significant recent development for GSI users who want eSIM.**

Standard OpenEUICC fails on MT6835 GSIs with ISD-R channel rejections (`6881`, `6200`, `6A81`). The root cause: `TelephonyManager` passes `isEs10=false` through MediaTek MIPC, which the eSIM chip rejects.

**Three changes in this fork:**

1. **`EuiccCardManager` LPA backend** (`isEs10=true`):
   - New files: `EuiccCardManagerLpa.kt`, `EuiccCardManagerChannel.kt`
   - Routes ES10x operations through AOSP's `EuiccCardController` with `isEs10=true`
   - Activated when `ro.vendor.mtk_uicc_clf == "1"` (which is set on vegas26)
   - Fallback to `TelephonyManager` channel if `EuiccCardController` is invalid

2. **Stale channel recovery guard**:
   - Cleanup starts at logical channel `1` (never closes basic channel `0`)
   - Skips internal eUICCs managed by `EuiccCardController` on MediaTek MIPC
   - Stops early after consecutive failures (prevents crash loops)

3. **MEP port-switching support**:
   - Rejects duplicate `(physicalSlotIndex, portIndex)` targets
   - Refreshes cached eUICC profiles after switching internal eSIM ports

**What this means:** If you flash Infinity-X, aosp-academy, or any other AOSP/LOS GSI, install this fork's APK as a system app to get working eSIM management. Standard OpenEUICC from F-Droid will fail.

**Status:** Very new (Dec 16). Not yet tested reports available. Watch for issue reports.

---

## 3. Verizon Simplicity Plan — $30 Walmart phone works without unlocking

Source: `reddit.com/r/StraightTalk/comments/1ymk5lk/` (post, Black Friday 2026)

**Key finding:** The Moto G Power 2026 Walmart/Straight Talk unit (XT2617V) works with Verizon SIM cards and eSIM **without** bootloader unlocking or carrier unlock. User confirmed:

> "Just found out that the Moto G Power 2026 from the Walmart Black Friday Deal works with Verizon SIM Cards and eSIMs, I was easily able to add this to my Verizon account with no issues."

**Setup method:**
1. Activate with TracFone SIM + 1-year plan first (clears the first-run wall)
2. After first setup, insert Verizon SIM or add Verizon eSIM

**Additional reports:**
- Works on Verizon **$20/month BYOD Unlimited** plan (SIM only, not eSIM)
- Works on Verizon Simplicity Plan
- Multiple users confirm: physical SIM works; eSIM success is inconsistent (some blocked by Verizon IMEI checker)
- Does NOT work: direct eSIM on Verizon for some users; iPhones as hotspot source (unrelated)
- One user: "It's really weird that this works for some people but not others. Same exact phone, same model, locked to same phone service… different outcomes."

**Practical implication:** For people who just want to use this phone on Verizon without rooting, the TracFone-first activation path works in many cases.

---

## 4. Verizon VoLTE static — known issue on XT2617-1 (unlocked variant)

Source: `reddit.com/r/verizon/comments/1tz52wq/` (post, Verizon community)

User with 3 × XT2617-1 (unlocked retail, not Walmart/Straight Talk variant) reports:

> "All three have intermittent static during phone calls since day one. Present on earpiece, speakerphone, and Bluetooth."

Troubleshooting done by user: factory reset, Verizon network reset, VoLTE reprovisioning, Call Filter toggle, physical SIM → eSIM swap, Dolby Atmos disabled. All failed. Motorola support confirmed VoLTE certified, speaker test passed.

**Community theory:** Missing LTE band at the user's specific location, or tower aggregation issue. Phone shows signal bars but no network type indicator (4G/5G/5G UW absent from status bar).

**Note:** This report is on the **unlocked retail XT2617-1**, not the Walmart XT2617V. Different model suffix. Flagged here because VoLTE call quality is a concern for anyone running a GSI on the Walmart unit.

---

## 5. Debloating without root — Shizuku + Canta confirmed method

Source: `reddit.com/r/motorola/comments/1s6uwx6/` (46 upvotes, 50 comments)

**Confirmed working method (no root, no warranty void):**
- **Shizuku** (ADB-over-WiFi privileged shell escalation)
- **Canta** (UI for `pm uninstall -k --user 0` via Shizuku)

Canta has a built-in recommendation list so apps are categorized (safe to remove, risky, etc.). Changes are reversible — `pm enable` or factory reset restores everything.

**Community-confirmed OTA blocker approach** (from the debloat thread):
```sh
adb shell pm uninstall -k --user 0 com.motorola.ccc.ota
adb shell pm uninstall -k --user 0 com.motorola.android.fota
```
These are the two confirmed OTA delivery packages on stock Motorola Android 16.

**New user issue:** Apps re-appear after reboot if `pm disable-user` is used instead of `pm uninstall -k --user 0`. The `-k` flag + `--user 0` is the persistent method.

---

## 6. Security updates until January 2029 — confirmed by dgdroid

Source: `dgdroid.com/guides/moto-g-power-2026-privacy-guide/` (Oct 14, 2026)

- **Security updates:** Motorola lists them until **January 2029** — longest window of the three 2026 moto g models
- **Launch price:** $299.99 (retail; the $30 Walmart deal is a carrier-subsidized/locked unit)
- **GrapheneOS:** Not supported. "No private operating system supports it." Motorola's GrapheneOS partnership is flagship-first (Signature 27). Carrier-exclusive units (TracFone, Verizon, AT&T) are excluded from the official BL unlock program.
- **Privacy setup that works on stock:** Disable third-party preloads, Secure folder, disable Motorola promoted recommendations, limit Google/carrier collection
- **Additional preload confirmed in this guide:** Perplexity AI app (not in earlier Motorola preload list)

---

## 7. droidrooter guide — confirms carrier units excluded from official program

Source: `droidrooter.com/blog/motorola-moto-root-guide-2026` (updated Dec 6, 2026)

Key points for context:
- Official Motorola BL unlock requires a code from Motorola's site
- Carrier units (Verizon, AT&T, TracFone/Straight Talk) are **explicitly excluded** from the official program
- The val-protocol / Valhalla path is the community workaround for excluded carrier units
- `init_boot` is confirmed as the correct image to patch on current Moto devices (not `boot`)
- Magisk vs KernelSU: both work; Magisk is more stable for banking apps (Zygisk + DenyList); KernelSU is more powerful for custom modules

---

## 8. qfertig/vegas26-gsi — URL resolves to derpasticous/vegas26-gsi

The search result for `qfertig/vegas26-gsi` redirects to `derpasticous/vegas26-gsi`. These are the same repo — `derpasticous` is the current author. `qfertig` appears to be a former owner or collaborator whose name appeared in older references. All links point to `derpasticous`.

---

## Community sentiment summary (from Reddit, Nov–Dec 2026)

- **r/PWM_Sensitive:** "No major performance issues with the MediaTek 6300 processor, and 8GB of RAM has been enough." Display LCD (no PWM flicker). Best part: headphone jack.
- **r/MotoG:** Debloating is the most common ask from new $30 deal buyers. Apps return after reboot if wrong disable method used.
- **r/StraightTalk:** Verizon compatibility is the most surprising finding — many people are using it on Verizon without any unlocking.
- **r/androidroot:** New-to-rooting users asking for guidance; existing guides (parsimo2010, Deep865) are being discovered organically.
- Consensus: the phone is a **remarkable value at $30**, limited only by the locked bootloader and carrier tie. For non-rooters: Shizuku + Canta + Verizon BYOD is the sweet spot.
