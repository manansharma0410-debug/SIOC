# Shridhar Institute of Commerce — Android APK

This project wraps the supplied single-file website in a native Android WebView using Capacitor. The website source is kept in `www/index.html`.

## Build

Push this folder's contents to the `main` branch of a GitHub repository. GitHub Actions will build a debug APK automatically. You can also run **Actions → Build Android APK → Run workflow**.

When the workflow finishes, open its run → **Artifacts** → download `shridhar-institute-apk`. The APK is named `shridhar-institute.apk`.

## Notes

- Package ID: `com.shridhar.institute`
- App name: `Shridhar Institute`
- This is a debug APK intended for direct installation/testing, not a Play Store release.
- Firebase-backed live data requires an internet connection. The HTML shell and bundled code are packaged locally.
- Android/Chromium controls the actual refresh rate. The wrapper enables Android hardware acceleration; no APK can force a phone's display or WebView to run above the device's supported refresh rate.
