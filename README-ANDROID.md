# TEKHYAT Android wrapper

This is an Android WebView/Capacitor wrapper around the existing `game/` web build.
The Electron desktop shell has been removed; the original game assets remain in `game/`.

## Build APK using GitHub Actions (phone-friendly)

1. Create a new empty GitHub repository.
2. Upload the contents of this folder to the repository (not the enclosing ZIP folder).
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. Run **Build Android APK** with **Run workflow**, or push to `main`.
5. Open the completed workflow run, scroll to **Artifacts**, and download `tekhyat-android-debug`.
6. Extract the artifact ZIP; install `app-debug.apk` on your Android phone.

## Notes

- This first build is a debug APK for testing, not a Play Store release.
- The original game uses WebGL/3D assets; performance and touch controls must be tested on the target phone.
- Android clipboard permissions/behavior may differ from desktop. The compatibility shim provides safe browser fallbacks.
- This wrapper does not bypass any online activation or third-party service. Any game-owned web requirements remain.
- Keep the original credits and license notices when redistributing.
