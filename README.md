# Senna — Android APK Project

Package ID: `com.emochi.app`  
Version: `1.0.0` (code `1`)

This project wraps your HTML app (`app/src/main/assets/www/index.html`) inside a native Android WebView with:
- Persistent `localStorage` (DOM storage enabled)
- Native image file picker (`WebChromeClient.onShowFileChooser`) for photo uploads
- Edge-to-edge dark status & navigation bars (`#0D0D12`)
- External links opened in Android's default browser
- Back button navigation & keyboard resize support

## Option 1: Download the compiled .apk with GitHub Actions (no Android Studio needed)
1. Create a new empty repository on GitHub.
2. Unzip this folder and push all files (including `.github/workflows/build-apk.yml`) to `main`.
3. Open the **Actions** tab on GitHub and wait ~2 minutes for **Build Android APK** to finish.
4. Click the finished run and download **senna-apk** under **Artifacts** — unzip it to get `app-debug.apk`.
5. Transfer `app-debug.apk` to your Android phone and tap it to install.

## Option 2: Build locally in Android Studio
1. Open this unzipped folder in **Android Studio**.
2. Wait for Gradle sync to finish.
3. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Your APK will be saved at `app/build/outputs/apk/debug/app-debug.apk`.
