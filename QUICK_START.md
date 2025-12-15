# ⚡ Quick Start Guide - Weather Mate

## 🚀 Get Running in 5 Minutes!

### Step 1: Get Your API Key (2 minutes)

1. Go to: https://openweathermap.org/api
2. Click **"Sign Up"** (top right)
3. Fill in:
   - Username
   - Email
   - Password
4. Verify your email
5. Go to **"API keys"** tab
6. Copy your API key

**Example:** `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6`

---

### Step 2: Configure the App (1 minute)

1. Open this file in VS Code:
   ```
   lib/core/config/app_config.dart
   ```

2. Find this line:
   ```dart
   static const String apiKey = 'YOUR_OPENWEATHERMAP_API_KEY';
   ```

3. Replace with your key:
   ```dart
   static const String apiKey = 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6';
   ```

4. Save the file (Ctrl+S)

---

### Step 3: Install Dependencies (1 minute)

Open terminal in VS Code and run:

```powershell
flutter pub get
```

Wait for packages to download...

✅ Done when you see: "Got dependencies!"

---

### Step 4: Run the App (1 minute)

**Option A: With Connected Device/Emulator**

```powershell
flutter run
```

**Option B: Select Device First**

```powershell
# See available devices
flutter devices

# Run on specific device
flutter run -d emulator-5554
```

---

## 📱 First Launch

### What to Expect

1. **Splash Screen** (3 seconds)
   - Purple gradient background
   - "Weather Mate" logo
   - Loading animation

2. **Permission Request**
   - "Allow location access?"
   - Tap **"Allow"** or **"While using app"**

3. **Home Screen**
   - Weather loads automatically
   - Shows your current location
   - Temperature, humidity, wind, etc.

---

## 🎮 Quick Feature Tour

### 1. Search for a City (30 seconds)

1. Tap **search icon** (top right)
2. Type city name: "Paris"
3. Tap on result
4. Weather loads for Paris

### 2. Add to Favorites (15 seconds)

1. On home screen
2. Tap **heart icon** (top right)
3. See "Added to favorites" message

### 3. View Forecast (20 seconds)

1. On home screen
2. Tap **"5-Day Forecast"** button
3. See temperature chart
4. Scroll through daily cards
5. View hourly forecast

### 4. Change Settings (30 seconds)

1. Tap **Settings** (bottom nav)
2. Try changing:
   - Theme (Light/Dark)
   - Temperature unit (°C/°F/K)
3. Changes apply instantly!

---

## 🛠️ Troubleshooting

### Problem: "API key is invalid"

**Solution:**
1. Check if you copied the full API key
2. Wait 2 hours after generating (activation time)
3. Check for extra spaces in app_config.dart

### Problem: "Location permission denied"

**Solution:**
1. Go to device Settings
2. Find "Weather Mate" app
3. Enable Location permission
4. Restart app

### Problem: "No internet connection"

**Solution:**
1. Check your Wi-Fi/Mobile data
2. Try opening a website in browser
3. Restart app

### Problem: Build errors

**Solution:**
```powershell
flutter clean
flutter pub get
flutter run
```

---

## 🎯 Next Steps

### Explore All Features

- ✅ Location-based weather
- ✅ City search
- ✅ Favorites (add multiple cities)
- ✅ 5-day forecast with charts
- ✅ Theme customization
- ✅ Temperature units

### Customize the App

1. **Change Colors**
   - Edit `lib/core/config/theme_config.dart`
   - Modify `primaryColor`, `secondaryColor`

2. **Change Default City**
   - Edit `lib/core/config/app_config.dart`
   - Change `defaultCity` value

3. **Adjust Cache Duration**
   - Edit `lib/core/config/app_config.dart`
   - Modify `cacheDuration`

---

## 📖 Learn More

### Documentation Files

- **README.md** - Full project overview
- **ARCHITECTURE.md** - How the app is built
- **FEATURES.md** - Detailed feature guide
- **API_DOCUMENTATION.md** - API reference
- **SETUP_GUIDE.md** - Complete setup instructions

### Key Folders

```
lib/
├── main.dart              ← Start here
├── core/
│   ├── config/           ← Configuration
│   ├── models/           ← Data structures
│   └── services/         ← API, Location, Storage
└── features/
    ├── home/             ← Main screen
    ├── search/           ← City search
    ├── favorites/        ← Saved cities
    ├── forecast/         ← 5-day forecast
    └── settings/         ← App settings
```

