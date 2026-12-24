---
type: research
created: 2026-12-23
source: "https://xdaforums.com/t/4799348/page-2"
---

# TWRP / OrangeFox recovery — forum page 2

**Retrieved:** 2026-12-23  
**Capture:** public page via stealth-fetch; parsed locally to post-only Markdown.  
**Coverage:** posts in this capture: 20. Forum thread and post numbers are preserved in headings/permalinks.  
**Evidence class:** public forum reports, not independent validation on Brad's unit.

## Post #21 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716245

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716239)
>
> bro thst wasnt a good idea it boots and has a black screen but adb detects it as recovery now my phone is in a bootloop,can u help me with the fixes i dont want PB i just want regular TWRP/Orangefox.in the meantime ill stick with my twrp it works for what i need it for
>
> Click to expand...
>
> Click to collapse

it just needs some tweaking adb does detect it as a recovery but black screen

## Post #22 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716248

> [palmbeach05 said:](https://xdaforums.com/goto/post?id=90716241)
>
> I'd test things out myself to see what else it works on, I have the 2025 power (vegas) but I'm also waiting for a 17 soak test (I signed up for it, whether I get selected is unknown). Plus outside of gsi, not much of a reason for me to get experimental
>
> Click to expand...
>
> Click to collapse

let me know becasue its interesting that it boots on the 2025 kansas model

## Post #23 — evoxdl

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716249

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716239)
>
> bro thst wasnt a good idea it boots and has a black screen but adb detects it as recovery now my phone is in a bootloop,can u help me with the fixes i dont want PB i just want regular TWRP/Orangefox
>
> Click to expand...
>
> Click to collapse

That's strange ![😧](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f627.png "Anguished face    :anguished:") your recoveries are booting so I thought reverse, I even flashed moto g play 2026 Android 16 super and vendor boot image on moto g 2025 and it also work.  
  
Yes I can help with fixes or you can modify that tree with your dtb and vendor modules  
  
EDIT:  
blackscreen reason was these modules were missing  
> dsi-panel-mot-boe-ft8057m-667-hdplus-dphy-vdo-120hz.ko  
> dsi-panel-mot-csot-td4160-667-hdplus-dphy-vdo-120hz.ko  
> dsi-panel-mot-tm-nt36528a-667-hdplus-dphy-vdo-120hz.ko
>
> Click to expand...
>
> Click to collapse

## Post #24 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716262

> [evoxdl said:](https://xdaforums.com/goto/post?id=90716249)
>
> That's strange ![😧](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/1f627.png "Anguished face    :anguished:") your recoveries are booting so I thought reverse, I even flashed 2026 Android 16 super and vendor boot image on 2025 and it also work.  
>   
> Yes I can help with fixes or you can modify that tree with your dtb and vendor modules
>
> Click to expand...
>
> Click to collapse

well the phone has the same chipset.mine only has android 16 vendor im pretty sure the 2025 came out with android 15,ill try to flash the super hopefully i dont end up with a brick, what's interesting is it's probably because of a different vendor image yours is older and send me your vendor image I'm going to try to flash it (a little science experiment) and see if your twrp boots,if it does we just opened up a can of worms,and may be able to make 1 twrp for multiple models for 2025/2026,only things that would need changed is the device model/platform target. I'm going to try to flash this on my power and see if it boots this is going to be interesting.was your a play model or the regular moto g.i appreciate the help bro.im waiting on GitHub to finish uploading my lineage tree,maybe you can build lineage from my tree that will work on the 25.i only built twrp/orange fox because I was bored and depressed bro,I've been going through a lot and haven't been feeling the best honestly.i need a friend

## Post #25 — evoxdl

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716273

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716262)
>
> well the phone has the same chipset.mine only has android 16 vendor im pretty sure the 2025 came out with android 15,ill try to flash the super hopefully i dont end up with a brick, what's interesting is it's probably because of a different vendor image yours is older and send me your vendor image I'm going to try to flash it (a little science experiment) and see if your twrp boots,if it does we just opened up a can of worms,and may be able to make 1 twrp for multiple models for 2025/2026,only things that would need changed is the device model/platform target. I'm going to try to flash this on my power and see if it boots this is going to be interesting.was your a play model or the regular moto g.i appreciate the help bro.im waiting on GitHub to finish uploading my lineage tree,maybe you can build lineage from my tree that will work on the 25.
>
> Click to expand...
>
> Click to collapse

It's a regular moto g 5g 2025 updated to android 16, you should first try stock vendor boot instead of super   
I tried xt21617 stock vendor boot and it was black screen on recovery

## Post #26 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716276

