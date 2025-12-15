# API Documentation - Weather Mate

## OpenWeatherMap API Integration

### Base URLs

```
Weather API: https://api.openweathermap.org/data/2.5
Geocoding API: https://api.openweathermap.org/geo/1.0
```

### Authentication

All requests require an API key as a query parameter:
```
?appid=YOUR_API_KEY
```

---

## API Endpoints

### 1. Current Weather Data

**Endpoint:** `/data/2.5/weather`

**Method:** GET

**Description:** Get current weather data for a specific location

#### By City Name

```http
GET /data/2.5/weather?q={city name}&appid={API key}&units=metric
```

**Parameters:**
- `q` (required): City name, state code, and country code divided by comma
- `appid` (required): Your unique API key
- `units` (optional): Units of measurement (metric, imperial, standard)

**Example Request:**
```http
GET https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric
```

**Example Response:**
```json
{
  "coord": {
    "lon": -0.1257,
    "lat": 51.5085
  },
  "weather": [
    {
      "id": 800,
      "main": "Clear",
      "description": "clear sky",
      "icon": "01d"
    }
  ],
  "main": {
    "temp": 15.2,
    "feels_like": 14.8,
    "temp_min": 13.5,
    "temp_max": 17.0,
    "pressure": 1013,
    "humidity": 72
  },
  "wind": {
    "speed": 3.5,
    "deg": 240
  },
  "clouds": {
    "all": 20
  },
  "dt": 1638360000,
  "sys": {
    "country": "GB"
  },
  "name": "London",
  "visibility": 10000,
  "timezone": 0
}
```

#### By Coordinates

```http
GET /data/2.5/weather?lat={lat}&lon={lon}&appid={API key}&units=metric
```

**Parameters:**
- `lat` (required): Latitude
- `lon` (required): Longitude
- `appid` (required): Your unique API key
- `units` (optional): Units of measurement

**Example Request:**
```http
GET https://api.openweathermap.org/data/2.5/weather?lat=51.5074&lon=-0.1278&appid=YOUR_API_KEY&units=metric
```

---

### 2. 5 Day / 3 Hour Forecast

**Endpoint:** `/data/2.5/forecast`

**Method:** GET

**Description:** Get weather forecast for 5 days with data every 3 hours

```http
GET /data/2.5/forecast?lat={lat}&lon={lon}&appid={API key}&units=metric
```

**Parameters:**
- `lat` (required): Latitude
- `lon` (required): Longitude
- `appid` (required): Your unique API key
- `units` (optional): Units of measurement

**Example Request:**
```http
GET https://api.openweathermap.org/data/2.5/forecast?lat=51.5074&lon=-0.1278&appid=YOUR_API_KEY&units=metric
```

**Example Response:**
```json
{
  "cod": "200",
  "message": 0,
  "cnt": 40,
  "list": [
    {
      "dt": 1638360000,
      "main": {
        "temp": 15.2,
        "feels_like": 14.8,
        "temp_min": 13.5,
        "temp_max": 17.0,
        "pressure": 1013,
        "humidity": 72
      },
      "weather": [
        {
          "id": 800,
          "main": "Clear",
          "description": "clear sky",
          "icon": "01d"
        }
      ],
      "clouds": {
        "all": 20
      },
      "wind": {
        "speed": 3.5,
        "deg": 240
      },
      "pop": 0.2,
      "dt_txt": "2021-12-01 12:00:00"
    }
  ],
  "city": {
    "name": "London",
    "coord": {
      "lat": 51.5074,
      "lon": -0.1278
    },
    "country": "GB"
  }
}
```

---

### 3. Geocoding API - Direct

**Endpoint:** `/geo/1.0/direct`

**Method:** GET

**Description:** Convert city name to geographic coordinates

```http
GET /geo/1.0/direct?q={city name},{state code},{country code}&limit={limit}&appid={API key}
```

**Parameters:**
- `q` (required): City name, state code (only for US), country code
- `limit` (optional): Number of locations in response (default: 5)
- `appid` (required): Your unique API key

**Example Request:**
```http
GET https://api.openweathermap.org/geo/1.0/direct?q=London&limit=5&appid=YOUR_API_KEY
```

**Example Response:**
```json
[
  {
    "name": "London",
    "local_names": {
      "en": "London"
    },
    "lat": 51.5074,
    "lon": -0.1278,
    "country": "GB",
    "state": "England"
  }
]
```

---

### 4. Geocoding API - Reverse

**Endpoint:** `/geo/1.0/reverse`

**Method:** GET

**Description:** Convert geographic coordinates to city name

```http
GET /geo/1.0/reverse?lat={lat}&lon={lon}&limit={limit}&appid={API key}
```

