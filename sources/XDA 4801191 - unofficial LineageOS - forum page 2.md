---
type: research
created: 2026-12-23
source: "https://xdaforums.com/t/4801191/page-2"
---

# Unofficial LineageOS vegas26 — forum page 2

**Retrieved:** 2026-12-23  
**Capture:** public page via stealth-fetch; parsed locally to post-only Markdown.  
**Coverage:** posts in this capture: 6. Forum thread and post numbers are preserved in headings/permalinks.  
**Evidence class:** public forum reports, not independent validation on Brad's unit.

## Post #21 — kxrmajui38

**Date shown:** Dec 1, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90839945

sim and modem (stock and patched) works. calls work. sms works, 5g works, 4g lte works. battery report works, bluetooth audio works. all 3 cameras work (after the fix from above),   
  
fingerprint does not work  
Face unlock does not work  
  
vibration did not work. (fix below)  
`[I]another fix for the nov 13 vegas26 build on my XT2617V. vibration was dead. logcat showed hal_vibrator_default getting denied when it tried to write to state and activate. the vendor policy had labels for a different i2c path.
on my phone the motor is under /devices/platform/soc/11281000.i2c/i2c-11/11-005a/leds/vibrator/. i added sysfs_vibrator labels for state, activate, duration, vmax, and vmax_max there and rebuilt the policy. felt the test pulse after reboot, with SELinux still enforcing.`[/I]

## Post #22 — kxrmajui38

**Date shown:** Dec 1, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90840101

fingerprint is working now, face unlock setup shows up, and fixed video in the built-in camera too. (was broken before)  
  
`[I]fingerprint was a selinux issue. the FPC driver loaded, but the HAL got denied trying to write to clk_enable. i labeled /devices/virtual/fingerprint/fpc_spi as sysfs_fpc and gave hal_fingerprint_default access to that directory and its controls. after reboot the reader registered and fingerprint setup worked.
for face unlock i pulled the stock Moto face HAL and its libs from slot A, added the AIDL service declaration and the selinux rules it needed, and grew vendor_b by 42 MiB to fit it. Lineage now registers both sensors and opens face enrollment. still need to test an actual face unlock. SELinux is enforcing.
the photo fix from above got all 3 cameras working, but Aperture was still crashing as soon as i switched to video. eglChooseConfig() was returning success with zero matches when CameraX asked for EGL_RECORDABLE_ANDROID. i patched it to check the count and retry without that flag for SDR video. rebuilt it into the ROM and tested a clip with sound. it records and plays back in the built-in camera now.`[/I]  
  
