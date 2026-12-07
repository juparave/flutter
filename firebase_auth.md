---
title: Firebase authentication
parent: Features and UI
---

[back](README.md)
# Firebase Auth

Add the modern dependencies to your `pubspec.yaml`:

```yaml
dependencies:
  firebase_core: ^3.0.0
  firebase_auth: ^5.0.0
```

## Initialization & Simple `main.dart`

Before calling any Firebase services, you must initialize `Firebase`. The auth stream has also been updated from the legacy `onAuthStateChanged` to `authStateChanges()`.

```dart
import 'package:flutter/material.dart';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_auth/firebase_auth.dart';
import 'package:kitili/screens/home/index.dart';
import 'package:kitili/screens/login/index.dart';

Future<void> main() async {
  // Required for binding before async platform channel calls
  WidgetsFlutterBinding.ensureInitialized();
  
  // Initialize Firebase core
  await Firebase.initializeApp();
  
  runApp(const MaterialApp(
    title: "Kitili", 
    home: AuthStateGate(),
  ));
}

class AuthStateGate extends StatelessWidget {
  const AuthStateGate({super.key});

  @override
  Widget build(BuildContext context) {
    return StreamBuilder<User?>(
      stream: FirebaseAuth.instance.authStateChanges(),
      builder: (BuildContext context, AsyncSnapshot<User?> snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const Scaffold(
            body: Center(child: CircularProgressIndicator()),
          );
        }
        
        if (snapshot.hasData && snapshot.data != null) {
          return const HomeScreen();
        }
        
        return const LoginScreen();
      },
    );
  }
}
```

## Google Sign-in

To implement Google Sign-in:
1. Follow the official guidelines: [Google Sign In in Flutter](https://firebase.google.com/docs/auth/flutter/google-signin)
2. Add the Google Services Gradle plugin to your Android project:
   - In `android/build.gradle` (project-level):
     ```gradle
     plugins {
         id 'com.google.gms.google-services' version '4.4.0' apply false
     }
     ```
   - In `android/app/build.gradle` (app-level):
     ```gradle
     plugins {
         id 'com.android.application'
         id 'com.google.gms.google-services'
     }
     ```


