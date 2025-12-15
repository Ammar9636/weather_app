# Weather Mate - Setup & Installation Guide

## Prerequisites

Before you begin, ensure you have the following installed:

### Required Software

1. **Flutter SDK** (version 3.0.0 or higher)
   - Download: https://flutter.dev/docs/get-started/install
   - Verify installation: `flutter --version`

2. **Dart SDK** (comes with Flutter)
   - Verify: `dart --version`

3. **Android Studio** (for Android development)
   - Download: https://developer.android.com/studio
   - Install Android SDK and emulator

4. **Xcode** (for iOS development - macOS only)
   - Download from Mac App Store
   - Install iOS Simulator

5. **VS Code** or **Android Studio** (recommended IDEs)
   - VS Code Flutter Extension
   - Android Studio Flutter Plugin

6. **Git** (for version control)
   - Download: https://git-scm.com/downloads

---

## Step-by-Step Installation

### 1. Get OpenWeatherMap API Key

1. Visit https://openweathermap.org/api
2. Click "Sign Up" to create a free account
3. Verify your email address
4. Go to "API keys" section
5. Generate a new API key
6. Copy the API key (you'll need it later)

**Note:** Free tier includes:
- 1,000 API calls per day
- 60 calls per minute

### 2. Clone or Setup Project

Navigate to your project directory:
```powershell
cd "d:\my files\BSC\mobile-application\course work 1 B\Weather APP"
```

### 3. Configure API Key

Open the file: `lib/core/config/app_config.dart`

Replace the placeholder with your actual API key:

```dart
class AppConfig {
  static const String appName = 'Weather Mate';
  static const String apiKey = 'YOUR_ACTUAL_API_KEY_HERE'; // ← Replace this
  static const String baseUrl = 'https://api.openweathermap.org/data/2.5';
  static const String geoUrl = 'https://api.openweathermap.org/geo/1.0';
  
  static const Duration cacheDuration = Duration(minutes: 30);
  static const String defaultCity = 'London';
  static const String defaultUnit = 'metric';
}
```

**Important:** Never commit your API key to version control!

### 4. Install Flutter Dependencies

Run the following command to install all required packages:

```powershell
flutter pub get
```

This will install all dependencies listed in `pubspec.yaml`:
- provider (state management)
- http, dio (API calls)
- hive, hive_flutter (local storage)
- geolocator, geocoding (location services)
- fl_chart (charts)
- And more...

### 5. Verify Flutter Installation

Check that Flutter is properly installed and configured:

```powershell
flutter doctor
```

Fix any issues shown by `flutter doctor` before proceeding.

Expected output:
```
[✓] Flutter (Channel stable, 3.x.x)
[✓] Android toolchain - develop for Android devices
[✓] Chrome - develop for the web
[✓] Android Studio (version 2023.x)
[✓] VS Code (version 1.x.x)
[✓] Connected device (X available)
```

---

## Platform-Specific Setup

### Android Setup

#### 1. Update AndroidManifest.xml

The file `android/app/src/main/AndroidManifest.xml` should already be configured with necessary permissions:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

#### 2. Update build.gradle

Open `android/app/build.gradle` and ensure:

```gradle
android {
    compileSdkVersion 33
    
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 33
    }
}
```

#### 3. Create Android Emulator

1. Open Android Studio
2. Go to Tools → Device Manager
3. Create a new Virtual Device
4. Select a device (e.g., Pixel 5)
5. Download and select a system image (e.g., Android 13)
6. Click "Finish"

#### 4. Run on Android

Start the emulator and run:

```powershell
flutter run
```

Or specify the device:

```powershell
flutter devices
flutter run -d emulator-5554
```

---

### iOS Setup (macOS only)

#### 1. Update Info.plist

The file `ios/Runner/Info.plist` should already include:

```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app needs access to your location to provide weather information for your current location.</string>
<key>NSLocationAlwaysUsageDescription</key>
<string>This app needs access to your location to provide weather information.</string>
```

#### 2. Install CocoaPods Dependencies

```bash
cd ios
pod install
cd ..
```

#### 3. Open iOS Simulator

```bash
open -a Simulator
```

#### 4. Run on iOS

```bash
flutter run
```

---

## Running the Application

### Development Mode

**Run with hot reload:**
```powershell
flutter run
```

**Select device:**
```powershell
flutter devices
flutter run -d <device-id>
```

**Run in release mode (faster):**
```powershell
flutter run --release
```

### Useful Commands

**Clean build files:**
```powershell
flutter clean
flutter pub get
```

**Check for errors:**
```powershell
flutter analyze
```

**Format code:**
```powershell
flutter format .
```

**Generate platform-specific code:**
```powershell
flutter pub run build_runner build
```

---

## Testing the Application

### 1. First Launch

When you first run the app:
1. Splash screen appears (3 seconds)
2. App requests location permission
3. Allow location access
4. Weather data loads automatically

### 2. Manual Testing Checklist

- [ ] Location-based weather loads
- [ ] Search for cities works
- [ ] Add/remove favorites
- [ ] View 5-day forecast
- [ ] Change temperature units (Settings)
- [ ] Toggle theme (Light/Dark)
- [ ] Refresh weather data
- [ ] Offline caching works
- [ ] Navigate between screens

### 3. Test API Key

Verify your API key works:

```powershell
# In PowerShell
$apiKey = "YOUR_API_KEY"
$url = "https://api.openweathermap.org/data/2.5/weather?q=London&appid=$apiKey&units=metric"
Invoke-RestMethod -Uri $url
```

You should see JSON weather data for London.

---

## Troubleshooting

### Common Issues

#### 1. API Key Error (401 Unauthorized)

**Problem:** Invalid API key

**Solution:**
- Check if API key is correctly copied in `app_config.dart`
- Verify API key is activated (can take 2 hours after generation)
- Check API key status in OpenWeatherMap dashboard

#### 2. Location Permission Denied

**Problem:** App can't access location

**Solution:**
- Go to device Settings → Apps → Weather Mate → Permissions
- Enable Location permission
- Restart the app

#### 3. Build Errors

**Problem:** Compilation errors

**Solution:**
```powershell
flutter clean
flutter pub get
flutter pub upgrade
flutter run
```

#### 4. Gradle Build Failed (Android)

**Problem:** Android build fails

**Solution:**
```powershell
cd android
./gradlew clean
cd ..
flutter run
```

#### 5. CocoaPods Issues (iOS)

**Problem:** iOS build fails

**Solution:**
```bash
cd ios
rm -rf Pods
rm Podfile.lock
pod install
cd ..
flutter run
```

#### 6. Network Errors

**Problem:** API calls fail

**Solution:**
- Check internet connection
- Verify firewall/antivirus settings
- Test API manually with cURL or browser
- Check API rate limits (max 60 calls/minute)

---

## Building for Production

### Android APK

**Debug APK:**
```powershell
flutter build apk
```

**Release APK:**
```powershell
flutter build apk --release
```

**App Bundle (for Play Store):**
```powershell
flutter build appbundle --release
```

Output location: `build/app/outputs/`

### iOS IPA (macOS only)

**Release build:**
```bash
flutter build ios --release
```

Then open Xcode to archive and export:
```bash
open ios/Runner.xcworkspace
```

---

## Environment Variables (Production)

For production, use environment variables instead of hardcoded API keys:

### 1. Create `.env` file (git-ignored)

```
OPENWEATHER_API_KEY=your_actual_api_key_here
```

### 2. Add flutter_dotenv package

```yaml
dependencies:
  flutter_dotenv: ^5.1.0
```

### 3. Load environment variables

```dart
import 'package:flutter_dotenv/flutter_dotenv.dart';

Future<void> main() async {
  await dotenv.load(fileName: ".env");
  runApp(MyApp());
}

// Access in app_config.dart
static String get apiKey => dotenv.env['OPENWEATHER_API_KEY'] ?? '';
```

---

## Additional Resources

### Documentation
- [Flutter Docs](https://docs.flutter.dev/)
- [Provider Package](https://pub.dev/packages/provider)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Hive Database](https://docs.hivedb.dev/)

### Tools
- [Postman](https://www.postman.com/) - API testing
- [Flutter DevTools](https://docs.flutter.dev/development/tools/devtools/overview)
- [Android Studio](https://developer.android.com/studio)

### Community
- [Flutter Community](https://flutter.dev/community)
- [Stack Overflow - Flutter](https://stackoverflow.com/questions/tagged/flutter)
- [Flutter Discord](https://discord.gg/flutter)

---

## Next Steps

After successful setup:

1. ✅ Test all features
2. ✅ Customize UI colors/theme
3. ✅ Add your own city suggestions
4. ✅ Record demo video
5. ✅ Complete documentation
6. ✅ Submit coursework

---

## Support

For issues specific to this project, please check:
- README.md
- ARCHITECTURE.md
- API_DOCUMENTATION.md

Good luck with your coursework! 🚀
