# NEXUS Local AI — Android APK Builder

This package builds a native Android `.apk` wrapper for NEXUS Local AI pointing to:
`https://ais-dev-ydwfmwmakeopghhobfnjy4-1052409803057.asia-east1.run.app`

## Option 1: Free Cloud APK Build via GitHub Actions (Recommended)
1. Unzip this folder and push its contents to a new GitHub repository.
2. Open the **Actions** tab on GitHub and run **Build Android APK** (or push to `main`).
3. After ~2 minutes, download **NEXUS-Local-AI-debug-apk** (`app-debug.apk`) and install it on your Android phone.

## Option 2: Build Locally (Requires JDK 17 + Gradle 8.7 + Android SDK 34)
```bash
gradle assembleDebug
```
Output APK: `app/build/outputs/apk/debug/app-debug.apk`.

## Option 3: Instant App Install (Zero APK Needed)
Open `https://ais-dev-ydwfmwmakeopghhobfnjy4-1052409803057.asia-east1.run.app` in Chrome on Android and tap **Install App** (or Chrome menu -> **Install app**).
