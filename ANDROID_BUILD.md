# Angel Memories Android APK

The Android app is generated from the official Angel Memories website using Capacitor 8.

## Official download

The latest APK is published at:

https://angel-memories-official.vercel.app/download/Angel-Memories.apk

## Automated build

1. Open the repository's **Actions** tab.
2. Select **Build Angel Memories Android APK**.
3. Choose **Run workflow** on the `main` branch, or push a relevant app change.
4. Wait for the workflow to finish successfully.
5. Download the APK artifact from the completed run.

When all four Android signing secrets are configured, the workflow creates a signed release APK. If any are missing, it creates a debug APK instead.

## Release-signing secrets

Add these in **Settings → Secrets and variables → Actions** for this repository:

- `ANDROID_KEYSTORE_BASE64`: the complete contents of the private `ANDROID_KEYSTORE_BASE64.txt` file
- `ANDROID_KEYSTORE_PASSWORD`: the keystore password
- `ANDROID_KEY_ALIAS`: `angelmemories`
- `ANDROID_KEY_PASSWORD`: the key password

Never commit the keystore, passwords, or Base64 key to the repository. Keep secure offline backups of the JKS file and its credentials.

## Supabase native Google login

In Supabase **Authentication → URL Configuration → Redirect URLs**, add this exact callback:

```
bd.littleangel.gallery://login-callback
```

The callback must match the Android app's registered deep link and the `redirectTo` value in `index.html`.

## Local build requirements

- Node.js 22
- Java 21
- Android SDK Platform 36 and Build Tools 36.0.0

Run:

```sh
npm install
npm run build:web
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

The debug APK is generated at `android/app/build/outputs/apk/debug/app-debug.apk`.

## App identity and OAuth callback

- Display name: Angel Memories
- Existing Android application ID: `bd.littleangel.gallery`
- Native OAuth callback URI: `bd.littleangel.gallery://login-callback`

The existing application ID is intentionally retained so that previously installed Android builds keep the same package identity. Do not change it unless a separate new Android app is intended.
