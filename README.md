# Flutter engineering reference

## Start a mobile app

| Task | Guide | Ready when |
|---|---|---|
| Bootstrap Android and iOS | [Project setup](#project-setup) | The generated app runs on a target device and its starter test passes. |
| Decide where code and state belong | [Mobile architecture with Jornaval and TeloPromo](mobile_architecture.md) | The team can trace a tap through the API, recover a lost response, and test an account switch. |
| Create an Android upload key | [Android signing](android.md#create-the-upload-keystore) | The release bundle’s signer matches the team’s upload certificate. |
| Distribute a test build | [Publishing](publishing.md) | A tester can install the intended version from Play internal testing or TestFlight. |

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

### 📱 Platform Guides
* 🤖 **[Android Development](android.md)** - Keystore generation, app signing, and platform-specific configurations.
* 🍎 **[iOS Development](ios.md)** - iOS platform settings, CocoaPods configurations, and environment setups.
* 💻 **[macOS Desktop Support](macos.md)** - Enabling desktop support and target-specific notes.
* 🌐 **[Flutter Web Development](flutter_web.md)** - File uploading hooks, libraries, and web-specific gotchas.

### 🎨 User Interface & Experience
* 💡 **[UI Common Tips](ui_common_tips.md)** - Changing status bar colors, locking screen orientation, and managing modal Dialog states.
* 🔑 **[Platform Autofill Guide](autofill.md)** - Implementing secure native autofill, credential groups, and committing login details on success.
* 🔝 **[AppBar Customization](app_bar.md)** - Designing responsive, styled, and customized AppBars.
* 📐 **[Layout Best Practices](layouts.md)** - Structural layout tips and responsive design advice.
* 🎨 **[Theming Flutter](theming.md)** - Global ThemeData setups, color schemes, and system styling.
* 🔠 **[Custom Font Tips](fonts.md)** - Embedding and declaring custom typography in `pubspec.yaml`.

### ⚙️ State Management & Asynchronous
* 🌊 **[Riverpod Best Practices](riverpod_best_practices.md)** - Core state management guidelines and architectural designs.
* ⚡ **[Riverpod 2026 Patterns](riverpod_2026_patterns.md)** - Modern codegen (`riverpod_generator` 4.0), unified Ref, AsyncNotifier, and v3.x migration.
* ⏳ **[Working with Futures](futures.md)** - Clean asynchronous computation and FutureBuilder tips.

### 🔐 Backend & Core Features
* 👤 **[Firebase Authentication](firebase_auth.md)** - Native Firebase Auth setups, dependencies, and authentication calls.
* 💬 **[PocketBase SSE Chat Feature](chat_implementation_guide.md)** - Step-by-step implementation of real-time chat utilizing Server-Sent Events (SSE).
* 🔄 **[PocketBase Relation Migration](pocketbase_expand_migration_guide.md)** - Migration guide for accessing expanded relation records with PocketBase v0.23+.
* 🗺️ **[Google Places API (New)](google_places.md)** - Server-proxied discovery: the browser-vs-server key trap, field masks as cost control, atomic quota enforcement, caching policy limits, and stale-GPS pitfalls.
* 🗄️ **[Drift & SQLite Versions](drift_sqlite_versions.md)** - Why valid Drift SQL (UPSERT, RETURNING, DROP COLUMN) crashes on old Android system SQLite, and how to bundle SQLite without losing the existing DB file.
* 📥 **[Downloading Files](download_file.md)** - Managing file downloads, caches, and storage permissions.
* 📤 **[Uploading Files & Images](upload_image.md)** - Multi-part form-data uploads to remote servers.

### 📦 CI/CD, Publishing & Tooling
* 🚀 **[iOS CI/CD with Fastlane](fastlane_ref.md)** - Automated provisioning profiles, lanes, and App Store Connect uploading.
* 🚀 **[Publishing Guide](publishing.md)** - Android internal testing and iOS archive, export, and TestFlight.
* 💎 **[Ruby & Fastlane Setup](ruby.md)** - Managing Ruby versions, Rbenv, and Bundler for iOS utilities.
* 🩺 **[Troubleshooting Flutter](troubleshooting.md)** - Solutions for common build issues, cache cleaning, and compiler errors.

### Development tools

- [Neovim setup](vim.md)
- [Mercurial ignore patterns](hgignore)
- [Test-driven development with Flutter and Riverpod](https://q.agency/blog/tdd-in-flutter-with-example-application-using-riverpod-and-firebase)

To record an iOS simulator session, run `xcrun simctl io booted recordVideo --codec=h264 --mask=black appVideo.mov` and press Control-C to finish.
