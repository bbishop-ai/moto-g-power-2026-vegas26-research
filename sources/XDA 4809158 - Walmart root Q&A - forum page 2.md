---
type: research
created: 2026-12-23
source: "https://xdaforums.com/t/4809158/page-2"
---

# Walmart root / modem unlock Q&A — forum page 2

**Retrieved:** 2026-12-23  
**Capture:** public page via stealth-fetch; parsed locally to post-only Markdown.  
**Coverage:** posts in this capture: 2. Forum thread and post numbers are preserved in headings/permalinks.  
**Evidence class:** public forum reports, not independent validation on Brad's unit.

## Post #21 — jim28gun

**Date shown:** Dec 16, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-power-2026-xt2617v-walmart-special-root-modem-unlock-bypass-unlocked-bootloader.4809158/post-90862970

respect for pushing thru on that $30 walmart moto lol, id be spooked abt the twrp/backup part too. hope u get that modem backup sorted before messing with it more

## Post #22 — abhi82

**Date shown:** Saturday at 8:48 PM  
**Permalink:** https://xdaforums.com/t/moto-g-power-2026-xt2617v-walmart-special-root-modem-unlock-bypass-unlocked-bootloader.4809158/post-90867951

NEED HELP  
  
I tried to unloack the new patched kernel and almost got succeded. unfortunately got stuck in boot loop. details below.  
  
Can someone help to get a Motorola-signed MT6835 DA file to unbrick this device?  
  
Full details below.  
  
**Device:** Moto G Power 2026 (XT2617V, codename vegas26 / VEGAS\_OG), MediaTek MT6835 (Dimensity 6100+), build W1WEOS36.48-22-3-3-4-9, kernel 5.15.189, Tracfone SKU (cid 0x0033). Bootloader was factory-locked.  
  
**What happened:**  
  

1. Got temporary root on locked stock via a ported CVE-2026-99491/98499 (Wacom HID UAF) chain + KernelSU.
2. From that root, dd'd a Val-Protocol-patched LK (unlock-serial preset) to lk\_a (16 MiB, readback-verified).
3. Reboot → **boot loop**: device cycles a MediaTek preloader (VID\_0E8D PID\_2000) in ~2.5 s windows; screen flashes bootloader; never reaches Android, Fastboot, or BROM.

**What's been tried to recover:**  
  

* Preloader CDC handshake works (A0 0A 50 05 → 5F F5 AF FA); SEND\_PARTITION\_DATA (0x70) accepts writes to lk\_a/lk\_b/lk/preloader but they don't persist (boot unchanged). STAY\_STILL (0x80) parks it.
* BROM (PID\_0003) never enumerates; Fastboot USB never enumerates.
* mtkclient: handshakes fine (target config 0x5 = SBC+DAA), but no MT6835 (0x1209) DA in its loaders → "No da\_loader".
* SPFT v5.1924/v5.2404: "Platform MT68 not support". SPFT v6: flash.xml schema/DA issues.
* Found an OPPO MT6835 firmware DA (has 0x1209) → uploads but **DAA\_SIG\_VERIFY\_FAILED (0x7024)** (OPPO-signed, unit wants Motorola-signed). sig\_len=0 bypass also rejected.
* RSD Lite / fastboot CFC packs: need Fastboot, which never appears.

**Blocker:** no Motorola-signed MT6835 DA and no BROM/Fastboot channel. Need a Motorola-signed MT6835 DA, a V6-style firmware DA, or BROM test-points.  
  
**Assets on hand:** full partition backups (lk\_a/lk\_b/boot/init\_boot/vbmeta/nvram/etc.), full -4-9 firmware  
  
Appreciate any help.
