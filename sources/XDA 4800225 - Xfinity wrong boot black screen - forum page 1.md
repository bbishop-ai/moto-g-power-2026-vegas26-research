---
type: research
created: 2026-12-23
source: "https://xdaforums.com/t/4800225/"
---

# Xfinity wrong boot/init — black screen and preloader recovery claims

**Retrieved:** 2026-12-23  
**Capture:** public page via stealth-fetch; parsed locally to post-only Markdown.  
**Coverage:** posts #1–#20 (20 posts).  
**Evidence class:** sibling-model Xfinity forum reports, not validation on XT2617V/vegas26.

## Post #1 — ftbbbbbni

**Date shown:** Sep 1, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90720494

So I enede up with a rooted phone then after ended up flashing wrong init, in win 11 device manager it loads mediatek preloader...driver then then it reboots or something, over and over it shows nothing on screen and no lights , software fix only sees it if i tell it the imei but "its realy not seeing it" i have to actually cancel resecue in the end " anybody know how to recover it? any help would be greatly appreciated , all previous rooting with logs and alll was done on friends laptop with no access now to look at.

## Post #2 — Vale | CustRom401

**Date shown:** Sep 1, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90721370

Your phone probably ended up in EDL (Emergency Download Mode). Maybe you can find a tool like [this](https://xdaforums.com/t/dev-motorola-unbrick-tool.4491309/). Or try it with your model. But since your phone is a newer model tools like that probably aren't made compatible yet...  
Hope I could at least help a bit!

## Post #3 — ftbbbbbni

**Date shown:** Sep 1, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90721645

> [Vale | CustRom401 said:](https://xdaforums.com/goto/post?id=90721370)
>
> Your phone probably ended up in EDL (Emergency Download Mode). Maybe you can find a tool like [this](https://xdaforums.com/t/dev-motorola-unbrick-tool.4491309/). Or try it with your model. But since your phone is a newer model tools like that probably aren't made compatible yet...  
> Hope I could at least help a bit!
>
> Click to expand...
>
> Click to collapse

Ty, I will try later today and let you know

## Post #4 — ftbbbbbni

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722573

> [Vale | CustRom401 said:](https://xdaforums.com/goto/post?id=90721370)
>
> Your phone probably ended up in EDL (Emergency Download Mode). Maybe you can find a tool like [this](https://xdaforums.com/t/dev-motorola-unbrick-tool.4491309/). Or try it with your model. But since your phone is a newer model tools like that probably aren't made compatible yet...  
> Hope I could at least help a bit!
>
> Click to expand...
>
> Click to collapse

hey i tried it and like you were saying its so new..sucks I just bought it for my daugter , and I now remember accidentally putting it into edl mode with a tool callled tftunlock, do you think sice its not in the list of the moto edl tool you suggested, since it is just bootlooping without anything on screen that i could use anither tool or command to get it to reboot into bootloader mode or somethng? i really really appreciate your help thank you sooo much.

## Post #5 — Vale | CustRom401

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722652

Can you please connect it to your PC an look for a connection in the Device Manager? It should be in Ports & coms or something similar. Something like this should appear:  
Qualcomm HS-USB QDLoader 9008 (COMxx)

## Post #6 — ftbbbbbni

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722812

> [Vale | CustRom401 said:](https://xdaforums.com/goto/post?id=90722652)
>
> Can you please connect it to your PC an look for a connection in the Device Manager? It should be in Ports & coms or something similar. Something like this should appear:  
> Qualcomm HS-USB QDLoader 9008 (COMxx)
>
> Click to expand...
>
> Click to collapse

its a mediatek , it keeps showing it under ports as mediatek preloader, then it goes away , on a loop "MediaTek PreLoader USB VCOM (Android) "

## Post #7 — evoxdl

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722848

> [ftbbbbbni said:](https://xdaforums.com/goto/post?id=90722812)
>
> its a mediatek , it keeps showing it under ports as mediatek preloader, then it goes away , on a loop "MediaTek PreLoader USB VCOM (Android) "
>
> Click to expand...
>
> Click to collapse

have you tried to get to fastboot mode by holding vol down button ?  
download the attached zip file and unzip it  
  
install pyserial  
> pip install pyserial
>
> Click to expand...
>
> Click to collapse

run mtkbootcmd.py FASTBOOT  
> python3 mtkbootcmd.py FASTBOOT
>
> Click to expand...
>
> Click to collapse

if success this will be output  
> PS D:\SortZone\py\lab> python3 mtkbootcmd.py FASTBOOT  
> Listening for ports!  
> Found COM6 with description: MediaTek PreLoader USB VCOM (Android) (COM6)  
> HWID: USB VIDID=0E8D:2000 SER= LOCATION=1-2  
> PORT: COM6  
> Initializing port: COM6  
> b'FASTBOOT' cmd sent
>
> Click to expand...
>
> Click to collapse

## Post #8 — ftbbbbbni

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722918

> [evoxdl said:](https://xdaforums.com/goto/post?id=90722848)
>
> have you tried to get to fastboot mode by holding vol down button ?  
> download the attached zip file and unzip it  
>   
> install pyserial  
>   
> run mtkbootcmd.py FASTBOOT  
>   
> if success this will be output
>
> Click to expand...
>
> Click to collapse

ok I was able to get a ouput of it  
  
Found COM39 with description: MediaTek PreLoader USB VCOM (Android) (COM39)  
HWID: USB VIDID=0E8D:2000 SER= LOCATION=1-3  
PORT: COM39  
Initializing port: COM39

## Post #9 — evoxdl

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722935

> [ftbbbbbni said:](https://xdaforums.com/goto/post?id=90722918)
>
> ok I was able to get a ouput of it  
>   
> Found COM39 with description: MediaTek PreLoader USB VCOM (Android) (COM39)  
> HWID: USB VIDID=0E8D:2000 SER= LOCATION=1-3  
> PORT: COM39  
> Initializing port: COM39
>
> Click to expand...
>
> Click to collapse

oh it seems it is not working  
it is stuck at Initializing port: COM39  
may be it rebooted before it was able to initialize , try running the command again when the preloader port disappears from device manager or try different ports  
if it still not works may be you should wait for the battery to die or manually remove the battery

## Post #10 — ftbbbbbni

**Date shown:** Sep 2, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90722945

> [evoxdl said:](https://xdaforums.com/goto/post?id=90722935)
>
> oh it seems it is not working  
> it is stuck at Initializing port: COM39  
> may be it rebooted before it was able to initialize , try running the command again when the preloader port disappears from device manager or try different ports  
> if it still not works may be you should wait for the battery to die or manually remove the battery
>
> Click to expand...
>
> Click to collapse

ok ty so much for these tips I have alot more faith now that it will work soon , I will let you know what happens with it.

## Post #11 — RomLord14495

**Date shown:** Sep 4, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90726392

Try to force hold all the buttons mostly the volume down and power buttons.it will either reboot or stay stuck on the preloader   
Let me dig up something old but it might work

## Post #12 — RomLord14495

**Date shown:** Sep 4, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90726398

Download and install the MediaTek drivers for Windows. Unzip the driver ZIP I’m providing below and run the Driver Installer 1632 setup. You will need to reboot your computer after the installation.  
  
The MTK Boot Mode Selector is also included in the same driver ZIP. It’s an older tool that works with some older MediaTek devices, so it’s worth a shot if your device is stuck in Preloader mode. The tool can detect devices while they’re in Preloader mode and attempt to force them into Fastboot mode.  
  
After installing the drivers and rebooting:  
  
1. Open the MTK Boot Mode Selector.  
2. Make sure Fastboot is selected as the target boot mode.  
3. Click the button to run the operation.  
4. Connect the phone while it is in Preloader mode and see if the tool detects it.  
5. It’s recommended to unplug any other phones or MediaTek devices from your computer to prevent the tool from communicating with the wrong device.  
  
«Compatibility note: This is an older tool intended primarily for older MediaTek devices. It may not work correctly with newer hardware, and Windows 11 compatibility is not guaranteed. If you're using Windows 11, the tool may fail to detect or communicate with the device. Even so, if your phone is being detected in Preloader mode, it’s worth a shot.»

## Post #13 — RomLord14495

**Date shown:** Sep 4, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90726423

That's strange bro though fr I can cross flash the VZW/retus  
> [ftbbbbbni said:](https://xdaforums.com/goto/post?id=90720494)
>
> So I enede up with a rooted phone then after ended up flashing wrong init, in win 11 device manager it loads mediatek preloader...driver then then it reboots or something, over and over it shows nothing on screen and no lights , software fix only sees it if i tell it the imei but "its realy not seeing it" i have to actually cancel resecue in the end " anybody know how to recover it? any help would be greatly appreciated , all previous rooting with logs and alll was done on friends laptop with no access now to look at.
>
> Click to expand...
>
> Click to collapse

  
images even the gpt and lks and init boots just fine.  
If you flashed an older version though that's a different story.it could of made anti rollback mad,where did u get the firmware

## Post #14 — RomLord14495

**Date shown:** Sep 4, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90726425

I can flash the wrong init\_boot and my device will still function this is very strange.

## Post #15 — ftbbbbbni

**Date shown:** Sep 6, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90728090

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90726425)
>
> I can flash the wrong init\_boot and my device will still function this is very strange.
>
> Click to expand...
>
> Click to collapse

Ok so I believe what happen is I was working on several "kansas" versions and I may have acciedntly put it in edl mode and im not sure how to get out of it, i was thinking over my steps and I believe it is that way too.

## Post #16 — ftbbbbbni

**Date shown:** Sep 6, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90728091

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90726423)
>
> That's strange bro though fr I can cross flash the VZW/retus  
>   
>   
> images even the gpt and lks and init boots just fine.  
> If you flashed an older version though that's a different story.it could of made anti rollback mad,where did u get the firmware
>
> Click to expand...
>
> Click to collapse

so it from <https://mirrors.lolinet.com/firmware/lenomola/>, i did that first and then unlocked the bootloader and then did a frp bypass with val protocal

## Post #17 — RomLord14495

**Date shown:** Sep 6, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90728450

Bro u should of got the firmware from software fix it would of been newer they have old firmwares on Lolinet if it's not edl mode it's its anti rollback refusing to boot because of roll back counter.did u try that tool I posted?

## Post #18 — RomLord14495

**Date shown:** Sep 9, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90732404

Crash the preloader then flash back stock using mtk client no auth or da needed tested

## Post #19 — RomLord14495

**Date shown:** Nov 14, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90818277

> [ftbbbbbni said:](https://xdaforums.com/goto/post?id=90728090)
>
> Ok so I believe what happen is I was working on several "kansas" versions and I may have acciedntly put it in edl mode and im not sure how to get out of it, i was thinking over my steps and I believe it is that way too.
>
> Click to expand...
>
> Click to collapse

Did u fix bro? I got blankflash if u need it.

## Post #20 — ftbbbbbni

**Date shown:** Nov 15, 2026  
**Permalink:** https://xdaforums.com/t/moto-g-2026-xfinifty-black-screen-after-flashing-wrong-boot-init.4800225/post-90819403

Dude ty , u just made my day, I was trying to get it going just last night, Im so a happy uthat u asked me because I was just asked by someone about doing there's but I was hesitant, now I'll feel better, ur a life saver![😁](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f601.png "Beaming face with smiling eyes    :grin:")![😁](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f601.png "Beaming face with smiling eyes    :grin:")![😁](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f601.png "Beaming face with smiling eyes    :grin:")![😁](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f601.png "Beaming face with smiling eyes    :grin:")![😁](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f601.png "Beaming face with smiling eyes    :grin:")
