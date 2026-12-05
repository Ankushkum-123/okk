# Build The Archive as an APK

Needs: Node 18+, JDK 17, Android Studio (or the Android SDK command-line tools).

    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug

APK: android/app/build/outputs/apk/debug/app-debug.apk
Install: adb install that file, or copy it to your phone and open it (allow "install unknown apps").
Or: npx cap open android, then Build > Build APK(s).

In the app
- Pasting a link fetches title, description, site name and thumbnail (native HTTP, no CORS limits). YouTube links use oEmbed.
- Uploaded text-based PDFs are indexed so search finds words inside them. Scanned or font-encoded PDFs have no extractable text.
- Export opens the Android share sheet (save to Files, Drive, email).
- Data is stored on the phone. Uninstalling deletes it, so export a backup first.

## No Android Studio? Build it in the cloud (free)
1. Create a new empty repository on github.com.
2. Upload every file in this folder (keep the .github folder), or push with git.
3. Open the repository's Actions tab. The "Build APK" run starts by itself (about 5 minutes).
4. Open the finished run, download the "the-archive-apk" artifact, unzip it, and install app-debug.apk on your phone.
