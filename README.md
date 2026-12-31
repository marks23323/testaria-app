# TestAria Cloud Kitchen Android wrapper

This project packages the supplied V11 HTML app inside an Android WebView.

## Build an APK without installing Android Studio (GitHub Actions)

1. Extract this ZIP on your phone or computer.
2. Create a new GitHub repository (for example, `testaria-android`).
3. Upload the **contents** of this project folder to the repository root. Make sure the `.github/workflows/build-apk.yml` file is included. If uploading from a phone, use GitHub in a browser and enable Desktop site if needed.
4. Open the repository's **Actions** tab. If GitHub asks, enable Actions.
5. The workflow runs automatically after files are pushed to the `main` branch. You can also choose **Build TestAria APK** > **Run workflow**.
6. Open the completed workflow run, scroll to **Artifacts**, and download `TestAria-debug-apk`.
7. Extract the downloaded artifact ZIP. Tap `app-debug.apk` to install it. Android may ask you to allow installs from that browser or file manager; enable it only for the app you trust.

GitHub account sign-in and internet access are required. The APK is a debug build, suitable for testing, not a signed release for Play Store distribution.

## Build locally

Open this folder in Android Studio, install Android SDK Platform 35, sync Gradle, then build the debug APK.

## Important data note

The supplied HTML stores its app records in browser `localStorage` when running in local/practice mode. In this APK, that storage belongs to this app on this device; it does not automatically sync to another phone. Export backups regularly. This wrapper does not add cloud sync, server authentication, or database security.

## Package details
- App label: TestAria Cloud Kitchen
- Application ID: com.minekick.testaria
- Minimum Android: 6.0 (API 23)
- Target SDK: 35
