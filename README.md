# Easy Trace

A free, simple tracing app for drawing. Load a picture, put your phone over paper and trace it by hand.

**Use it in your browser:** https://ismailiqasim-tech.github.io/EasyTrace/
**Download the Android app:** see [Releases](../../releases/latest) and download `EasyTrace.apk`

## Features
- Choose a picture from your gallery or take a photo
- Move with one finger, zoom and rotate with two fingers
- Rotate 90° and flip horizontally or vertically
- Brightness and tracing (outline) sliders
- Adjustable grid: opacity, size and X/Y offset
- Lock individual sliders so they can't be changed by accident
- Touch lock to stop the picture from moving while you draw (double-tap to unlock)
- Save multiple pictures, each remembers its own zoom, position and settings
- Reopens exactly where you left off
- Works in portrait and landscape
- Keeps the screen on while you trace
- **Works fully offline**, no internet needed once installed

## Install on Android
**Option 1: the APK (works offline)**
1. Open the [latest release](../../releases/latest) on your phone.
2. Download `EasyTrace.apk` and open it.
3. If Android asks, allow installs from this source, then tap Install.

**Option 2: from the browser**
1. Open the website link above in Chrome.
2. Tap the menu (⋮) and choose Add to Home screen.
3. Open it once while online. After that it also works offline.

## Privacy
Everything stays on your device. Your pictures and settings are stored only in your own browser or app. Nothing is uploaded to any server, and there are no ads or accounts.

## Good to know
- Pictures saved in the browser version and in the APK are kept separately, so they don't appear in each other.
- Clearing the browser's site data, or uninstalling the app, deletes your saved pictures.
- The APK is signed with a debug key. It is fine for installing and sharing, but it is not a Play Store build.

## For developers
The app is a single file, `index.html`, using plain HTML, CSS and JavaScript. No libraries and no build step.

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Service worker that makes the website work offline |
| `manifest.webmanifest` | Lets the website be installed to the home screen |
| `icon-192.png`, `icon-512.png` | App icons |
| `.github/workflows/build-apk.yml` | Builds the Android APK on GitHub |