---

## 🎓 For Coursework Submission

### Required Items

1. ✅ **Source Code** - This entire folder
2. ✅ **Documentation** - All .md files
3. 📹 **Demo Video** - Record your app (5-10 min)
4. 📝 **Report** - Use provided documentation

### Demo Video Checklist

Record yourself showing:
- [ ] App launch and splash screen
- [ ] Location permission and automatic weather load
- [ ] Search for multiple cities
- [ ] Add/remove favorites
- [ ] 5-day forecast with temperature chart
- [ ] Change temperature units
- [ ] Switch between light/dark themes
- [ ] Explain code structure briefly
- [ ] Show architecture diagram

**Tools for Recording:**
- OBS Studio (free)
- Zoom (built-in recording)
- QuickTime (macOS)
- Xbox Game Bar (Windows)

---

## 💡 Tips & Tricks

### Development Tips

1. **Hot Reload** - Press `r` in terminal for instant updates
2. **Hot Restart** - Press `R` for full restart
3. **DevTools** - Run `flutter pub global activate devtools`
4. **Formatting** - Press `Shift+Alt+F` in VS Code

### Testing Different Scenarios

**Test City Search:**
- Try: "London", "Tokyo", "New York", "Mumbai", "Sydney"
- Test with wrong names: "asdfgh"

**Test Temperature Units:**
- Same temp in °C, °F, and K
- 20°C = 68°F = 293K

**Test Themes:**
- Switch multiple times
- Check all screens in both themes
- Notice weather gradient colors

**Test Offline:**
1. Turn off internet
2. Open app
3. See cached data still works!
4. Try to refresh (shows error)

---

## 🎉 Congratulations!

You now have a fully functional weather app running!

### What Makes This Special?

- 🏗️ **MVVM Architecture** - Professional code structure
- 🎨 **Beautiful UI** - Material Design 3 with dark mode
- 📊 **Charts** - Temperature visualization with fl_chart
- 💾 **Offline Support** - Data caching with Hive
- 🌍 **Location Services** - GPS integration
- ⭐ **8+ Features** - Exceeds requirements

### Show It Off!

- Share with classmates
- Add to your portfolio
- Discuss in your coursework
- Use as learning reference

---

## 🆘 Need Help?

### Check Documentation First
1. README.md - General overview
2. SETUP_GUIDE.md - Detailed setup
3. ARCHITECTURE.md - Code structure
4. FEATURES.md - How features work

### Common Resources
- [Flutter Docs](https://docs.flutter.dev/)
- [Dart Docs](https://dart.dev/guides)
- [OpenWeatherMap API](https://openweathermap.org/api)
- [Provider Package](https://pub.dev/packages/provider)

### Debug Commands

```powershell
# Check Flutter installation
flutter doctor

# Clean build
flutter clean

# Get dependencies
flutter pub get

# Run with verbose logging
flutter run -v

# Check for issues
flutter analyze
```

---

## ✅ Final Checklist

Before you say "Done!":

- [ ] API key configured
- [ ] App runs successfully
- [ ] Location permission works
- [ ] Weather data displays
- [ ] City search works
- [ ] Favorites work
- [ ] Forecast displays with chart
- [ ] Settings change temperature units
- [ ] Theme switching works
- [ ] All screens accessible

---

## 🚀 Ready for More?

### Enhance the App

**Easy Additions:**
- Add more cities to favorites
- Try different default cities
- Customize colors in theme
- Add your own city suggestions

**Medium Challenges:**
- Add search history
- Add hourly temperature chart
- Add weather comparison feature
- Implement weather radar

**Advanced Features:**
- Push notifications
- Weather widgets
- Apple Watch support
- Machine learning predictions

---

**Happy Coding! 🎉**

*You've successfully set up Weather Mate!*
*Now go explore, customize, and make it your own!*

---

**Quick Links:**
- 📖 [Full README](README.md)
- 🏗️ [Architecture Guide](ARCHITECTURE.md)
- ⚙️ [Setup Guide](SETUP_GUIDE.md)
- 🎯 [Features Guide](FEATURES.md)

**Version:** 1.0.0  
**Last Updated:** December 2025