also [@RomLord14495](https://xdaforums.com/m/8593085/) could you publish your Vegas device trees and patches to github?  
  
  
more ainfo below  
`fingerprint, face unlock, and video in the built-in camera are working now. here’s what changed since my last post:
[LIST]
[*][B]fingerprint:[/B] label /devices/virtual/fingerprint/fpc_spi as sysfs_fpc and give hal_fingerprint_default access to that directory and its control files. that brought fingerprint back in Settings.
[*][B]aperture video:[/B] CameraX’s eglChooseConfig was returning success with zero matches. in OpenGlRenderer, check the match count and, for SDR only, retry without EGL_RECORDABLE_ANDROID if there are zero matches. the HDR path stays as-is. I could record and play back video after that.
[*][B]face enrollment:[/B] port the stock Motorola AIDL face service and libFaceUnlock.so from matching XT2617V firmware. set Settings’ config_face_enroll_hal_owns_camera to true so Settings and the HAL don’t fight over the front camera. the vendor policy needs the cameraserver → hal_face_default Binder callback plus the face HAL’s graphics allocator and buffer access.
[*][B]face unlock after wake:[/B] enrollment worked before this last fix, but I still got “hardware not available” on some double-tap wakes. the face HAL was restarting because the camera callback thread got stuck during shutdown. the Motorola libcamera2ndk_vendor.so expects the older AHandler layout. changing that blob’s DT_NEEDED from libstagefright_foundation.so to the ROM’s existing libstagefright_foundation-v33.so fixed it. leave the unversioned library in place for the rest of the ROM`  
[/LIST]

## Post #23 — RomLord14495

**Date shown:** Dec 2, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90841456

> [kxrmajui38 said:](https://xdaforums.com/goto/post?id=90839788)
>
> got nov 13 vegas build running on my st moto g power 2026 (XT2617V / vegas26). and flashed matching stock to slot B first, including lk.  
>   
> it got stuck on boot logo (spinning forever) at first. the boot log showed system\_server crashing because com.oem.euiccpartnerapp requests android.permission.FORCE\_STOP\_PACKAGES and has no entry for it in /product/etc/permissions. i added an explicit deny for that permission and rebuilt the matching AVB metadata. that got me through to setup. haven’t tested esim yet.  
>   
> the camera was crashing too. camerahalserver needed this symlink:  
>   
> /vendor/lib64/mtk000\_mipi\_raw\_IdxMgr.so → /vendor/lib64/mt6835/mtk000\_mipi\_raw\_IdxMgr.so  
>   
> added that and the camera works now. figured i’d post both fixes in case they help with the next build.  
> also, did you ever get your overclock running on vegas26? if you have the source patch i’d love to see it.  
>   
> (camera works for photos, video still crashing)
>
> Click to expand...
>
> Click to collapse

[@evoxdl](https://xdaforums.com/m/13390589/)

## Post #24 — RomLord14495

**Date shown:** Dec 5, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90846189

there won't be a 2nd build for any of it.  
> [kxrmajui38 said:](https://xdaforums.com/goto/post?id=90840101)
>
> fingerprint is working now, face unlock setup shows up, and fixed video in the built-in camera too. (was broken before)  
>   
> `[I]fingerprint was a selinux issue. the FPC driver loaded, but the HAL got denied trying to write to clk_enable. i labeled /devices/virtual/fingerprint/fpc_spi as sysfs_fpc and gave hal_fingerprint_default access to that directory and its controls. after reboot the reader registered and fingerprint setup worked.
> for face unlock i pulled the stock Moto face HAL and its libs from slot A, added the AIDL service declaration and the selinux rules it needed, and grew vendor_b by 42 MiB to fit it. Lineage now registers both sensors and opens face enrollment. still need to test an actual face unlock. SELinux is enforcing.
> the photo fix from above got all 3 cameras working, but Aperture was still crashing as soon as i switched to video. eglChooseConfig() was returning success with zero matches when CameraX asked for EGL_RECORDABLE_ANDROID. i patched it to check the count and retry without that flag for SDR video. rebuilt it into the ROM and tested a clip with sound. it records and plays back in the built-in camera now.`[/I]  
>   
> also [@RomLord14495](https://xdaforums.com/m/8593085/) could you publish your Vegas device trees and patches to github?  
>   
>   
> more ainfo below  
> `fingerprint, face unlock, and video in the built-in camera are working now. here’s what changed since my last post:
> [LIST]
> [*][B]fingerprint:[/B] label /devices/virtual/fingerprint/fpc_spi as sysfs_fpc and give hal_fingerprint_default access to that directory and its control files. that brought fingerprint back in Settings.
> [*][B]aperture video:[/B] CameraX’s eglChooseConfig was returning success with zero matches. in OpenGlRenderer, check the match count and, for SDR only, retry without EGL_RECORDABLE_ANDROID if there are zero matches. the HDR path stays as-is. I could record and play back video after that.
> [*][B]face enrollment:[/B] port the stock Motorola AIDL face service and libFaceUnlock.so from matching XT2617V firmware. set Settings’ config_face_enroll_hal_owns_camera to true so Settings and the HAL don’t fight over the front camera. the vendor policy needs the cameraserver → hal_face_default Binder callback plus the face HAL’s graphics allocator and buffer access.
> [*][B]face unlock after wake:[/B] enrollment worked before this last fix, but I still got “hardware not available” on some double-tap wakes. the face HAL was restarting because the camera callback thread got stuck during shutdown. the Motorola libcamera2ndk_vendor.so expects the older AHandler layout. changing that blob’s DT_NEEDED from libstagefright_foundation.so to the ROM’s existing libstagefright_foundation-v33.so fixed it. leave the unversioned library in place for the rest of the ROM`  
> [/LIST]
>
> Click to expand...
>
> Click to collapse

no 2nd build I'm actually taking the roms and source down i am no longer developing for Motorola devices,nor am I releasing my Crusher Expolit to unlock Qualcomm Moto Bootloaders from 2013-present straight to bug bounty,along with my Kree/Tee Map blankflash all of it,if you would like to work on the code feel pleased to dm and let me but I won't release the source if u just plan on using ai which I hope not/won't allow it.

## Post #25 — kxrmajui38

**Date shown:** Dec 7, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90848777

> [RomLord14495 said:](https://xdaforums.com/goto/post?id=90846189)
>
> there won't be a 2nd build for any of it.  
>   
> no 2nd build I'm actually taking the roms and source down i am no longer developing for Motorola devices
>
> Click to expand...
>
> Click to collapse

Alright man no problem. I've no interest in working on it alone so if you are dropping it, I will as well. Also don't forget we appreciate all the work you did so far so thanks for that. Have fun with whatever you end up doing next.

## Post #26 — RomLord14495

**Date shown:** Dec 7, 2026  
**Permalink:** https://xdaforums.com/t/unofficial-lineage-os-lineage-recovery-g-play-2026.4801191/post-90848780

> [kxrmajui38 said:](https://xdaforums.com/goto/post?id=90848777)
>
> Alright man no problem. I've no interest in working on it alone so if you are dropping it, I will as well. Also don't forget we appreciate all the work you did so far so thanks for that. Have fun with whatever you end up doing next.
>
> Click to expand...
>
> Click to collapse

I will work on it together ![❤️](https://cdn.jsdelivr.net/joypixels/assets/6.6/png/unicode/64/2764.png "Red heart    :heart:") with u FINALLY SOME HELP dm
