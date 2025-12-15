# Weather Mate - Flutter Weather Application

## 📱 Project Overview

Weather Mate is a comprehensive mobile weather application built with Flutter and integrated with the OpenWeatherMap API. The app demonstrates modern mobile development practices with a focus on clean architecture, state management, and user experience.

### Key Features

1. **Location-Based Weather Search** ✅
   - Automatic location detection using GPS
   - Real-time weather data for current location
   - Location permissions handling

2. **City Search & Selection** ✅
   - Search cities worldwide by name
   - Display search results with city details
   - Navigate to selected city weather

3. **Favorite Cities Management** ✅
   - Add/remove cities to favorites
   - Quick access to favorite locations
   - Persistent storage of favorites

4. **5-Day Weather Forecast** ✅
   - Detailed daily forecast
   - Hourly forecast (3-hour intervals)
   - Temperature trend visualization with charts
   - Weather icons and descriptions

5. **Multiple Temperature Units** ✅
   - Celsius (°C)
   - Fahrenheit (°F)
   - Kelvin (K)

6. **Theme Customization** ✅
   - Light theme
   - Dark theme
   - System theme (follows device settings)

7. **Data Caching** ✅
   - Local caching to reduce API calls
   - 30-minute cache duration
   - Offline data availability

8. **Weather Alerts & Notifications** ✅
   - Configurable weather notifications
   - Settings for enabling/disabling alerts

## 🏗️ Architecture

### MVVM (Model-View-ViewModel) Pattern

The application follows the MVVM architecture pattern for clear separation of concerns:

```
┌─────────────────────────────────────────────────────────┐
│                      Presentation Layer                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Views       │  │  ViewModels  │  │  Widgets     │  │
│  │  (Screens)   │◄─┤  (Provider)  │  │  (UI Components) │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ▲
                          │
┌─────────────────────────┴───────────────────────────────┐
│                    Business Logic Layer                  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Models      │  │  Services    │  │  Utilities   │  │
│  │  (Data)      │  │  (API/Storage)│  │  (Helpers)   │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ▲
                          │
┌─────────────────────────┴───────────────────────────────┐
│                       Data Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ OpenWeather  │  │ Local Storage│  │  Location    │  │
│  │     API      │  │    (Hive)    │  │   Service    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Feature-Based Folder Structure

```
lib/
├── core/
│   ├── config/
│   │   ├── app_config.dart          # App configuration & API keys
│   │   └── theme_config.dart        # Theme and styling configuration
│   ├── models/
│   │   ├── weather.dart             # Weather data model
│   │   ├── forecast.dart            # Forecast data models
│   │   └── city.dart                # City data model
│   ├── routes/
│   │   └── app_routes.dart          # Navigation routes
│   ├── services/
│   │   ├── weather_api_service.dart # OpenWeatherMap API integration
│   │   ├── location_service.dart    # GPS location handling
│   │   └── storage_service.dart     # Local data persistence
│   └── utils/
│       └── exceptions.dart          # Custom exceptions
├── features/
│   ├── splash/
│   │   └── views/
│   │       └── splash_screen.dart
│   ├── home/
│   │   ├── views/
│   │   │   └── home_screen.dart
│   │   ├── viewmodels/
│   │   │   └── weather_viewmodel.dart
│   │   └── widgets/
│   │       ├── weather_card.dart
│   │       └── weather_details_grid.dart
│   ├── search/
│   │   ├── views/
│   │   │   └── search_screen.dart
│   │   └── viewmodels/
│   │       └── search_viewmodel.dart
│   ├── favorites/
│   │   ├── views/
│   │   │   └── favorites_screen.dart
│   │   └── viewmodels/
│   │       └── favorites_viewmodel.dart
│   ├── forecast/
│   │   ├── views/
│   │   │   └── forecast_screen.dart
│   │   └── viewmodels/
│   │       └── forecast_viewmodel.dart
│   ├── settings/
│   │   ├── views/
│   │   │   └── settings_screen.dart
│   │   └── viewmodels/
│   │       └── settings_viewmodel.dart
│   └── weather_details/
│       └── views/
│           └── weather_details_screen.dart
└── main.dart                        # Application entry point
```

## 🎨 UI/UX Design

### Design Principles

- **Material Design 3**: Following Google's Material Design guidelines
- **Responsive Layout**: Adaptive UI for different screen sizes
- **Color Scheme**: 
  - Primary: Purple (#6C63FF)
  - Secondary: Green (#2ECC71)
  - Accent: Red (#E74C3C)
- **Typography**: Clear hierarchy with Poppins font family
- **Weather-Themed Gradients**: Dynamic backgrounds based on weather conditions

### Screens (6 Functional Screens)

1. **Splash Screen**
   - Animated app logo and name
   - Loading indicator
   - Smooth transition to home screen

2. **Home Screen**
   - Current weather display with large temperature
   - Weather icon and description
   - Location name and country
   - Min/max temperature
   - Weather details grid (humidity, wind, pressure, etc.)
   - Quick access to forecast
   - Bottom navigation bar

3. **Search Screen**
   - Search bar with real-time suggestions
   - City search results list
   - City details (name, state, country)
   - Tap to select and view weather

4. **Favorites Screen**
   - List of saved favorite cities
   - Weather data for each favorite
   - Temperature display
   - Remove from favorites option
   - Refresh functionality

5. **Forecast Screen**
   - 5-day weather forecast
   - Temperature trend chart (fl_chart library)
   - Daily forecast cards with icons
   - Hourly forecast (next 24 hours)
   - Detailed weather information

6. **Settings Screen**
   - Theme selection (Light/Dark/System)
   - Temperature unit selection
   - Notification settings
   - App information and version

## 🔧 State Management

### Provider Pattern

The app uses the **Provider** package for state management:

- **WeatherViewModel**: Manages current weather state
- **SearchViewModel**: Handles city search functionality
- **FavoritesViewModel**: Manages favorite cities
- **ForecastViewModel**: Controls forecast data
- **SettingsViewModel**: Handles app settings

### State Flow

```
User Action → ViewModel → Service → API/Storage
                ↓
         notifyListeners()
                ↓
         View Rebuilds
