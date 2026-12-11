# Local manifests for the Pantech EF71 (IM-100) on the mainline kernel

Branches:

- `lineage-21.0`: LineageOS 21 (Android 14) on LineageOS-UL
- `lineage-24.0`: LineageOS 24 (Android 17)

```
repo init -u https://github.com/LineageOS-UL/android.git -b lineage-21.0 --git-lfs
git clone -b lineage-21.0 https://github.com/Pantech-device-mainline-project/local_manifests .repo/local_manifests
repo sync
```
