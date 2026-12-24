---
type: research
created: 2026-12-23
source: "https://xdaforums.com/"
---

# XDA later pages — archive index

**Archived:** 2026-12-23  
**Access:** public pages; no XDA account or browser cookies used.  
**Coverage added:** 7 forum pages, 89 posts. Together with the existing PDFs, these complete the four previously truncated thread captures.

## Source notes

| Thread | Forum page | Posts | Archived note |
|---|---:|---:|---|
| Walmart root / modem unlock Q&A | 2 | #21–#22 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4809158 - Walmart root Q&A - forum page 2.md|Open]] |
| Valhalla unlock tool | 2 | #21–#35 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4797906 - Valhalla unlock tool - forum page 2.md|Open]] |
| TWRP / OrangeFox recovery | 2 | #21–#40 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4799348 - recovery thread - forum page 2.md|Open]] |
| TWRP / OrangeFox recovery | 3 | #41–#60 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4799348 - recovery thread - forum page 3.md|Open]] |
| TWRP / OrangeFox recovery | 4 | #61–#80 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4799348 - recovery thread - forum page 4.md|Open]] |
| TWRP / OrangeFox recovery | 5 | #81–#86 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4799348 - recovery thread - forum page 5.md|Open]] |
| Unofficial LineageOS vegas26 | 2 | #21–#26 | [[02 Projects/Moto Pod vegas26/Sources/XDA 4801191 - unofficial LineageOS - forum page 2.md|Open]] |

Capture routes: five pages through `stealth-fetch`, one through Hermes web extraction, one through Jina Reader. The source notes retain canonical thread/post URLs. These are public forum claims, not device validation.

## Load-bearing findings

- **Fastbootless boot loop after patched LK:** [Walmart #22](https://xdaforums.com/t/4809158/post-90867951) reports temporary root on locked `-4-9` stock, `dd` of a Val-patched `lk_a`, then a preloader boot loop with no Android, fastboot, or BROM. The user reports that full backups did not provide a recovery channel because a Motorola-signed MT6835 DA was unavailable. This is **not Brad's precondition** (Brad is already unlocked on `-4-2`), but it is the strongest warning against casual LK writes. Earlier attribution to the recovery thread was corrected; this is the Walmart thread.
- **Recovery restore failure:** [recovery #84](https://xdaforums.com/t/4799348/post-90829415) reports touch working on vegas26 but restore repeatedly crashing at `product_image`. [#85](https://xdaforums.com/t/4799348/post-90829585) calls the partition protected; that does not demonstrate a usable full restore.
- **Panel-specific recovery touch:** [#79](https://xdaforums.com/t/4799348/post-90818561) documents a FocalTech `ft8725` revision and the extra driver/firmware it needs. [#77](https://xdaforums.com/t/4799348/post-90818502) reports touch working on another XT2617V, while [#78](https://xdaforums.com/t/4799348/post-90818546) reports no touch on the same model. Brad's phone reports panel ID `77600`, documented locally as ILITEK; this is a different revision, not proof that every recovery image supports it.
- **Conflicting root workarounds:** [#68](https://xdaforums.com/t/4799348/post-90774082) recommends AIK repacking to bypass prevalidation; [#69](https://xdaforums.com/t/4799348/post-90774627) calls that unsafe and recommends older Magisk instead. Neither is an approved procedure for Brad's phone.
- **Positive LineageOS report:** [LineageOS #21](https://xdaforums.com/t/4801191/post-90839945) reports calls, SMS, mobile data, Bluetooth audio, and camera working on XT2617V after additional fixes. This concerns another build and does not validate TEST2 or Brad's current GSI.
- **Exact-build unlock evidence:** [Valhalla #30](https://xdaforums.com/t/4797906/post-90841568) reports success on `-4-2`/`-4-3`; this strengthens the unlock evidence but not slot-B installation or recovery.

## Supplemental sweep — 2026-12-23 18:18–18:35 PST

- [[02 Projects/Moto Pod vegas26/Sources/XDA supplemental sweep - recovery leads and dead ends.md|Supplemental recovery sweep]]: cited findings from the Moto G 2026 forum index and targeted XDA searches. One new sibling-model no-auth/no-DA `mtkclient` recovery claim was found, but it has no commands/logs and is not vegas26 proof.
- [[02 Projects/Moto Pod vegas26/Sources/XDA 4800225 - Xfinity wrong boot black screen - forum page 1.md|XDA 4800225, posts #1–#20]]: full sibling-model wrong-boot/preloader thread, including the claimed recovery lead and the public `mtkbootcmd.zip` attachment reference. No attachment was executed.
- [[02 Projects/Moto Pod vegas26/Sources/GitHub vegas26 supplemental sweep - recovery ROM radio.md|GitHub vegas26 supplemental sweep]]: 28 repositories deduplicated; relevant READMEs, source, self-tests, and action logs reviewed. Key result: the exact recovery source contains ILITEK firmware/display modules but its self-test accepts only FT8725 touch and does not perform a full restore; a separate handoff documents an A/B drill on another unit. No repository code was cloned or executed.

## Current plan

The consolidated, non-executable HOLD plan is:

`/Users/bradleybishop/.hermes/plans/2026-12-23_180824-vegas26-crdroid-consolidated-hold.md`

No firmware, partition, slot, bootloader-lock, or recovery write is authorized by this archive.
