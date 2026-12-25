# NEXTRA

A free starter music-player project for the web and Android. It uses React + Vite + Capacitor.

## Requirements
- Node.js 20 or newer
- npm
- For Android builds: Android Studio and a supported Android SDK/JDK setup

## Run the website locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite.

## Build the website
```bash
npm run build
npm run preview
```
The production website files are created in `dist/`. Deploy that folder to a static web host that supports HTTPS.

## Create the Android project
Run these commands after installing dependencies:
```bash
npm install
npx cap add android
npm run android:sync
npm run android:open
```
Android Studio opens the native wrapper. Use Android Studio's Build menu to build and test an APK. For later web-code changes, run `npm run android:sync` again.

## Add music
Use **Add music** in the app to select audio files from your device. The selected files are played locally in the current browser/app session; they are not uploaded to a server.

The starter rows are placeholders, not actual songs. Only add music you created, have permission to use, or that is licensed for your intended use. Check each track's license and attribution requirements before publishing or redistributing it. “Free to stream” does not automatically mean “free to redistribute”.

## Notes
- This starter does not include a hosted music catalogue, accounts, cloud sync, or server-side uploads.
- Local file selections use temporary browser object URLs and may need to be selected again after closing/reloading the app.
- For public release, add a privacy policy, app icon, tested accessibility, and a properly licensed music catalogue.
