---
title: Play and TestFlight distribution
parent: Build and release
---

# Distribute a Flutter release

Run release commands from the directory containing `pubspec.yaml`. Set its `version` for this release, for example `1.2.0+41`. The suffix is the Android version code and iOS build number. Choose a new build number for each store upload. Run `flutter analyze` and `flutter test` against the same revision you plan to ship.

## Android internal testing

1. Confirm the production application ID and environment in the release configuration. Create the upload key for a new app or obtain the registered key for an update. [Android signing and verification](android.md)
2. Run `flutter build appbundle --release`. Verify the resulting AAB signature and upload certificate using the signing guide.
3. In Play Console, create an internal testing release for that application, upload the verified AAB, and roll it out to the test group. Have a tester install from the opt-in link and confirm the version, sign-in and first server-backed action. [Flutter Android deployment](https://docs.flutter.dev/deployment/android)

## iOS and TestFlight

1. On macOS, open `ios/Runner.xcworkspace` and select the Runner target. Confirm the bundle identifier matches the App Store Connect record and select the distribution team under Signing & Capabilities.
2. Run `flutter build ipa --release`. Flutter writes an archive under `build/ios/archive/` and, with distribution signing configured, an IPA under `build/ios/ipa/`.
3. Upload the IPA with Transporter or distribute the archive through Xcode Organizer. After App Store Connect processes the build, assign it to a TestFlight group and verify installation on a physical device. [Flutter iOS deployment](https://docs.flutter.dev/deployment/ios) · [Fastlane automation](fastlane_ref.md)

[Flutter reference](README.md)
