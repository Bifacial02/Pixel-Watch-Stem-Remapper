# Pixel Stem Remapper v0.9.0

Control the secondary button on your Wear OS smartwatch (tested on Pixel Watch 3): launch apps quickly, control media playback (with protection against accidental activation when volume is ≤ 1%), toggle the flashlight, or trigger system actions—all via 1, 2, or 3 presses.

## Download Release Files (2 APKs) in Releases
- **`PixelStemRemapper-v0.9.0-phone.apk`** — Android smartphone app (includes language selection, configuration for 1×/2×/3× presses, synchronization with the watch, and phone media playback controls).
- **`PixelStemRemapper-v0.9.0-watch.apk`** — Wear OS smartwatch app.

## What’s new in v0.9.0
- New transparent logo and optimized icons for all screen densities (includes `play_store_icon_512.png`).
- Support for 8 languages: Russian, English, Spanish, German, French, Chinese, Japanese, and Portuguese.
- Language selection screen on the smartphone upon first launch (suggests the system language), plus a language-switching button in the corner of the screen; the language is automatically synced to the watch.
- Clear, expandable instructions for activation via **Bugjaeger** and **ADB**, accessible by tapping the "Instructions" button at the bottom of the phone screen.
- Updated interface text, now more concise and free of unnecessary wording.

## How to install from GitHub Releases
1. Install `PixelStemRemapper-v0.9.0-phone.apk` on your smartphone and select your language upon the first launch.
2. Install `PixelStemRemapper-v0.9.0-watch.apk` on your watch using **Wear Installer 2**, **Bugjaeger**, or `adb install`.
3. To activate the button-mapping service on your watch, open the app on your phone and tap **"Instructions"** at the bottom of the screen — you will find step-by-step commands for use with Bugjaeger (from your phone) or ADB (from a PC).
