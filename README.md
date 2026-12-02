# Local manifest for Xiaomi Mi A2 Lite (daisy)

Local manifest for building Android 17 with Linux 4.19 kernel on Xiaomi Mi A2 Lite (`daisy`).
Tested on LineageOS 24.0; trees can be adapted for other Android 17 AOSP-based ROMs.

## Usage

Copy `local_manifest.xml` to `.repo/local_manifests/daisy.xml` in your ROM source tree and sync:

```bash
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
```

Example build (LineageOS 24.0):

```bash
source build/envsetup.sh
lunch lineage_daisy-cp2a-userdebug
m bacon
```

## Credits
- [ximi-daisy](https://github.com/ximi-daisy)
- [imren0x/msm-4.19](https://github.com/imren0x/msm-4.19)
- [LineageOS](https://github.com/LineageOS)
