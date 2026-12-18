# Shaft APK project

`www/` is the Shaft app (your uploaded files). In this build all data stays on the
phone (IndexedDB) and the app never contacts a server. The PHP/MySQL files are kept
in `server-optional/` and are not part of the APK.

## Put your logo in
Copy your logo to `www/logo.jpeg` before building. Until then the header shows the word Shaft.

## Option 1: build in the cloud (no Android Studio needed)
1. Create a free GitHub repository and upload everything in this folder
   (the `.github` folder must be included).
2. Open the Actions tab, choose "Build Shaft APK", press Run workflow.
3. When it finishes (about 5 minutes), download the `shaft-apk` artifact.
   It contains `app-debug.apk`. Send it to your phone and install it
   (allow "Install unknown apps" when asked).

## Option 2: build on your computer
Needs Node.js 18+, JDK 17 and Android Studio (for the Android SDK).

    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    cd android && ./gradlew assembleDebug

The APK is at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Notes
- Uninstalling the app deletes its data. Use the CSV export in Reports to back up.
- The debug APK is fine for personal use. For the Play Store, sign a release build
  in Android Studio (Build > Generate Signed Bundle / APK).
- To turn server sync back on, set `LOCAL_ONLY = false` in `www/js/app.js`,
  point `API` at your hosted `api.php`, and host the PHP files on your server.
