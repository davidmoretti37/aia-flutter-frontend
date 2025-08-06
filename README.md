# AIA Frontend - Clean Version

A Flutter frontend application featuring a cinematic introduction sequence and Google authentication.

## Features

- ✨ Beautiful cinematic intro animation with AIA text tracing
- 🌟 Interactive halo orb animations
- 🔐 Google Sign-In integration
- 📱 Cross-platform support (iOS, Android, Web, Desktop)

## What's Included

This is a frontend-only version that includes:
- Cinematic introduction sequence
- Google authentication flow
- Clean UI components
- Orb animations and effects

## Setup Instructions

### Prerequisites

- Flutter SDK (latest stable version)
- Dart SDK
- iOS development: Xcode and iOS Simulator
- Android development: Android Studio and Android SDK

### Installation

1. Clone or download this repository
2. Navigate to the project directory:
   ```bash
   cd aia_frontend_clean
   ```

3. Install dependencies:
   ```bash
   flutter pub get
   ```

4. For iOS, install CocoaPods dependencies:
   ```bash
   cd ios && pod install && cd ..
   ```

### Google Sign-In Setup

To enable Google Sign-In functionality, you need to configure it for your platforms:

#### iOS Setup
1. Add your iOS app to the Firebase Console
2. Download `GoogleService-Info.plist`
3. Add it to `ios/Runner/` directory
4. Update `ios/Runner/Info.plist` with your URL scheme

#### Android Setup
1. Add your Android app to the Firebase Console
2. Download `google-services.json`
3. Add it to `android/app/` directory
4. Update `android/app/build.gradle` with the Google Services plugin

#### Web Setup
1. Add your web app to the Firebase Console
2. Update `web/index.html` with your web client ID

### Running the App

```bash
# Run on connected device/simulator
flutter run

# Run on specific platform
flutter run -d chrome        # Web
flutter run -d ios           # iOS Simulator
flutter run -d android       # Android Emulator
```

## Project Structure

```
lib/
├── main.dart                 # App entry point
├── clean_app_flow.dart      # Main app flow controller
├── clean_google_login.dart  # Google login screen
├── clean_halo_orb.dart      # Orb animation component
├── enhanced_cinematic_intro.dart # Intro sequence
├── services/
│   └── google_auth_service.dart # Google authentication
└── ... (other UI components)
```

## Key Components

- **CleanAppFlow**: Main navigation flow between intro and login
- **EnhancedCinematicIntro**: Beautiful intro animation sequence
- **CleanGoogleLogin**: Google Sign-In interface
- **CleanHaloOrb**: Interactive orb animations

## Dependencies

Key Flutter packages used:
- `google_sign_in`: Google authentication
- `lottie`: Animation support
- `rive`: Interactive animations
- `http`: Network requests
- Standard Flutter material design components

## Building for Production

```bash
# Build for iOS
flutter build ios --release

# Build for Android
flutter build apk --release
flutter build appbundle --release

# Build for Web
flutter build web --release
```

## Notes

- This is a frontend-only version without backend integration
- Google Sign-In requires proper Firebase configuration
- All animations and UI components are self-contained
- No AI chat functionality included (frontend only)

## Support

This is a clean frontend implementation focusing on the visual experience and Google authentication flow.
