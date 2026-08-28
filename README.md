# DumberOS WebView prebuilt

This repository contains the arm64 WebView prebuilt used by DumberOS. The APK is
stored with Git LFS.

## Current prebuilt

- Package: `com.android.webview`
- Version: `152.0.7977.64` (`797706401`)
- Source: LineageOS `android_external_chromium-webview_prebuilt_arm64`, commit
  `a6b23644f0d2e9e01d51640dcc57f088f45e9059`
- Source APK SHA-256:
  `3e887b1b3bcd8b4315f0714043d5d16fc1c4db3ea851186d8bf00c3c19a1944b`
- DumberOS APK SHA-256:
  `97b4d93c324774cbe6fa89d075183aa552f9e061025808dfd8b2fe915ae6bc59`

The LineageOS prebuilt contains both arm64 and armeabi-v7a WebView engine
libraries. To preserve this repository's established arm64-only layout and keep
the GSI within its OTA image-size budget, only `lib/armeabi-v7a/**` is removed.
All other non-signature ZIP entries are unchanged from the source APK.

After removing those entries, the APK is zip-aligned and signed with the public
AOSP platform test key. The Android build signs the prebuilt again with the
configured system certificate when producing a DumberOS image.
