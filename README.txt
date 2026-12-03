EVENTS Android APK project

This is an Android WebView wrapper for the included photo editor.
It is configured to build a debug APK using GitHub Actions (cloud build), so an Android phone is sufficient.

BUILD FROM ANDROID PHONE
1. Extract this ZIP.
2. In Chrome, open https://github.com and sign in or create an account.
3. Create a new repository named EVENTS-Android.
4. Upload the CONTENTS of this extracted folder (including the .github folder) to the repository root.
   GitHub mobile website may hide dot-folders; if so, use GitHub's desktop site view.
5. Open the repository > Actions > "Build EVENTS APK" > Run workflow.
6. Wait for the workflow to finish successfully.
7. Open the completed workflow run, find Artifacts, and download EVENTS-debug-apk.
8. Extract the downloaded artifact ZIP. Install app-debug.apk. Android may ask permission to install from that browser/files app.

WHAT THIS APK DOES
- Runs the included EVENTS photo editor offline.
- Uploads photos from the phone.
- Rotate, brightness, contrast.
- 4x6, 5x7, A4, passport canvas presets.
- Download edited JPG from the web interface (download behavior may vary by Android WebView).
- Uses Android print dialog for printing.

IMPORTANT
- This is a starter app, not a recovery of the unavailable old website.
- Background removal, accounts, cloud sync, payments and advanced retouching are not included.
- The APK has not been compiled or device-tested in this environment. GitHub Actions must complete successfully before installation.