**Parameters:**
- `lat` (required): Latitude
- `lon` (required): Longitude
- `limit` (optional): Number of locations in response (default: 1)
- `appid` (required): Your unique API key

**Example Request:**
```http
GET https://api.openweathermap.org/geo/1.0/reverse?lat=51.5074&lon=-0.1278&limit=1&appid=YOUR_API_KEY
```

**Example Response:**
```json
[
  {
    "name": "City of London",
    "local_names": {
      "en": "City of London"
    },
    "lat": 51.5156,
    "lon": -0.0919,
    "country": "GB"
  }
]
```

---

## Weather Icons

Weather icons are available at:
```
https://openweathermap.org/img/wn/{icon}@2x.png
```

Where `{icon}` is the icon code from the API response (e.g., "01d", "10n")

**Icon Codes:**
- `01d/01n` - Clear sky
- `02d/02n` - Few clouds
- `03d/03n` - Scattered clouds
- `04d/04n` - Broken clouds
- `09d/09n` - Shower rain
- `10d/10n` - Rain
- `11d/11n` - Thunderstorm
- `13d/13n` - Snow
- `50d/50n` - Mist

**Sizes Available:**
- Standard: `@2x` (100x100 px)
- Large: `@4x` (200x200 px)

---

## Units of Measurement

**Temperature:**
- `metric`: Celsius
- `imperial`: Fahrenheit
- `standard`: Kelvin (default)

**Wind Speed:**
- `metric`: meter/sec
- `imperial`: miles/hour
- `standard`: meter/sec

**Pressure:** hPa (hectopascal)

**Humidity:** % (percentage)

**Visibility:** meters

---

## Rate Limits

**Free Plan:**
- 1,000 API calls per day
- 60 calls per minute

**Best Practices:**
- Implement caching (30 minutes recommended)
- Handle rate limit errors (HTTP 429)
- Use appropriate cache headers

---

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| 200 | OK | Successful response |
| 400 | Bad Request | Invalid request parameters |
| 401 | Unauthorized | Invalid API key |
| 404 | Not Found | City not found |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server error |

**Error Response Example:**
```json
{
  "cod": "404",
  "message": "city not found"
}
```

---

## Implementation in Weather Mate

### Service Class: `WeatherApiService`

```dart
class WeatherApiService {
  final String _baseUrl = 'https://api.openweathermap.org/data/2.5';
  final String _geoUrl = 'https://api.openweathermap.org/geo/1.0';
  final String _apiKey = 'YOUR_API_KEY';

  Future<Weather> getCurrentWeatherByCity(String cityName) async {
    final url = Uri.parse(
      '$_baseUrl/weather?q=$cityName&appid=$_apiKey&units=metric',
    );
    final response = await http.get(url);
    
    if (response.statusCode == 200) {
      return Weather.fromJson(json.decode(response.body));
    } else {
      throw ApiException('Failed to load weather');
    }
  }

  Future<Forecast> getForecast(double lat, double lon) async {
    final url = Uri.parse(
      '$_baseUrl/forecast?lat=$lat&lon=$lon&appid=$_apiKey&units=metric',
    );
    final response = await http.get(url);
    
    if (response.statusCode == 200) {
      return Forecast.fromJson(json.decode(response.body));
    } else {
      throw ApiException('Failed to load forecast');
    }
  }

  Future<List<City>> searchCities(String query) async {
    final url = Uri.parse(
      '$_geoUrl/direct?q=$query&limit=5&appid=$_apiKey',
    );
    final response = await http.get(url);
    
    if (response.statusCode == 200) {
      final List<dynamic> data = json.decode(response.body);
      return data.map((item) => City.fromJson(item)).toList();
    } else {
      throw ApiException('Failed to search cities');
    }
  }
}
```

---

## Testing API Calls

### Using cURL

**Test Current Weather:**
```bash
curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_API_KEY&units=metric"
```

**Test Forecast:**
```bash
curl "https://api.openweathermap.org/data/2.5/forecast?lat=51.5074&lon=-0.1278&appid=YOUR_API_KEY&units=metric"
```

**Test Geocoding:**
```bash
curl "https://api.openweathermap.org/geo/1.0/direct?q=London&limit=5&appid=YOUR_API_KEY"
```

---

## Resources

- [OpenWeatherMap API Documentation](https://openweathermap.org/api)
- [Current Weather Data](https://openweathermap.org/current)
- [5 Day Forecast](https://openweathermap.org/forecast5)
- [Geocoding API](https://openweathermap.org/api/geocoding-api)
- [Weather Icons](https://openweathermap.org/weather-conditions)

---

## Support

For API issues:
- Email: support@openweathermap.org
- FAQ: https://openweathermap.org/faq
