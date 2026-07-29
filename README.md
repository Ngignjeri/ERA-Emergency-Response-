# ERA App Run & Test Guide

## 1. Prerequisites
- Flutter SDK installed
- Android Studio or VS Code
- Firebase project created
- Android device or emulator
- Google Maps API key if you enable map screens

## 2. Create the Flutter project
```bash
flutter create era_emergency_response
cd era_emergency_response
```

## 3. Replace the generated files
Copy the files from this package into your Flutter project:
- pubspec.yaml
- lib/
- README.md

## 4. Install dependencies
```bash
flutter pub get
```

## 5. Configure Firebase
### Android
- Add `android/app/google-services.json`
- Ensure Firebase is enabled for Authentication and Firestore
- Set Android application ID correctly in Firebase console

### iOS
- Add `ios/Runner/GoogleService-Info.plist`

### Web
- If using web, initialise Firebase with web config or FlutterFire CLI.

## 6. Run the app
```bash
flutter run
```

## 7. Test each file/screen
### Login Screen
- Open the app
- Register a new account
- Login with the account

### SOS Screen
- Tap `Send SOS Now`
- Grant location permission
- Check Firestore for a new alert document

### Responder Dashboard
- Open the dashboard
- Confirm the alert appears in the list

### Sign out
- Use the logout button
- Confirm the app returns to login

## 8. Suggested manual test checklist
- Wrong password shows error
- Email validation works
- Location permission denied shows error
- Firestore write succeeds
- Responder dashboard loads alerts
- Sign out works

## 9. Make it live
- Set up Firebase Authentication
- Set up Firestore rules
- Add push notifications with FCM
- Add Google Maps screen
- Deploy web with Firebase Hosting or publish Android APK/AAB

## 10. Important
This starter app is functional but still needs:
- Firebase configuration
- Platform permissions
- Firestore rules
- Optional push notification handlers

