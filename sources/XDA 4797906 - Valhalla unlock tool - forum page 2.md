---
type: research
created: 2026-12-23
source: "https://xdaforums.com/t/4797906/page-2"
---

# Valhalla Motorola MediaTek bootloader unlock — forum page 2

**Retrieved:** 2026-12-23  
**Capture:** public page via stealth-fetch; parsed locally to post-only Markdown.  
**Coverage:** posts in this capture: 15. Forum thread and post numbers are preserved in headings/permalinks.  
**Evidence class:** public forum reports, not independent validation on Brad's unit.

## Post #21 — autokoise

**Date shown:** Oct 13, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90775491

Hi, here again just to confirm: even Motorola EDGE 40 (dimensity 8020) can be unlock (frp lock), i'm not interesting about bootloader because motorola offer an easy and clean support about it.   
I'm in windows 11.  
Amazing tool!!!!!

## Post #22 — Zantetsukens-cut

**Date shown:** Oct 20, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90785187

Moto g Power 5G 2024 confirmed it worked my bootloaders unlock. It been years since I've had a rooted device.   
I hope this tool and the amount of phones it's going to unlock spark some life back in to the hobbyists development.   
(back in the kit-Kat 4.4.2 days even the cheapest devices had custom rom created for them)

## Post #23 — libreHertZ

**Date shown:** Oct 27, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90794183

