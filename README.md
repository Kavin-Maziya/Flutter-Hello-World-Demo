# new_flutter_helloworld_app
# HELLO WORLD - project

## Getting Started

# My Flutter Setup (Quick Setup, VS Code, Web)
---
**This setup is for low end PC devices and a WEB app will be used as a starter tester for our Hello World App**

---

## Step 1: Install basic pre-requisities
1. Install **Git**
2. Install **VS Code**
3. Open VS Code → Click Extensions → Search and install **Flutter** (Dart comes with it as a package)
4. Install **Android Studio** once, just for the AndroidSDK. Don't open it again (use VS code editor for low spec pc).
5. Install Flutter Licences: 
   ```
   flutter doctor --android-licenses
   ```
   Press `y` to install all licences.

---

## Step 2: Install Flutter via VS Code
1. `Ctrl+Shift+P` → **Flutter: New Project**
2. Pop up will show then Click **Download SDK** → pick a folder → **Clone Flutter**
3. Click **Add SDK to PATH** popup
4. Restart VS Code + terminals
5. Open new Terminal and paste command below to Check if the SDK was installed and what version is installed:
   ```
   flutter doctor
   ```
   Ignore any Android Studio/emulator warnings — we will not be using them for this setup.

---

## Step 3: Set device to Chrome
1. `Ctrl+Shift+P` → **Flutter: Select Device**
2. Choose **Chrome/Edge** or any installed Web app (Android emulator for advanced users)

---

## Step 4: Create Hello World app
1. `Ctrl+Shift+P` → **Flutter: New Project** → **Application**
2. Choose or create a folder to save the project in (NB: Flutter only allows app names to be lowercase and use underscores to separate them)
3. Name it `hello_world`
4. Wait for it to finish loading (check bottom-right notification)
5. Open `lib/main.dart` replace entire code with this:
   ```dart
   import 'package:flutter/material.dart';

   void main() {
     runApp(const MyApp());
   }

   class MyApp extends StatelessWidget {
     const MyApp({super.key});

     @override
     Widget build(BuildContext context) {
       return const MaterialApp(
         home: Scaffold(
           body: Center(
             child: Text(
               'Hello World',
               style: TextStyle(fontSize: 30),
             ),
           ),
         ),
       );
     }
   }
   ```
6. Save (`Ctrl+S`)
7. Click Select Device on your bottom right then choose your available web app or android emulator(for advanced users)
7. Open `main.dart` and click on the small debug button on the top right or press **F5** to run — your selected Web device opens showing "Hello World" on screen

---

## Step 5: Hot Reload
1. While app is running, change `'Hello World'` to `'Hello Flutter'` in `main.dart`
2. Save (`Ctrl+S`) — Web device updates instantly without restarting

---

## Already installed but outdated Version

- Check currently installed version:
```
flutter --version

```
- To Update Flutter run
```
flutter upgrade
```
- Re-Run `flutter doctor` after to confirm it's still the latest version installed.
 
---
 
## To do Before Committing to Git Version control

1. Clean out build files and dependencies first:
- *this removes installed packages dependencies and ensures the app uses less storage when commited to version*

```
flutter clean
```

3. Check `.gitignore` has these (usually already there by default):
```
.dart_tool/
.flutter-plugin-dependencies
build/
.packages
```
3. Commit clean project to Version Control:
```
git add .
git commit -m "initial commit"
```
4. Get dependencies back (downloads all the cleaned packages dependencies):

```
flutter pub get
```

---

## TroubleShooting Errors

| Error | Solution |
|---|---|
| `flutter` not recognized | Restart terminal/VS Code |
| Android Studio warning | Ignore(as we will not use it for this setup) |
| License error | Run `flutter doctor --android-licenses` again |
|Stuck on upgrade | Run `flutter upgrade --force` to force the upgrade process |
| Web App not showing as device | Make sure you have your Web App installed, then restart VS Code |

---

A few online resources to get you started if this is your first Flutter project:

- [Beginer to Hero Tutorials](https://www.youtube.com/watch?v=3kaGC_DrUnw)

- [Lab: Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)

- [Android Studio Prefered](https://docs.flutter.dev/tools/android-studio#setup)

- [Cookbook: Useful Flutter samples](https://docs.flutter.dev/cookbook)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.
