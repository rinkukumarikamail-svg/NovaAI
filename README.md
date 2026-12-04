# NOVA AI — Android app project

This Android Studio project wraps your uploaded NOVA AI HTML app in an Android WebView. It keeps the existing black/neon-orange interface and its current JavaScript features, enables local browser storage, supports Android file picking, and requests microphone permission when the embedded page asks for audio capture.

## Build the APK

### Android Studio (Windows/macOS/Linux)
1. Install Android Studio and its Android SDK (API 35).
2. Open this `NOVA-AI-Android` folder in Android Studio.
3. Let Gradle sync finish. Use JDK 17 if prompted.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.
6. Transfer that APK to your Android phone and install it. Android may ask you to allow installs from that file manager/browser.

### Build from an Android phone using GitHub Actions
1. Create a GitHub repository and upload all files in this folder.
2. Open the repository's **Actions** tab.
3. Choose **Build NOVA AI APK**, then **Run workflow**.
4. When the workflow finishes, open its run and download the `NOVA-AI-debug-apk` artifact. Extract it to get `app-debug.apk`.

## First launch
- The original HTML asks for a Gemini API key and stores it in this browser's local storage. Get a key from https://aistudio.google.com/app/apikey.
- The key is stored on the device by the existing HTML app. This is convenient for personal testing, but it is not safe for a publicly distributed app. For a public release, move Gemini requests to a secure backend and never embed a private API key in the APK.
- The original HTML depends on external CDN assets and Google Fonts, so an internet connection is needed for the full UI and AI calls.

## Important feature notes
- This is an Android WebView wrapper around the supplied HTML, not a native rewrite.
- Chat and features implemented by the supplied HTML remain available as supported by its API access and device WebView.
- Image/video generation buttons call the model/API names already present in the HTML. Availability depends on whether those model names and the Interactions API are enabled for your Gemini account; this wrapper cannot guarantee provider access.
- Speech recognition support depends on the Android System WebView implementation. Audio permission handling is included, but speech recognition may require Chrome/WebView support.
- This project creates a **debug APK**. A signed release APK/AAB requires a signing key and release configuration.
