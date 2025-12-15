# Weather Mate - Architecture Documentation

## System Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│                         PRESENTATION LAYER                              │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐ │
│  │   Splash    │  │    Home     │  │   Search    │  │  Favorites  │ │
│  │   Screen    │  │   Screen    │  │   Screen    │  │   Screen    │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘ │
│                                                                         │
│  ┌─────────────┐  ┌─────────────┐                                     │
│  │  Forecast   │  │  Settings   │                                     │
│  │   Screen    │  │   Screen    │                                     │
│  └─────────────┘  └─────────────┘                                     │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────┐    │
│  │                     Widgets & UI Components                    │    │
│  │  • WeatherCard  • WeatherDetailsGrid  • Custom Components    │    │
│  └──────────────────────────────────────────────────────────────┘    │
└────────────────────────────────────────────────────────────────────────┘
                                   ↕
┌────────────────────────────────────────────────────────────────────────┐
│                      STATE MANAGEMENT LAYER                             │
│                         (Provider Pattern)                              │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │
│  │   Weather    │  │    Search    │  │  Favorites   │                │
│  │  ViewModel   │  │  ViewModel   │  │  ViewModel   │                │
│  └──────────────┘  └──────────────┘  └──────────────┘                │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐                                   │
│  │  Forecast    │  │  Settings    │                                   │
│  │  ViewModel   │  │  ViewModel   │                                   │
│  └──────────────┘  └──────────────┘                                   │
│                                                                         │
│  States: initial | loading | loaded | error                           │
└────────────────────────────────────────────────────────────────────────┘
                                   ↕
┌────────────────────────────────────────────────────────────────────────┐
│                        BUSINESS LOGIC LAYER                             │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐      │
│  │                       Data Models                            │      │
│  │  • Weather  • Forecast  • ForecastItem  • City             │      │
│  └─────────────────────────────────────────────────────────────┘      │
│                                                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │   WeatherAPI     │  │    Location      │  │    Storage       │   │
│  │    Service       │  │    Service       │  │    Service       │   │
│  │                  │  │                  │  │                  │   │
│  │ • getCurrentWeather│ • getLocation   │  │ • Favorites      │   │
│  │ • getForecast    │  │ • checkPermission│  │ • Settings       │   │
│  │ • searchCities   │  │                  │  │ • Cache          │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────┐      │
│  │                      Utilities                               │      │
│  │  • Exceptions  • Validators  • Helpers                      │      │
│  └─────────────────────────────────────────────────────────────┘      │
└────────────────────────────────────────────────────────────────────────┘
                                   ↕
┌────────────────────────────────────────────────────────────────────────┐
│                           DATA LAYER                                    │
│                                                                         │
│  ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │  OpenWeatherMap  │  │   Hive Database  │  │     Geolocator   │   │
│  │       API        │  │   (Local NoSQL)  │  │    (GPS/Network) │   │
│  │                  │  │                  │  │                  │   │
│  │ • Current Weather│  │ • Favorites Box  │  │ • getCurrentPos  │   │
│  │ • 5-Day Forecast │  │ • Settings Box   │  │ • Permissions    │   │
│  │ • Geocoding      │  │ • Cache Box      │  │                  │   │
│  └──────────────────┘  └──────────────────┘  └──────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
```

## Data Flow Diagram

```
User Interaction
      ↓
  View (Screen)
      ↓
  ViewModel (notifyListeners)
      ↓
   Service Layer
      ↓
  ┌─────────────────┐
  │  API / Storage  │
  │  / Location     │
  └─────────────────┘
      ↓
  Parse Data → Model
      ↓
  Update ViewModel State
      ↓
  Notify Listeners
      ↓
  Rebuild UI (Consumer/Selector)
```

## Component Interaction Flow

### 1. Weather Loading Flow

```
HomeScreen
    ↓
WeatherViewModel.loadWeatherByLocation()
    ↓
LocationService.getCurrentLocation()
    ↓
WeatherApiService.getCurrentWeatherByCoordinates()
    ↓
OpenWeatherMap API
    ↓
Weather Model (fromJson)
    ↓
StorageService.cacheData()
    ↓
Update State & notifyListeners()
    ↓
UI Rebuild with Weather Data
```

### 2. City Search Flow

```
SearchScreen
    ↓
User types in TextField
    ↓
SearchViewModel.searchCities(query)
    ↓
WeatherApiService.searchCities()
    ↓
Geocoding API
    ↓
List<City> Models
    ↓
Update State & notifyListeners()
    ↓
Display Results in ListView
    ↓
User Selects City
    ↓
WeatherViewModel.loadWeatherByCoordinates()
    ↓
Navigate to HomeScreen
```

### 3. Favorites Management Flow

```
HomeScreen (Tap Favorite Icon)
    ↓
FavoritesViewModel.addFavorite(city)
    ↓
StorageService.addFavorite()
    ↓
Hive Box (Persistent Storage)
    ↓
Update State & notifyListeners()
    ↓
