---
title: Sign an Android app
parent: Build and release
---

# Sign an Android App Bundle for Google Play

With Play App Signing, the release team signs the upload with its **upload key**. Google signs the APKs installed by users with the **app signing key**. For an existing Play app, locate the registered upload keystore and compare its certificate in Play Console before building an update. A lost upload key can be reset through Play Console. [Android app signing](https://developer.android.com/studio/publish/app-signing)

[Create the key](#create-the-upload-keystore) · [Configure Gradle](#connect-the-key-to-the-flutter-app) · [Build the bundle](#build-and-verify-the-bundle) · [Verify the signer](#verify-the-signer)

## Create the upload keystore

For a new app, choose a unique filename outside the checkout. The example uses Jornaval. Run the command once, on the release owner’s machine. If the shell cannot find `keytool`, run `flutter doctor -v`, find the Java binary path, and use the `keytool` executable in that same directory. [Flutter upload keystore instructions](https://docs.flutter.dev/deployment/android#create-an-upload-keystore)

**macOS or Linux**

```sh
keytool -genkeypair -keystore "$HOME/jornaval-upload.jks" -alias upload \
  -storetype JKS -keyalg RSA -keysize 2048 -validity 10000
```

**Windows PowerShell**

```powershell
keytool -genkeypair -keystore "$env:USERPROFILE\jornaval-upload.jks" -alias upload -storetype JKS -keyalg RSA -keysize 2048 -validity 10000
```

Enter the store password and the organization’s certificate details at the prompts. Confirm the details. At the key password prompt, pressing Enter reuses the store password. The resulting JKS holds the private key under the alias `upload`. Keep an encrypted backup and store the passwords in the team’s secret manager.

## Connect the key to the Flutter app

Work from the directory containing `pubspec.yaml` (`app/` in the Jornaval example). Ensure the app’s Git ignore rules cover `android/key.properties`, `*.jks` and `*.keystore`. In CI, restore the keystore and properties from release secrets.

Create `android/key.properties` locally. Replace all example values. Use a literal absolute path, such as `C:/Users/alex/jornaval-upload.jks` on Windows. Java properties files do not expand shell variables.

```properties
storeFile=/Users/alex/jornaval-upload.jks
storePassword=REPLACE_WITH_STORE_PASSWORD
keyAlias=upload
keyPassword=REPLACE_WITH_KEY_PASSWORD
```

For the Kotlin DSL template, add the imports at the top of `android/app/build.gradle.kts`. Place the property loading after the existing `plugins` block and before `android`.

```kotlin
import java.io.FileInputStream
import java.util.Properties

// Keep the existing plugins block here.

val uploadProperties = Properties()
val uploadFile = rootProject.file("key.properties")
if (uploadFile.exists()) {
    FileInputStream(uploadFile).use { uploadProperties.load(it) }
}
```

Inside the existing `android` block, add the release signing configuration before `buildTypes`. In the existing release build type, replace the template’s debug signing assignment with the one below. Keep the other build settings. This lets developers run debug builds without release secrets. A release build needs the configured keystore. For a Groovy project with `build.gradle`, use Flutter’s Groovy example. [Configure signing in Gradle](https://docs.flutter.dev/deployment/android#configure-signing-in-gradle)

```kotlin
signingConfigs {
    create("release") {
        storeFile = uploadProperties.getProperty("storeFile")?.let { file(it) }
        storePassword = uploadProperties.getProperty("storePassword")
        keyAlias = uploadProperties.getProperty("keyAlias")
        keyPassword = uploadProperties.getProperty("keyPassword")
    }
}

buildTypes {
    release {
        signingConfig = signingConfigs.getByName("release")
    }
}
```

## Build and verify the bundle

From the Flutter project directory, build the bundle and check its signature. Use the AAB path printed by Flutter if the app uses flavors or a custom output directory.

```sh
flutter build appbundle --release
```

Flutter prints the path to the release AAB.

### Verify the signer

```sh
jarsigner -verify build/app/outputs/bundle/release/app-release.aab
keytool -printcert -jarfile build/app/outputs/bundle/release/app-release.aab
```

Look for `jar verified.` and compare the signer’s SHA-256 fingerprint with the certificate under your upload alias. On macOS or Linux use the command below. On PowerShell substitute `"$env:USERPROFILE\jornaval-upload.jks"` for the path.

```sh
keytool -list -v -keystore "$HOME/jornaval-upload.jks" -alias upload
```

For a registered app the fingerprint must also match **Upload key certificate** in Play Console. A bundle can have a valid signature from the wrong key. For services that authenticate the installed Play app by fingerprint, use the **App signing key certificate**. [Play App Signing](https://developer.android.com/studio/publish/app-signing#app-signing-google-play)

For local debug integrations, inspect the development certificate with `keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey` after the first debug build.

[Continue to distribution](publishing.md) · [Flutter reference](README.md)
