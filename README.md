# Local manifests for the Pantech EF71 (IM-100) on the mainline kernel

Branches:

- `lineage-19.1`: LineageOS 19.1 (Android 12)
- `lineage-21.0`: LineageOS 21 (Android 14) on LineageOS-UL
- `lineage-24.0`: LineageOS 24 (Android 17)

```
repo init -u https://github.com/LineageOS/android.git -b lineage-19.1 --git-lfs
git clone -b lineage-19.1 https://github.com/Pantech-device-mainline-project/local_manifests .repo/local_manifests
repo sync
```
