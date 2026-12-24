---
type: research
created: 2026-12-23
source: "https://xdaforums.com/f/moto-g-2026.12980/"
---

# XDA supplemental sweep — recovery leads and dead ends

**Reviewed:** 2026-12-23  
**Scope:** public XDA search plus the Moto G 2026 forum index, targeted at vegas26/XT2617V recovery, signed DA/auth, preloader/fastboot rescue, slot fallback, touch support, and custom-ROM/radio viability.

## Useful new lead — not yet a recovery path

The full sibling-model Xfinity wrong-boot thread is archived as [[02 Projects/Moto Pod vegas26/Sources/XDA 4800225 - Xfinity wrong boot black screen - forum page 1.md|XDA 4800225, posts #1–#20]].

- [Post #18](https://xdaforums.com/t/4800225/post-90732404) says: “Crash the preloader then flash back stock using mtk client no auth or da needed tested.” This is the first same-family claim found that explicitly asserts a tested no-auth/no-DA stock restoration.
- **Missing:** exact command, chipset/build details, logs, partition list, and a reproduced result on XT2617V. The surrounding posts discuss an Xfinity device and possible anti-rollback; do not transfer the claim to vegas26.
- [Post #7](https://xdaforums.com/t/4800225/post-90722848) attaches `mtkbootcmd.zip` (1.7 KB) and shows `python3 mtkbootcmd.py FASTBOOT`. [Post #8](https://xdaforums.com/t/4800225/post-90722918) stalls at port initialization; there is no demonstrated fastboot entry in that exchange. The public attachment was bot-gated during this review and was not downloaded, audited, or executed.
- [Post #19](https://xdaforums.com/t/4800225/post-90818277) offers a blankflash by private message. No public artifact or hash was provided.

**Plan impact:** add one Gate 2 research question: obtain the actual `mtkclient crash` procedure/logs and evaluate it only on spare same-family hardware. It does not lower phone 1's HOLD gate.

## Other relevant findings

- [Val thread #60](https://xdaforums.com/t/4797789/post-90841553) advises platform-tools 37.0.1 or older, says not to use an `lk.img` older than the newest firmware ever installed, and says locked `-9` has no current unlock solution. [#61](https://xdaforums.com/t/4797789/post-90842073) says a solution is in progress but supplies none. This reinforces the HOLD rule against optional LK writes; it is not a released fix.
- [Val thread #50](https://xdaforums.com/t/4797789/post-90818273) says “PM me for blankflash.” Again, no public file, hash, or validation.
- [XT2615V DA/auth request #1](https://xdaforums.com/t/4810795/post-90840039) is another wrong-LK/preloader brick asking for DA/auth. It has no recovery answer in the captured thread. No public Motorola-signed MT6835 DA was found.
- [Walmart `-4-3` #2](https://xdaforums.com/t/4811417/post-90845055) recommends temporary root first and backing up the phone's own images rather than trusting someone else's. That matches the existing exact-image rule; it adds no rollback evidence.
- [Utah findings #1](https://xdaforums.com/t/4813879/post-90869969) claims the latest LineageOS GSI works on a T-Mobile Utah variant and `/e/OS` boots with broken 5G. It gives no XT2617V evidence or logs, so it does not validate Brad's GSI or TEST2.
- [Verizon SIM-lock question #1](https://xdaforums.com/t/4809283/post-90824276) contains only the question; no usable SIM-lock bypass was found.

## Generic guides reviewed and rejected as direct evidence

Searches also surfaced generic MTK preloader/BROM and `super` restore guides. They presuppose a working fastboot/fastbootd, a chipset-specific BROM exploit, a usable DA/auth path, or device-specific images. None supplies a demonstrated MT6835/Motorola-signed route for this phone. They must not be copied into an execution runbook for phone 1.

## Bottom line

The sweep found **one worthwhile spare-device research lead**, but no new public signed DA, no downloadable verified blankflash, no tested vegas26 slot fallback, no ILITEK-`77600` recovery validation, and no new crDroid/OTA evidence. The consolidated HOLD plan remains unchanged except for documenting this Gate 2 lead.
