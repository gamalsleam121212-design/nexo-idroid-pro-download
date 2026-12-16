# NEXO iDroid PRO

An iOS-style home screen that runs as an ordinary Android app on top of the original iDroid
panel. No root, no Google services, no system files touched.

## Download

Latest: **v1.5**

https://github.com/gamalsleam121212-design/nexo-idroid-pro-download/releases/latest

Direct APK:

https://github.com/gamalsleam121212-design/nexo-idroid-pro-download/releases/download/v1.5/NEXO-iDroid-PRO-1.5.apk

- arm64-v8a only
- Android 10 (API 29) and newer
- ~7.8 MB, signed with v1 + v2 + v3 so Android 10 and Huawei installers accept it

SHA-256 of the APK:
`319b0ebc17fefb3da06771b97d0a3b1c90888ba329daa1d7e6af5d76c252eeb9`

## What v1.5 fixes

- The app window (`NexoAppActivity`) was opened by the home screen but never declared in
  `AndroidManifest.xml`, so Android could not resolve it and the app closed straight back to
  the device home screen. It is declared now.
- Every home-screen lifecycle callback is guarded, so a wallpaper, status bar or iOS session
  that fails on one device shows nothing instead of closing the app.
- Lock screen is off by default and never shows while moving between NEXO's own apps.
- Signed with v1, v2 and v3.

The source code is kept in a private repository.
