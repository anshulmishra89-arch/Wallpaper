# Web Live Wallpaper (Android)

A complete, ready-to-build Android project that renders an interactive HTML5/WebGL `WebView` as your Android home & lock screen live wallpaper.

## Option 1: Build the APK in Your Browser (No Android Studio Needed)
1. Create a free repository on [GitHub](https://github.com/new).
2. Upload all files from this folder to the repository.
3. Open the **Actions** tab in your GitHub repository -> select **Build Android APK** -> click **Run workflow** (or wait for the automatic build on push).
4. Once complete, download the **`WebWallpaper-debug-apk`** artifact, extract `app-debug.apk`, and install it on your Android phone.

## Option 2: Build & Install via Android Studio
1. Unzip this folder and open it in **Android Studio**.
2. Wait for Gradle sync to complete.
3. Either:
   - Connect your Android phone with **USB Debugging** enabled and click **Run (▶)**, OR
   - Click **Build > Build App Bundle(s) / APK(s) > Build APK(s)** in the top menu to generate `app-debug.apk`.

## Customizing the Wallpaper
- **Without coding:** Open the **Web Live Wallpaper** app on your phone, paste any `https://` URL (such as a CodePen or web animation), and tap **Apply Custom URL Wallpaper**.
- **Offline HTML/JS:** Edit `app/src/main/assets/index.html` with your own HTML, CSS, Canvas, or Three.js scene and rebuild.
