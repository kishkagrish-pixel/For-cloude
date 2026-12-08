# Bizarre Chess Android project

This project packages the supplied web game in a Cordova Android WebView.

## Build requirements
- Node.js 20+
- Java JDK 17
- Android SDK (install Android SDK Platform 35 and Build Tools)
- Android command-line tools configured in ANDROID_HOME

## Build
```bash
npm install
npx cordova platform add android
npx cordova build android --release
```

The unsigned/release APK is normally created under:
`platforms/android/app/build/outputs/apk/release/`

For a debug APK use:
```bash
npx cordova build android
```
which is normally created under:
`platforms/android/app/build/outputs/apk/debug/`

## Notes
- Application ID: `com.bizarrechess.game`
- App name: `Bizarre Chess`
- Version: `1.2.33`
- The supplied game source has been preserved; the HTML runtime marker was changed from iOS to Android and the iOS-only stylesheet was removed.
- A real Android build and on-device test are still required. This archive is a build project, not a compiled APK.