UI Rebuild with Updated Icon
    ↓
Navigate to FavoritesScreen
    ↓
FavoritesViewModel.loadFavoritesWeather()
    ↓
Multiple API Calls (for each favorite)
    ↓
Display Weather for All Favorites
```

## State Management Pattern

### Provider Setup (main.dart)

```dart
MultiProvider(
  providers: [
    ChangeNotifierProvider(create: (_) => WeatherViewModel()),
    ChangeNotifierProvider(create: (_) => FavoritesViewModel()),
    ChangeNotifierProvider(create: (_) => SearchViewModel()),
    ChangeNotifierProvider(create: (_) => ForecastViewModel()),
    ChangeNotifierProvider(create: (_) => SettingsViewModel()),
  ],
  child: MaterialApp(...)
)
```

### ViewModel Pattern

```dart
class WeatherViewModel extends ChangeNotifier {
  WeatherState _state = WeatherState.initial;
  Weather? _currentWeather;
  
  Future<void> loadWeather() async {
    _state = WeatherState.loading;
    notifyListeners(); // Update UI
    
    try {
      _currentWeather = await _apiService.getCurrentWeather();
      _state = WeatherState.loaded;
    } catch (e) {
      _state = WeatherState.error;
    }
    
    notifyListeners(); // Update UI
  }
}
```

### View Consumption

```dart
Consumer<WeatherViewModel>(
  builder: (context, viewModel, _) {
    if (viewModel.state == WeatherState.loading) {
      return CircularProgressIndicator();
    }
    return WeatherCard(weather: viewModel.currentWeather);
  },
)
```

## API Integration Architecture

### Service Layer Pattern

```
WeatherApiService
    ├── getCurrentWeatherByCity(cityName)
    ├── getCurrentWeatherByCoordinates(lat, lon)
    ├── getForecast(lat, lon)
    ├── searchCities(query)
    └── getCityByCoordinates(lat, lon)
```

### Error Handling

```
API Call
    ↓
Try-Catch Block
    ↓
Success → Return Model
    ↓
Failure → Throw Custom Exception
    ├── ApiException (API errors)
    ├── NetworkException (Connection errors)
    ├── CityNotFoundException (404)
    └── LocationException (GPS errors)
    ↓
ViewModel Catches Exception
    ↓
Update Error State
    ↓
Display Error UI
```

## Local Storage Architecture

### Hive Boxes Structure

```
Hive Database
    ├── favorites (Box)
    │   └── cities: List<City>
    ├── settings (Box)
    │   ├── temperatureUnit: String
    │   ├── themeMode: String
    │   └── notificationsEnabled: bool
    └── cache (Box)
        └── weather_[key]: {data, timestamp}
```

### Caching Strategy

```
API Request
    ↓
Check Cache (getCachedData)
    ↓
Cache Valid? (< 30 min)
    ├── Yes → Return Cached Data
    └── No → Make API Call
           ↓
       Cache Response
           ↓
       Return Fresh Data
```

## Routing Architecture

### Navigation Flow

```
Splash Screen (/)
    ↓ (Auto-navigate after 3s)
Home Screen (/home)
    ├─→ Search Screen (/search)
    ├─→ Favorites Screen (/favorites)
    ├─→ Forecast Screen (/forecast)
    └─→ Settings Screen (/settings)
```

### Route Generation

```dart
AppRoutes.generateRoute(RouteSettings settings) {
  switch (settings.name) {
    case '/home':
      return MaterialPageRoute(builder: (_) => HomeScreen());
    // ... other routes
  }
}
```

## Theme Architecture

### ThemeConfig

```
ThemeConfig
    ├── Light Theme
    │   ├── Colors (Primary, Secondary, Background)
    │   ├── Typography (Text Styles)
    │   └── Component Themes (Cards, Buttons, Inputs)
    └── Dark Theme
        ├── Colors (Adjusted for dark mode)
        ├── Typography
        └── Component Themes
```

### Dynamic Theme Switching

```
SettingsViewModel
    ↓
setThemeMode(ThemeMode.dark)
    ↓
StorageService.setThemeMode('dark')
    ↓
notifyListeners()
    ↓
MaterialApp rebuilds with darkTheme
```

## Performance Optimizations

1. **Image Caching**: Uses `cached_network_image` for weather icons
2. **Data Caching**: 30-minute cache to reduce API calls
3. **Lazy Loading**: ListView.builder for efficient list rendering
4. **State Management**: Provider for efficient UI updates
5. **Debouncing**: Search input debouncing (planned)

## Security Considerations

1. **API Key Storage**: Move to environment variables in production
2. **HTTPS Only**: All API calls use secure connections
3. **Permission Handling**: Proper location permission requests
4. **Error Handling**: Never expose sensitive error details to users

---

This architecture ensures:
- ✅ Separation of concerns
- ✅ Testability
- ✅ Maintainability
- ✅ Scalability
- ✅ Code reusability
