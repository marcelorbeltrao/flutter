# Flutter Template

A basic Flutter template project.

## ⚠️ Important Note About Flutter Development

**Flutter development requires local installation and cannot run in Docker containers on this platform.**

This is due to:
- Flutter requires Android/iOS emulators or physical devices
- Architecture compatibility issues with Docker on Apple Silicon
- Native tooling requirements (Android Studio, Xcode)

## Getting Started Locally

### Prerequisites

1. **Install Flutter SDK**
   - Visit: https://docs.flutter.dev/get-started/install
   - Follow instructions for your operating system
   - Verify installation: `flutter doctor`

2. **Install Android Studio** (for Android development)
   - Download from: https://developer.android.com/studio
   - Install Android SDK and emulator

3. **Install Xcode** (for iOS development, macOS only)
   - Download from Mac App Store
   - Install iOS simulator

### Installation

```bash
# Clone this repository
git clone <your-repo-url>
cd flutter-template

# Install dependencies
flutter pub get
```

### Running

```bash
# List available devices
flutter devices

# Run on specific device
flutter run

# Run in debug mode
flutter run --debug

# Run in release mode (faster)
flutter run --release
```

### Build

#### Android
```bash
# Build APK
flutter build apk

# Build App Bundle (for Play Store)
flutter build appbundle
```

#### iOS (macOS only)
```bash
# Build for iOS
flutter build ios

# Build IPA (for App Store)
flutter build ipa
```

### Testing

```bash
# Run all tests
flutter test

# Run specific test file
flutter test test/widget_test.dart
```

## Project Structure

```
lib/
  main.dart           # Application entry point
  (add your app code here)

test/
  widget_test.dart    # Widget tests

pubspec.yaml          # Dependencies and assets
```

## Alternative Mobile Options

If you prefer development within Docker containers, consider:

- **React Native**: Full JavaScript/TypeScript development in containers
- **Ionic**: Angular-based hybrid apps that work in containers

Both are available on this platform and support containerized development.

## Learn More

- [Flutter Documentation](https://docs.flutter.dev/)
- [Flutter Cookbook](https://docs.flutter.dev/cookbook)
- [Dart Language Tour](https://dart.dev/guides/language/language-tour)
- [Widget Catalog](https://docs.flutter.dev/development/ui/widgets)
