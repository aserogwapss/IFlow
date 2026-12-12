# IFlow — Standalone Android APK Project

This folder wraps your **IFlow** web app (`www/index.html`) with Capacitor so you can compile it into a standalone `.apk` for your Android phone.

## Option A: Build Locally (Requires Node.js + Android Studio)
1. Open a terminal in this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
2. In **Android Studio**, wait for Gradle sync to finish, then click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Copy the generated `app-debug.apk` to your Android phone and tap it to install.

## Option B: Build in the Cloud with GitHub Actions (No Android Studio needed)
1. Create a new repository on GitHub and upload all files in this folder (including `.github/workflows/build-apk.yml`).
2. Go to the **Actions** tab in your GitHub repository.
3. Once the **Build IFlow Android APK** workflow finishes, download **IFlow-debug-apk** from **Artifacts**, unzip it on your phone, and tap `app-debug.apk` to install.
