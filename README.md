# Sonora MP3 — Standalone Android APK Builder

This package bundles the compiled **Sonora MP3** app directly inside `www/` so the APK opens offline on your phone with zero Google login or 403 errors.

## Generate Sonora-MP3.apk on GitHub

1. Create a new repository on [GitHub](https://github.com/new).
2. Extract this ZIP and push all files (including `.github/workflows/build-apk.yml`) to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Sonora MP3 Android APK project"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/sonora-mp3-app.git
   git push -u origin main
   ```
3. Open the **Actions** tab in GitHub (~2 minutes build).
4. Open **Releases** on the right sidebar and download **`Sonora-MP3.apk`** onto your Android phone.