> [evoxdl said:](https://xdaforums.com/goto/post?id=90716273)
>
> It's a regular moto g 5g 2025 updated to android 16, you should first try stock vendor boot instead of super  
> I tried xt21617 stock vendor boot and it was black screen on recovery
>
> Click to expand...
>
> Click to collapse

Can u send it I dont have good Internet to wait for another 5gb download,send me your boot,vendor/vendor\_boot.i am going to try something.im thinking it's because of different vendor images,vendor boot doesn't contain all the hardware info only minor stuff but the full vendor image does

## Post #27 — evoxdl

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716280

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716276)
>
> Can u send it I dont have good Internet to wait for another 5gb download,send me your boot,vendor/vendor\_boot.i am going to try something.im thinking it's because of different vendor images,vendor boot doesn't contain all the hardware info only minor stuff but the full vendor image does
>
> Click to expand...
>
> Click to collapse

## Post #28 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716282

Alright I'm going to see if that boots,if it does I'll reflash your twrp,and if it does then we know it's a vendor problem.

## Post #29 — evoxdl

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716287

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716282)
>
> Alright I'm going to see if that boots,if it does I'll reflash your twrp,and if it does then we know it's a vendor problem.
>
> Click to expand...
>
> Click to collapse

If it does not then may be a module is missing that Nevada needs but I do not think vendor.img problem I will check this tomorrow

## Post #30 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716290

Very interesting it refuses to flash.pre flash validation failure.i just forked your tree and swapped out dtb and modules and rebuilding

## Post #31 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716344

I merged   
> [evoxdl said:](https://xdaforums.com/goto/post?id=90716287)
>
> If it does not then may be a module is missing that Nevada needs but I do not think vendor.img problem I will check this tomorrow
>
> Click to expand...
>
> Click to collapse

I merged our trees together and currently rebuilding,I may still have to change the recovery fsatb for touch

## Post #32 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716434

well guess what vibration works nows,still had no touch had to incorperate my touch configs in the fstab and swap out vendors i will release updated build in a few minutes thanks to [@evoxdl](https://xdaforums.com/m/13390589/) im currently testing if decryting works/fastbootd/slot switching i had to add a few extra things to incorperate that stuff  
  
  
  
update no fastbootd we are going to have to live without that,mtp works vibration error 6 for decrption testing without pin and adding latemount back

## Post #33 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716593

updated build in the first post!!!!!!!!!!!

## Post #34 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90716807

Everything is fixed rebuilding now I'll update post in a few minutes.this build should work on the moto g 2025/2026 Play models and regular moto g orangefox will be delayed use the old image for now,it won't contain the fixes that twrp has but it works with dfe zip.

## Post #35 — RomLord14495

**Date shown:** Aug 29, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717013

Updated builds in first post Orangefox coming later today

## Post #36 — RomLord14495

**Date shown:** Aug 30, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717667

OrangeFox is almost stable there's a small display bug I am investigating it.

## Post #37 — billa

**Date shown:** Aug 30, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717680

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90716434)
>
> Update no fastbootd we are going to have to live without that,mtp works vibration error 6 for decrption testing without pin and adding latemount back
>
> Click to expand...
>
> Click to collapse

  
FastbootD doesn't work on any Moto custom recovery by others, unless you can get it to work.

## Post #38 — RomLord14495

**Date shown:** Aug 30, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717688

> [billa said:](https://xdaforums.com/goto/post?id=90717680)
>
> FastbootD doesn't work on any Moto custom recovery by others, unless you can get it to work.
>
> Click to expand...
>
> Click to collapse

It works everything works,can even be flashed to the 25 models.The 25 models will hold the nevada name though a simple edit of the source and that's fixed

## Post #39 — billa

**Date shown:** Aug 30, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717697

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90717688)
>
> It works everything works,can even be flashed to the 25 models.The 25 models will hold the nevada name though a simple edit of the source and that's fixed
>
> Click to expand...
>
> Click to collapse

  
So for the G-Play-2024, G-5G-2024 and Stylus-2024 which one should I flash?  
Do I flash recovery or boot\_vendor partition?  
Also whenever you get a chance pm me the Valhalla exe so I can unlock the G-5G-2024 Verizon.

## Post #40 — RomLord14495

**Date shown:** Aug 30, 2026  
**Permalink:** https://xdaforums.com/t/recovery-twrp-orangefox-moto-g-play-moto-g-2026.4799348/post-90717769

> [billa said:](https://xdaforums.com/goto/post?id=90717697)
>
> So for the G-Play-2024, G-5G-2024 and Stylus-2024 which one should I flash?  
> Do I flash recovery or boot\_vendor partition?  
> Also whenever you get a chance pm me the Valhalla exe so I can unlock the G-5G-2024 Verizon.
>
> Click to expand...
>
> Click to collapse

those are qualcom devices it might boot i doubt it
