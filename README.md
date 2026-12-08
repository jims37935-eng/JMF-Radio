# J. Mejia Flow Radio — native Android
Java native views, AndroidX Media3 ExoPlayer and MediaSessionService. No WebView. No bundled music or credentials. No paid dependencies.

## Build free on a computer
1. Install Android Studio from https://developer.android.com/studio. Install Android SDK 35 in SDK Manager and use JDK 17 (Settings > Build Tools > Gradle).
2. Extract this ZIP, open the folder containing settings.gradle. Use Gradle 8.9 with Android Gradle Plugin 8.7.3. This source archive does not include a Gradle wrapper binary. If Studio requests a wrapper, install Gradle 8.9 from https://gradle.org/releases/ and run `gradle wrapper --gradle-version 8.9` in the project folder, then sync. Internet is required to fetch free dependencies.
3. Build > Generate App Bundles or APKs > Generate APKs (menu varies), or run `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`). Output: app/build/outputs/apk/debug/app-debug.apk.
4. Transfer APK to your phone and open in My Files. Allow installation from that source temporarily if prompted. Debug APK is automatically debug-signed. For distribution use Android Studio Generate Signed App Bundle or APK, create and securely keep your own keystore. No Play Store account needed for sideloading.

## Configure and test
- Enter a direct HTTPS MP3/AAC or HLS radio stream URL, not a Suno playlist page. Save settings, then Play. For HLS use a URL ending in .m3u8. No stream is supplied; station is not live.
- Save a YouTube watch/live/channel URL. YouTube opens externally; it is not an embedded player or broadcast tool.
- Eight playlist buttons open Suno externally; private playlists require owner login. No visibility changes.
- Test play/pause, Home button, screen lock, notification controls, Bluetooth/headphone disconnect, network interruption, stop and relaunch. Media3 foreground service is intended to keep active playback running; force stop and device restrictions can interrupt it. Schedule is informational only, Phoenix timezone.
- Android 15 edge-to-edge layout uses fixed top/bottom padding; verify on your phone. Language toggle translates main controls, not all show/genre names.

## Verification limits
Source generated, not compiled or device-tested here. Android SDK and Gradle are unavailable in the creation environment. No actual APK is included. No money or Suno download credits used. Review broadcasting rights before streaming music publicly.
