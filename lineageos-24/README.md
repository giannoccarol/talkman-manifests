# cityman and talkman — LineageOS 24.0 (Android 17) manifests

| Manifest | Phone | Status (2026-12-25) |
|---|---|---|
| `cityman_a17_manifest.xml` | Lumia 950 XL (cityman, MSM8994) | released, `lineage-24.0-20261221-cityman` |
| `talkman_a17_manifest.xml` | Lumia 950 (talkman, MSM8992) | released, `lineage-24.0-20261223-talkman` |

Both use the same kernel branch (`lineage-24-cityman` of `android_kernel_mmo_msm8994`: its `Image.gz-dtb` carries
the talkman and cityman DTBs) and the same patches. Only one of the two device trees can be in a tree at a time:
they define the same Soong modules.

## Build

```
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs --depth=1 -g default,-darwin,-mips
mkdir -p .repo/local_manifests
cp cityman_a17_manifest.xml .repo/local_manifests/    # or talkman_a17_manifest.xml
repo sync -c -j8 --no-clone-bundle --no-tags
/path/to/this/dir/apply-patches.sh "$PWD"
source build/envsetup.sh
export WITH_ADB_INSECURE=true
lunch lineage_cityman-cp2a-userdebug                    # or lineage_talkman-cp2a-userdebug
m bacon
```

`apply-patches.sh` applies the Ultra-Legacy-Hippeastrum legacy support patches (written for 23.2) and `patches/`;
its header lists the legacy patches it skips and why. The projects and most patches are the Android 16 ones,
explained in `../lineageos-23/README.md`. New for 24.0: GCC 4.9 prebuilts and `vendor/lineage/0001` (24.0 dropped
GCC for kernels), `hardware/qcom-caf/bt` `lineage-23.2-caf` (dropped from the 24.0 manifest),
`vendor/qcom/opensource/power/0001` (no AIDL DisplayConfig on legacy display HALs), the forward ports
`frameworks/base/0102` and `hardware/qcom-caf/common/0101`, `frameworks/base/0003` (shade colours after display
blanking) and `0006`-`0008` (the PIN pad draws all its frames in time also when the digits are typed fast),
`packages/modules/Permission/0001` (Google Play services crashed on a safety source that only Google's
own module declares; reported by EpicLPer), and `packages/apps/Settings/0005` with `frameworks/base/0009` for the
iris unlock of `vendor/cityman-iris`: a registration and a test of the device's own in the page of the face unlock,
and a sign on the lock screen while the sensor looks. Both are off until an overlay turns them on.

## Credits

LineageOS; Ultra-Legacy-Hippeastrum (acroreiser / Yaroslav Zviezda, Lost-Entrepreneur439, and the authors of the
patches they carry: phh, Adithya R, Roman Stratiienko, davigamer987); davigamer987 (now dvg987) for the msm8994
HALs and the OnePlus 2 Android 16 tree used as reference; GuaiYiHu / xiaomi-classic-dev for the leo/libra kernel
backports and the MSM8994 Android 17 reference; LineageOS-UL for the generic audio HAL and the msm8994 GPS HAL;
Android4Lumia950 (djokcho, EpicLPer, sonic011gamer, j0sh1x and the community) for the Lumia 950/950 XL port this
work builds on: the talkman device and vendor trees (sonic011gamer's talkman port and Lumia 950 blobs with the
MSM8992 firmware, EpicLPer's sensors, NFC and GNSS work, djokcho's maintenance) and the talkman DT in the mmo
kernel. VoLTE: Pierre-Hugues Husson (phhusson) for the IMS stack (github.com/phhusson/ims), krazey for the
LineageOS fork (github.com/krazey/ims), amikhasenko (rnnoise android-build) and ewan-xu (AEC3) for its audio
submodules. Per-device credits: `README-cityman.md` and `README-talkman.md` in the device trees.
