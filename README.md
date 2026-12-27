# AEZ: Lost Island

Android packaging project for the AEZ Lost Island HTML/JavaScript game.

## Project layout
- `www/`: original game files (index.html, JavaScript, audio, and other assets).
- `android/`: Android WebView wrapper and Gradle project.
- GitHub Actions builds a debug APK on every push and publishes it as a downloadable workflow artifact.

## Build status
The Android wrapper and CI configuration are being prepared. The original game archive must be added under `www/` before a playable APK can be built.
