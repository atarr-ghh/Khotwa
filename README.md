# خُطوة – Android APK

This project wraps the supplied خُطوة web app in an Android WebView. The HTML, CSS, JavaScript, and images are bundled llocally so the core app opens without an internet connection. User progress remains in the app's local WebView storage on that device.

## Build an APK with GitHub Actions
1. Create a new empty GitHub repository.
2. Upload the contents of this folder (not the enclosing folder) to the repository.
3. Open **Actions** and enable workflows if GitHub asks.
4. Select **Build Khotwa APK** → **Run workflow**.
5. Open the completed run and download **Khotwa-Android-APK** under Artifacts.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android. You may need to allow installation from your browser/files app.

The APK is a debug build for testing and direct installation, not a Play Store release build.
