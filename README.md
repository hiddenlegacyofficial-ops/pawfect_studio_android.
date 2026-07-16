# Pawfect Studio for Android

Android Trusted Web Activity wrapper for the free Pawfect Studio PWA.

## App details

- Package: `com.pawfectstudio.app`
- Minimum Android: 5.0 (API 21)
- Target Android API: 35
- Hosted app: `https://pawfect-studio.hiddenlegacy-officia.chatgpt.site/`
- No embedded API keys
- No location, contacts, camera, broad photo-library or notification permission

## Build a test APK for free

Push this folder to a GitHub repository. The included GitHub Actions workflow builds an installable debug APK automatically. Open **Actions → Build Pawfect Android APK**, choose **Run workflow**, and download the `pawfect-studio-android` artifact after the build succeeds.

## Play Store release later

Create a private production signing key and store it only in GitHub Actions secrets or another approved secret store. Never commit the keystore or its passwords. Build a signed Android App Bundle (`.aab`), then add the final Play App Signing SHA-256 certificate fingerprint to the website's `/.well-known/assetlinks.json` before release.

The current debug build is for direct device testing. Until Digital Asset Links are configured with the final signing certificate, Android may display the website in a Custom Tab rather than a fully trusted fullscreen activity.