> [autokoise said:](https://xdaforums.com/goto/post?id=90774931)
>
> If you still on A14 you can just bypass with the old tricks documented on YT video, from Android 15 update there's not chance anymore, at least for the moment, for what i know.
>
> Click to expand...
>
> Click to collapse

Yep, unfortunately it's just on the build that fixes all the usual graphical brute force methods...  
Probably it needs some advanced ways as this one

## Post #24 — alamdh99

**Date shown:** Oct 28, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90795583

great and thanks   
what about Qualcomm devices

## Post #25 — YauKadako

**Date shown:** Oct 31, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90799372

Amazing tool good job for the people who made this tool, I can confirm it worked on my moto g54 power 5G with model XT2343-6.  
  
Storytime: That's my Main phone and I've been experimenting on it for quite a while now installing supported custom ROMs like infinity x because they really give life to the phone y'know, but recently I chosed to install stock back and lock the boot loader and it seems like when I did that my phone completely losed its its temper and threw the red error saying that the phone won't boot so I tried everything from mtkclient, sp flash tool and even the official moto rescue tool but nothing worked only Valhalla worked and I wouldn't believe it.  
  
But I'm currently running stock and I want to install a custom ROM and it needs its own recovery so I can sideload it with adb, and I have one question .  
  
Inside the payload it has a lk.img the one the dev specifically said to not change afterwards... what will happen if I flash the custom ROM and the bootloader locks? Will I be able to use the tool to exploit the newly installed lk.img or not?  
  
Please if someone would be so kind to answer this question or test it out I would be so glad , thanks in advance.  
  
Sorry for messy language.

## Post #26 — hexorbd

**Date shown:** Nov 13, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90816801

Hi, I'm trying to unlock a Straight Talk/TracFone Moto G Power 2026 (XT2617V) using Val Protocol.  
  
My device details:  
  

* Android 16, August 1, 2026 security patch
* Build: W1WEOS36.48-22-3-3-4-9
* Bootloader: MBM-3.1-vegas\_og\_vext-522249
* Secure state: oem\_locked

I extracted the stock LK from matching firmware, patched it with unlock-serial, and verified the resulting image. The verification returned VALID.  
  
However, flashing fails with:  
  
Writing 'lk\_a' — Preflash validation failed  
  
The phone still boots normally.  
  
I saw a report that the Moto G Power 2026 was successfully unlocked using Val Protocol. Could you share the exact firmware build, security patch, bootloader revision, and the method that successfully flashed your LK?  
  
Did you encounter this preflash validation error? If so, how did you resolve it?  
  
Thanks!

## Post #27 — GuilleRD

**Date shown:** Nov 21, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90827962

> [hexorbd said:](https://xdaforums.com/goto/post?id=90816801)
>
> Hi, I'm trying to unlock a Straight Talk/TracFone Moto G Power 2026 (XT2617V) using Val Protocol.  
>   
> My device details:  
>   
>
> * Android 16, August 1, 2026 security patch
> * Build: W1WEOS36.48-22-3-3-4-9
> * Bootloader: MBM-3.1-vegas\_og\_vext-522249
> * Secure state: oem\_locked
>
> I extracted the stock LK from matching firmware, patched it with unlock-serial, and verified the resulting image. The verification returned VALID.  
>   
> However, flashing fails with:  
>   
> Writing 'lk\_a' — Preflash validation failed  
>   
> The phone still boots normally.  
>   
> I saw a report that the Moto G Power 2026 was successfully unlocked using Val Protocol. Could you share the exact firmware build, security patch, bootloader revision, and the method that successfully flashed your LK?  
>   
> Did you encounter this preflash validation error? If so, how did you resolve it?  
>   
> Thanks!
>
> Click to expand...
>
> Click to collapse

I'm having the same issue. Apparently, we updated the phone's software and they patched the system. I've tried many ways, but I haven't been able to root it.

## Post #28 — goofy36

**Date shown:** Nov 24, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90831419

> [hexorbd said:](https://xdaforums.com/goto/post?id=90816801)
>
> Hi, I'm trying to unlock a Straight Talk/TracFone Moto G Power 2026 (XT2617V) using Val Protocol.  
>   
> My device details:  
>   
>
> * Android 16, August 1, 2026 security patch
> * Build: W1WEOS36.48-22-3-3-4-9
> * Bootloader: MBM-3.1-vegas\_og\_vext-522249
> * Secure state: oem\_locked
>
> I extracted the stock LK from matching firmware, patched it with unlock-serial, and verified the resulting image. The verification returned VALID.  
>   
> However, flashing fails with:  
>   
> Writing 'lk\_a' — Preflash validation failed  
>   
> The phone still boots normally.  
>   
> I saw a report that the Moto G Power 2026 was successfully unlocked using Val Protocol. Could you share the exact firmware build, security patch, bootloader revision, and the method that successfully flashed your LK?  
>   
> Did you encounter this preflash validation error? If so, how did you resolve it?  
>   
> Thanks!
>
> Click to expand...
>
> Click to collapse

I also found that while I could unlock a phone with the June 2026 update, it was impossible to unlock one that had the September update. It seems there might have been a patch that blocks unlocking.

## Post #29 — donvinchi22

**Date shown:** Nov 26, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90833956

im getting this error looking for help please  
  
Moto g power 2025 att unlocked  
Patched image: E:\Firefox\Valhalla-main\Valhalla-main\platform-tools-latest-windows\platform-tools\lk.unlock-serial.img  
[\*] Flashing lk.unlock-serial.img...  
[VERBOSE] Image: E:\Firefox\Valhalla-main\Valhalla-main\platform-tools-latest-windows\platform-tools\lk.unlock-serial.img  
[VERBOSE] Found lk.unlock-serial.img at: E:\Firefox\Valhalla-main\Valhalla-main\platform-tools-latest-windows\platform-tools\lk.unlock-serial.img  
[VERBOSE] Size: 3317616 bytes  
[VERBOSE] Command: fastboot flash lk lk.unlock-serial.img  
[VERBOSE] Return code: 1  
[!] Flash failed: Warning: skip copying lk image avb footer (lk partition size: 0, lk image size: 3317616).  
Sending 'lk' (3239 KB) FAILED (remote: 'Download is not allowed on locked devices')  
fastboot: error: Command failed  
  
Edit: i figured out the error was from being in fastbootd.  
  
however while in fastboot(bootloader) i get this error  
  
[!] Flash error: Command '['fastboot', 'flash', 'lk', 'lk.unlock-serial.img']' timed out after 30 seconds

## Post #30 — loxahatcheecapers

**Date shown:** Dec 2, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90841568

> [goofy36 said:](https://xdaforums.com/goto/post?id=90831419)
>
> I also found that while I could unlock a phone with the June 2026 update, it was impossible to unlock one that had the September update. It seems there might have been a patch that blocks unlocking.
>
> Click to expand...
>
> Click to collapse

Same here, can confirm it worked perfectly on a Moto G Power 2026 (XT2617V) with 3-3-4-2 and also one with 3-3-4-3 that I recently picked up. Idk why anyone would do all of the manual steps to unlock the bl when this basically one shots everything.  
  
Thank you again [@RomLord14495](https://xdaforums.com/m/8593085/)

## Post #31 — RomLord14495

**Date shown:** Dec 2, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90842119

new update coming soon last update forever.  
i am quitting moto development.thanks reddit and lack of help.  
new stuff coming soon then i will be a xiaomi dev  
new update pulls lk image off the phone no more firmware download required and windows fix.

## Post #32 — RomLord14495

**Date shown:** Dec 3, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90843625

The Coop Isn't Closing. It's Changing Platforms. ![🐔](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f414.png "Chicken    :chicken:")![💔](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f494.png "Broken heart    :broken_heart:")  
  
January will mark my departure from Motorola development.  
  
Between the treatment I've received on Reddit, particularly being called a child by people in r/androidroot, and everything happening in my personal life, I've reached a point where I'm just exhausted.  
  
I struggle with the loss of my brother and losing my kids. Development became an escape from that pain. Something to keep my mind occupied when life got heavy.  
  
Maybe I haven't contributed as much to this community as some people think I should have, but I gave it what I could.  
  
I'm stepping away from distributing blankflash images, although I'll continue writing guides and documentation.  
  
I've also gone much deeper into low-level hardware research, including direct chip reading with programming equipment and accessing boot ROM-level information.  
  
There's also one last piece of research I haven't talked much about: a Qualcomm bootloader-unlock exploit with potential relevance to devices from 2013–2019 and possibly beyond. Don't expect a public release, though. That research is staying private for now.  
  
I especially want to thank everyone who helped me along the way. A special thank-you to my good friend [@evoxdl](https://xdaforums.com/m/13390589/) He's been a real one, especially with ROM development and recovery images. I'll never forget the help and support.  
  
For anyone interested in my previous work, feel free to check out my GitHub. There are still plenty of unfinished projects, including a Motorola flashing application and other little goodies. Everything I've made publicly available is still there.  
  
I'm taking my work in a new direction and moving over to the Xiaomi community. Hopefully, it's a fresh start.  
  
I didn't need fame or recognition. I just wanted somewhere to belong.  
  
I'm just tired, boss.  
  
The Coop isn't closing. It's changing platforms.  
  
Take care. ![🐔](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f414.png "Chicken    :chicken:")![🗿](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f5ff.png "Moai    :moyai:")

## Post #33 — ScaryBugThing

**Date shown:** Dec 7, 2026  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90849369

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90843625)
>
> The Coop Isn't Closing. It's Changing Platforms. ![🐔](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f414.png "Chicken    :chicken:")![💔](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f494.png "Broken heart    :broken_heart:")  
>   
> January will mark my departure from Motorola development.  
>   
> Between the treatment I've received on Reddit, particularly being called a child by people in r/androidroot, and everything happening in my personal life, I've reached a point where I'm just exhausted.  
>   
> I struggle with the loss of my brother and losing my kids. Development became an escape from that pain. Something to keep my mind occupied when life got heavy.
>
> Click to expand...
>
> Click to collapse

  
Hey, thanks for all you did. I'm sorry to hear about your family, that's a kind of awful most of us can't imagine. Reddit is toxic, half of it is bots and the other half is entitled. Don't let it get you down.  
  
If you need somewhere to belong, in my experience XDA is a good choice regardless of the devices you work on (as is less social media in general, most of it is just terrible in 2026), though never perfect.  
  
You've made an enormous contribution, and have made it viable for me to get back ownership of my Moto devices - hope you spend your time doing something you enjoy.

## Post #34 — kemical33

**Date shown:** Sunday at 4:36 PM  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90869148

![Screenshot (38).png](https://xdaforums.com/attachments/screenshot-38-png.6427112/ "Screenshot (38).png")

## Post #35 — kemical33

**Date shown:** Sunday at 4:38 PM  
**Permalink:** https://xdaforums.com/t/tool-valhalla-motorola-mediatek-bootloader-unlock.4797906/post-90869153

> [kemical33 said:](https://xdaforums.com/goto/post?id=90869148)
>
> [View attachment 6427112](https://xdaforums.com/attachments/6427112/)​
>
> Click to expand...
>
> Click to collapse

need help not obtaining val protocol XT2513-1
