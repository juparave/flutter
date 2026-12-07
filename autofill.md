---
title: Autofill
parent: Features and UI
---

[back](README.md)

# Platform Autofill in Flutter

Enabling native autofill support dramatically improves the user experience by reducing login friction and preventing typing errors. Flutter provides built-in support for platform-native autofill (iOS Keychain, Google Autofill, and third-party password managers like 1Password or Bitwarden).

To implement secure and reliable credentials autofill in a Flutter application, you must follow three core principles:
1. Wrap input fields in an **`AutofillGroup`**.
2. Specify the correct **`autofillHints`** for each text field.
3. Explicitly **commit credentials** to the platform upon a successful authentication/form submission.

---

## 1. Grouping Inputs with `AutofillGroup`

The [AutofillGroup](https://api.flutter.dev/flutter/widgets/AutofillGroup-class.html) widget groups multiple autofillable input fields (such as email and password) together. 

Without `AutofillGroup`, the native platform autofill services may treat the fields as independent inputs, causing issues like:
* Autofill only populating the email but failing to fill the password.
* The password manager failing to link the email and password together when prompting to save credentials.

### Basic Syntax
```dart
AutofillGroup(
  child: Column(
    children: [
      TextFormField(
        autofillHints: const [AutofillHints.email],
      ),
      TextFormField(
        autofillHints: const [AutofillHints.password],
      ),
    ],
  ),
)
```

---

## 2. Configuring `autofillHints` and Text Fields

Each input field needs explicit hints to tell the native platform what type of data is expected.

### Email Input Configuration
* **Autofill Hint**: `AutofillHints.email`
* **Keyboard Type**: `TextInputType.emailAddress`

### Password Input Configuration
* **Autofill Hint**: `AutofillHints.password`
* **Obscure Text**: `true` (masks characters)
* **Keyboard Type**: `TextInputType.visiblePassword` (this ensures password-specific options are enabled on the native keyboard)

---

## 3. Committing Credentials on Success

By default, Flutter attempts to submit autofill contexts to the platform when an `AutofillGroup` is disposed or when a route transition occurs. However, this automatic behavior can be unreliable, especially in modern single-page architectures or when using state-driven UI changes.

To guarantee that the native OS prompts the user to **Save** or **Update** their password, you must explicitly commit the credentials context *only after* a successful sign-in.

Use the `TextInput` service from `package:flutter/services.dart` to trigger this:

```dart
import 'package:flutter/services.dart';

// Call this inside your form submission callback, 
// AFTER you verify that the login API response was successful:
TextInput.finishAutofillContext(shouldSave: true);
```

> [!IMPORTANT]
> If you call `finishAutofillContext` *before* verifying the credentials (e.g., when the user just clicks the button), the platform might save incorrect or invalid credentials. Always run your login API request first, verify its success, and then invoke this method.

---

## Complete Login Form Example

Here is a complete, production-grade example of a login screen utilizing all of these best practices:

```dart
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

class LoginScreen extends StatefulWidget {
  const LoginScreen({super.key});

  @override
  State<LoginScreen> createState() => _LoginScreenState();
}

class _LoginScreenState extends State<LoginScreen> {
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _isLoading = false;

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  Future<void> _submitForm() async {
    if (!_formKey.currentState!.validate()) return;

    setState(() => _isLoading = true);

    try {
      // 1. Perform authentication with your backend/auth service
      final success = await _authenticate(
        _emailController.text.trim(),
        _passwordController.text,
      );

      if (success && mounted) {
        // 2. ONLY commit credentials on successful login
        // This prompts the OS (iOS Keychain/Google Autofill) to save or update the password
        TextInput.finishAutofillContext(shouldSave: true);

        // 3. Navigate to home screen
        Navigator.of(context).pushReplacementNamed('/home');
      } else if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Invalid credentials. Please try again.')),
        );
      }
    } catch (e) {
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('An error occurred: $e')),
        );
      }
    } finally {
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }

  Future<bool> _authenticate(String email, String password) async {
    // Simulate API network call
    await Future.delayed(const Duration(seconds: 2));
    return email == "user@example.com" && password == "password123";
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sign In')),
      body: Center(
        child: SingleChildScrollView(
          padding: const EdgeInsets.all(24.0),
          child: Form(
            key: _formKey,
            // Wrap your form elements in AutofillGroup
            child: AutofillGroup(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  const Text(
                    'Welcome Back',
                    style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
                    textAlign: TextAlign.center,
                  ),
                  const SizedBox(height: 32),
                  
                  // Email Input Field
                  TextFormField(
                    controller: _emailController,
                    keyboardType: TextInputType.emailAddress,
                    textInputAction: TextInputAction.next,
                    autofillHints: const [AutofillHints.email],
                    decoration: const InputDecoration(
                      labelText: 'Email Address',
                      prefixIcon: Icon(Icons.email_outlined),
                      border: OutlineInputBorder(),
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Please enter your email';
                      }
                      if (!value.contains('@')) {
                        return 'Please enter a valid email';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),
                  
                  // Password Input Field
                  TextFormField(
                    controller: _passwordController,
                    obscureText: true,
                    keyboardType: TextInputType.visiblePassword,
                    textInputAction: TextInputAction.done,
                    autofillHints: const [AutofillHints.password],
                    decoration: const InputDecoration(
                      labelText: 'Password',
                      prefixIcon: Icon(Icons.lock_outlined),
                      border: OutlineInputBorder(),
                    ),
                    onFieldSubmitted: (_) => _submitForm(),
                    validator: (value) {
                      if (value == null || value.isEmpty) {
                        return 'Please enter your password';
                      }
                      if (value.length < 6) {
                        return 'Password must be at least 6 characters';
                      }
                      return null;
                    },
                  ),
                  const SizedBox(height: 24),
                  
                  // Submit Button
                  ElevatedButton(
                    onPressed: _isLoading ? null : _submitForm,
                    style: ElevatedButton.styleFrom(
                      padding: const EdgeInsets.symmetric(vertical: 16),
                    ),
                    child: _isLoading
                        ? const SizedBox(
                            height: 20,
                            width: 20,
                            child: CircularProgressIndicator(strokeWidth: 2),
                          )
                        : const Text('Sign In'),
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

---

## 4. Platform Association (Universal Integration)

For the best user experience where the platform automatically suggests credentials matching your website or domain:

### iOS (iCloud Keychain Integration)
1. Add the **Associated Domains** capability to your Xcode project.
2. Add your domain prefix: `webcredentials:yourdomain.com`.
3. Host an `apple-app-site-association` file on your server under `https://yourdomain.com/.well-known/apple-app-site-association` with your app bundle identifier.

### Android (Google Autofill Service Integration)
1. Declare your package mapping using **Digital Asset Links**.
2. Host an `assetlinks.json` file at `https://yourdomain.com/.well-known/assetlinks.json` linking your website domain to your Android app's package name and SHA-256 fingerprint.
