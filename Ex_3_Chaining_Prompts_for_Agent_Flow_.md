# Chaining prompts for Agent Flow

- 1st prompt ; Ask for a user's query; What’s the temperature in Paris?

# 1st output; 
```
It's currently **52°F** (about 11°C) in Paris, with mostly cloudy skies. Highs today will reach around 57°F. A pretty typical cool February day in the city!
```

- 2nd prompt ; simulate a call to the weather API.

# 2nd output;
```
GET https://api.weather.example.com/v1/current?location=Paris,FR&units=metric
Authorization: Bearer <API_KEY>
```
```json
{
  "location": {
    "city": "Paris",
    "country": "France",
    "lat": 48.8566,
    "lon": 2.3522,
    "timezone": "Europe/Paris"
  },
  "current": {
    "temperature_c": 11.2,
    "feels_like_c": 9.0,
    "humidity_percent": 78,
    "wind_kph": 14.4,
    "wind_direction": "SW",
    "condition": "Mostly Cloudy",
    "visibility_km": 10,
    "pressure_mb": 1012,
    "uv_index": 1
  },
  "updated_at": "2026-02-23T21:45:00Z"
}
```

- 3rd prompt ; format the final answer back to the user


# output; 

```
Here's the formatted weather summary for Paris:

---

🌥️ **Paris, France — Current Weather**

| Detail | Value |
|---|---|
| 🌡️ Temperature | 11.2°C (52°F) |
| 🤔 Feels Like | 9.0°C (48°F) |
| 💧 Humidity | 78% |
| 💨 Wind | 14.4 km/h SW |
| 👁️ Visibility | 10 km |
| 🔵 Pressure | 1012 mb |
| ☁️ Condition | Mostly Cloudy |

*Last updated: Feb 23, 2026 at 9:45 PM UTC*

---
```

- The chain process and outputs are been document, with each prompt step giving output connected to the final prompt output.