```

## 🌐 API Integration

### OpenWeatherMap API Endpoints

1. **Current Weather Data**
   ```
   GET /data/2.5/weather
   Parameters: q (city name) or lat/lon (coordinates)
   ```

2. **5-Day Forecast**
   ```
   GET /data/2.5/forecast
   Parameters: lat, lon
   ```

3. **Geocoding (City Search)**
   ```
   GET /geo/1.0/direct
   Parameters: q (city name), limit
   ```

4. **Reverse Geocoding**
   ```
   GET /geo/1.0/reverse
   Parameters: lat, lon
   ```

### Data Models

- **Weather**: Current weather data
- **Forecast**: 5-day/3-hour forecast data
- **ForecastItem**: Individual forecast data point
- **City**: City location data

## 📦 Third-Party Libraries

1. **provider** (^6.1.1) - State management
2. **http** (^1.1.2) - HTTP requests
3. **dio** (^5.4.0) - Advanced HTTP client
4. **hive** (^2.2.3) - Local NoSQL database
5. **hive_flutter** (^1.1.0) - Hive Flutter integration
6. **shared_preferences** (^2.2.2) - Key-value storage
7. **geolocator** (^11.0.0) - GPS location services
8. **geocoding** (^2.1.1) - Address geocoding
9. **fl_chart** (^0.66.0) - Beautiful charts ⭐
10. **cached_network_image** (^3.3.1) - Image caching
11. **shimmer** (^3.0.0) - Loading animations
12. **lottie** (^3.0.0) - Lottie animations
13. **intl** (^0.19.0) - Internationalization
14. **equatable** (^2.0.5) - Value equality
15. **connectivity_plus** (^5.0.2) - Network connectivity

## 🚀 Setup Instructions

### Prerequisites

- Flutter SDK (>=3.0.0)
- Dart SDK
- Android Studio / Xcode
- OpenWeatherMap API key

### Installation Steps

1. **Clone the repository**
   ```bash
   cd "d:\my files\BSC\mobile-application\course work 1 B\Weather APP"
   ```

2. **Get API Key**
   - Visit https://openweathermap.org/api
   - Sign up for a free account
   - Generate an API key

3. **Configure API Key**
   - Open `lib/core/config/app_config.dart`
   - Replace `YOUR_OPENWEATHERMAP_API_KEY` with your actual API key
   ```dart
   static const String apiKey = 'your_api_key_here';
   ```

4. **Install dependencies**
   ```bash
   flutter pub get
   ```

5. **Run the app**
   ```bash
   flutter run
   ```

### Platform-Specific Setup

#### Android (android/app/src/main/AndroidManifest.xml)
```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>
```

#### iOS (ios/Runner/Info.plist)
```xml
<key>NSLocationWhenInUseUsageDescription</key>
<string>This app needs access to location for weather data.</string>
<key>NSLocationAlwaysUsageDescription</key>
<string>This app needs access to location for weather data.</string>
```

## 🧪 Testing

### Manual Testing Checklist

- [ ] Location-based weather loading
- [ ] City search functionality
- [ ] Add/remove favorites
- [ ] View 5-day forecast
- [ ] Change temperature units
- [ ] Toggle theme modes
- [ ] Offline data caching
- [ ] Navigation between screens
- [ ] Error handling (no internet, invalid city, etc.)

## 📊 Features Implementation

| Feature | Status | Description |
|---------|--------|-------------|
| Location-based search | ✅ | GPS location with weather data |
| City search | ✅ | Search cities worldwide |
| Favorites | ✅ | Save and manage favorite cities |
| 5-day forecast | ✅ | Detailed forecast with charts |
| Temperature units | ✅ | Celsius, Fahrenheit, Kelvin |
| Theme customization | ✅ | Light, Dark, System themes |
| Data caching | ✅ | 30-minute cache duration |
| Weather alerts | ✅ | Notification settings |

## 🎯 Software Design Patterns

1. **MVVM (Model-View-ViewModel)**: Architectural pattern
2. **Provider Pattern**: State management
3. **Repository Pattern**: Data access abstraction
4. **Singleton Pattern**: Service instances
5. **Factory Pattern**: Model creation from JSON

## 🔐 Security & Performance

- API key should be moved to environment variables in production
- Data caching reduces API calls (cost-effective)
- Error handling for network failures
- Loading states for better UX
- Lazy loading for lists
- Image caching for performance

## 📱 Screenshots & Demo

(Add screenshots of each screen here)

1. Splash Screen
2. Home Screen with weather data
3. Search functionality
4. Favorites list
5. 5-day forecast with chart
6. Settings screen

## 🎓 Learning Outcomes

- Flutter app development
- State management with Provider
- REST API integration
- Local data persistence
- Location services
- UI/UX design principles
- Clean architecture implementation
- Git version control

## 📄 License

This project is created for educational purposes as part of BSC Mobile Application coursework.

## 👨‍💻 Developer

[Your Name]
BSC Mobile Application Development
Course Work 1 - Weather Application

---

## 🔄 Future Enhancements

- Weather radar map
- Weather widgets
- Push notifications for severe weather
- Multiple language support
- Weather comparison between cities
- Historical weather data
- Social sharing features
- Weather-based outfit suggestions
