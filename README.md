# PM Coder for Android

The PM Coder app for Android, in Kotlin with Jetpack Compose and Material 3. It pairs with a
PM Coder server on your computer.

## Download the APK

1. Open the **Actions** tab on GitHub.
2. Open the latest **Build PM Coder Android APK** run.
3. Download the **PM-Coder-Android-APK** artifact.
4. Unzip it and install `PM-Coder-Android.apk` on your phone.

A version tag (for example `v0.1.0`) also creates a GitHub Release with the APK attached.

## Pair with your computer

1. Start PM Coder on your computer.
2. Run `opencode pair --remote` in a terminal, or open **Settings → Pairing** in PM Coder.
3. Scan the QR code in the phone app, or enter the server address by hand.

The phone app connects to the same server API as the desktop app.

## Build locally

Needs JDK 17 and the Android SDK with platform 37.

```sh
./gradlew :app:assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

## License

PM Coder Android is licensed under the [MIT License](LICENSE).
