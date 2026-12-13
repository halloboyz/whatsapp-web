# WhatsApp Web Guard (Android Open Source)

An open-source Android WebView wrapper configured to load only WhatsApp Web (`https://web.whatsapp.com`), block external websites, and allow selecting images and videos.

## How to Build an APK

### Option 1: GitHub Actions (No local Android Studio required)
1. Create a new repository on GitHub and upload the contents of this project (including `.github/workflows/build-apk.yml`).
2. Go to the **Actions** tab and run **Build Debug APK** (or push to the branch).
3. Download the `WhatsAppWebGuard-debug-apk` artifact once the workflow finishes.

### Option 2: Android Studio
1. Extract the ZIP archive and open the folder in **Android Studio**.
2. Let Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
