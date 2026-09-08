# Flutter Knowledge Base & Reference Guide

Welcome to the Flutter reference knowledge base! This is a curated collection of setup guides, design patterns, UI tips, state management strategies, and platform-specific configurations for Flutter developers.

---

## 📚 Table of Contents

### 🚀 Getting Started & Setup
* 📦 **[Installing Flutter & Dart](#installing-flutter-and-dart-in-linux)** - Step-by-step setup guide for Linux using Flutter Version Manager (FVM).
* 🆕 **[Create a New App](#create-a-new-app)** - Best practice CLI commands for initializing skeleton apps, setting package/bundle IDs, and localization.
* 🔤 **[Setting Application Name](#setting-application-name)** - Configuring user-facing display names for Android and iOS devices.
* 🖼️ **[Launcher Icons](#launcher) & [Splashscreens](#icon-and-splashscreen)** - Customizing launcher icons, adaptive designs, and configuring high-quality native splash screens.
* ⌨️ **[Using Neovim with Flutter](vim.md)** - Setting up Neovim (Lazy/Coc) for Flutter, essential plugins, and shortcut key commands.
* 🔧 **[Mercurial Ignore Patterns](hgignore)** - Standard `.hgignore` configuration for Flutter projects.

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
* 📥 **[Downloading Files](download_file.md)** - Managing file downloads, caches, and storage permissions.
* 📤 **[Uploading Files & Images](upload_image.md)** - Multi-part form-data uploads to remote servers.

### 📦 CI/CD, Publishing & Tooling
* 🚀 **[iOS CI/CD with Fastlane](fastlane_ref.md)** - Automated provisioning profiles, lanes, and App Store Connect uploading.
* 🚀 **[Publishing Guide](publishing.md)** - Compilation commands, bitcode issues, and Xcode build settings.
* 💎 **[Ruby & Fastlane Setup](ruby.md)** - Managing Ruby versions, Rbenv, and Bundler for iOS utilities.
* 🩺 **[Troubleshooting Flutter](troubleshooting.md)** - Solutions for common build issues, cache cleaning, and compiler errors.

---

### External links:

* [TDD in Flutter](https://q.agency/blog/tdd-in-flutter-with-example-application-using-riverpod-and-firebase)

---


## Installing Flutter and Dart in linux

Flutter with fvm (flutter version manager)

```sh
# Install Dart SDK (using apt, official Google repo)
sudo apt-get update
sudo apt-get install -y apt-transport-https wget
wget -qO- https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo sh -c 'wget -qO- https://storage.googleapis.com/download.dartlang.org/linux/debian/dart_stable.list > /etc/apt/sources.list.d/dart_stable.list’
sudo apt-get update
sudo apt-get install -y dart
# Add Dart to PATH
export PATH="$PATH:/usr/lib/dart/bin”
# Install FVM globally
dart pub global activate fvm
# Add FVM to PATH
export PATH="$PATH:$HOME/.pub-cache/bin”
# Install Flutter version from .fvmrc
fvm install
# Get Flutter dependencies
fvm flutter pub get
```

Flutter 

```
# Install Dart SDK (using apt, official Google repo)
sudo apt-get update
sudo apt-get install -y apt-transport-https wget
wget -qO- https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo sh -c 'wget -qO- https://storage.googleapis.com/download.dartlang.org/linux/debian/dart_stable.list > /etc/apt/sources.list.d/dart_stable.list’
sudo apt-get update
sudo apt-get install -y dart
# Add Dart to PATH
export PATH="$PATH:/usr/lib/dart/bin”
flutter pub get
```


## Create a new app

    $ flutter create --project-name myapp --org com.companyname --android-language kotlin --ios-language swift --description "My super app" myapp

* --org com.companyname iOS PRODUCT_BUNDLE_IDENTIFIER and applicationId for Android
* -android-language kotlin to write Android code using Kotlin
* -ios-language swift iOS code using Swift
* --description 'Your App Description' sets package description in our pubspec.yaml

Usign `skeleton` template to prep app for localization

    $ flutter create -t skeleton create --project-name myapp --org com.companyname --android-language kotlin --ios-language swift --description "My super app" myapp

## Launcher

Created and implement launcher logo with instructions from:

* [How to add app launcher icons in flutter](https://medium.com/@psyanite/how-to-add-app-launcher-icons-in-flutter-bd92b0e0873a)
* [Create adaptive icons in Flutter with flutter_launcher_icons](https://blog.logrocket.com/create-adaptive-icons-flutter-launcher-icons/)
* [Flutter launcher icons](https://pub.dev/packages/flutter_launcher_icons)

## Icon and Splashscreen

* Generate online bundle with https://apetools.webprofusion.com/#/tools/imagegorilla
* Generate App Icon with https://appicon.co/
* Icons library https://icons8.com

## Real splash

ref: https://medium.com/flutter-community/flutter-2019-real-splash-screens-tutorial-16078660c7a1

## Setting Application name

### Android
Open AndroidManifest.xml (located at android/app/src/main)

```
<application
    android:label="App Name" ...> // Your app name here
```

### iOS
Open Info.plist file (located at ios/Runner/Info.plist)

#### CFBundleName
A user-visible short name for the bundle. This name can contain up to 15 characters. 
The system may display it to users if CFBundleDisplayName isn't set.

#### CFBundleDisplayName
The user-visible name for the bundle, used by Siri and visible on the iOS Home screen.


```
<key>CFBundleName</key>
<string>App Name</string> // Your app name here
<key>CFBundleDisplayName</key>
<string>App Name</string> // Your app name here
```
## Recording screen

### iOS

Start recording with:

    $ xcrun simctl io booted recordVideo --codec=h264 --mask=black --force appVideo.mov
    
Stop record with control-c

### MacOS

Enable desktop support

At the command line, perform the following command to enable desktop support

    $ flutter config --enable-macos-desktop

For more information, see [Desktop support for Flutter](https://docs.flutter.dev/desktop)

