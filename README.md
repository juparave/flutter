---
title: Getting started
nav_order: 1
permalink: /
has_toc: false
---

# Flutter engineering reference

## Start a mobile app

- [Create a new Android and iOS app](#create-a-new-app)
- [Plan startup, sessions and attendance recovery](mobile_architecture.md)
- [Create an Android upload key](android.md#create-the-upload-keystore)
- [Distribute a build with Play or TestFlight](publishing.md)

## Project setup

Install the Flutter SDK and the toolchain for each target. Use macOS with Xcode for iOS. In a project with an existing SDK pin, use that version locally and in CI. With FVM, run `fvm install` from the directory containing `.fvmrc` and use `fvm flutter` for the commands below. [Flutter installation](https://docs.flutter.dev/install)

### Create a new app

For a new project, run these commands from the repository root. Replace `com.example` with the organization’s reverse-domain identifier and `jornaval` with the Dart package name. The final argument creates the mobile project in `app/`.

```sh
flutter doctor -v
flutter create --platforms=android,ios --org com.example --project-name jornaval app
cd app
flutter analyze
flutter test
flutter devices
flutter run
```

Resolve doctor findings for the platforms you build. If several devices are connected, pass the ID from `flutter devices` to `flutter run -d DEVICE_ID`. Commit the application lockfile. Verify the Android application ID and iOS bundle identifier before creating store records.

### Display name, icons and language

Set the Android launcher name with `android:label` in `android/app/src/main/AndroidManifest.xml` and the iOS home-screen name with `CFBundleDisplayName` in `ios/Runner/Info.plist`. These labels can contain spaces. Configure launcher artwork and the native launch screen in each platform project. The first Flutter screen should then explain any remaining startup work. [Launcher icons](https://pub.dev/packages/flutter_launcher_icons)

Keep translated messages in ARB resources, configure the supported locales and localization delegates for the chosen SDK, and test the first screen and its error states in the product locale. Jornaval uses Mexican Spanish. [Flutter internationalization](https://docs.flutter.dev/ui/internationalization)

## Topic guides

<a id="-platform-guides"></a>
<a id="-user-interface--experience"></a>
<a id="-state-management--asynchronous"></a>
<a id="-backend--core-features"></a>
<a id="-cicd-publishing--tooling"></a>

[App architecture](architecture.md) · [Features and UI](features.md) · [Platform guides](platforms.md) · [Build and release](release.md)

### Development tools

- [Neovim setup](vim.md)
- [Mercurial ignore patterns](hgignore)
- [Test-driven development with Flutter and Riverpod](https://q.agency/blog/tdd-in-flutter-with-example-application-using-riverpod-and-firebase)

To record an iOS simulator session, run `xcrun simctl io booted recordVideo --codec=h264 --mask=black appVideo.mov` and press Control-C to finish.
