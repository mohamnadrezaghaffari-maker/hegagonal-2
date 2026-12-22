# HexIsle — 2.5D Studio Ghibli Flashcards Archipelago (Android)

A completely offline, touch-optimized 2.5D spaced-repetition flashcards app with 26 hand-painted Studio Ghibli island & ocean artworks, a World Tree (Sprout → Mega Tree) 130-day 10h/day challenge, locked April 29, 2027 countdown, spider-web neglect clock, and iPhone-style glass UI.

## Option 1: Build Your Android APK Automatically on GitHub (No Android Studio Needed)

1. Create a new empty repository on [GitHub](https://github.com/new) (e.g., `hexisle-flashcards`).
2. Extract this zip and push (or upload) all files—including the hidden `.github/workflows/build-android-apk.yml` folder—to the `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial HexIsle Android app"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/hexisle-flashcards.git
   git push -u origin main
   ```
3. Open your repository's **Actions** tab on GitHub, click the **Build HexIsle Android APK** workflow run, and download the **`HexIsle-Android-APK`** artifact (`app-debug.apk`) directly to your Android phone to install!

## Option 2: Build Locally with Android Studio

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Then click **Build → Build Bundle(s) / APK(s) → Build APK(s)** inside Android Studio.
