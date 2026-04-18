# my-first-flutter-app

My first Flutter app — a tiny counter, built to learn the mobile-dev toolchain
(VS Code + Claude Code + Flutter + Android Studio) on Windows, and reach the
milestone of running it on a real Android phone and sharing an APK with someone.

## Run it

Prerequisites: Flutter SDK + Android Studio + an Android emulator or USB-debug phone.

```bash
flutter pub get
flutter run
```

## Build a shareable APK

```bash
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`. Send that file to an
Android phone, enable "Install unknown apps" for the source app (file manager,
Drive, etc.), tap the APK, install.

## iOS

Deferred — iOS builds require macOS + Xcode, which this project was set up on
a Windows machine. The Flutter code is cross-platform, so adding iOS later only
needs switching to a Mac; no code changes.
