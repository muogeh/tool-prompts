# Simulated Api Call (weather Examle)

- prompt; Simulate a weather API response for Paris today.


# output; 
```
{
  "location": {
    "city": "",
    "country": "France",
    "latitude": 48.8566,
    "longitude": 2.3522
  },
  "current": {
    "timestamp": "2026-02-23T09:00:00+01:00",
    "temperature_celsius": 7.5,
    "temperature_fahrenheit": 45.5,
    "feels_like_celsius": 5.8,
    "feels_like_fahrenheit": 42.4,
    "weather": {
      "main": "Cloudy",
      "description": "Overcast clouds",
      "icon": "03d"
    },
    "humidity_percent": 82,
    "pressure_hPa": 1012,
    "wind": {
      "speed_kph": 18,
      "direction_deg": 210
    },
    "visibility_km": 10,
    "uv_index": 1
  },
  "forecast": {
    "today": {
      "temperature_min_celsius": 5,
      "temperature_max_celsius": 10,
      "temperature_min_fahrenheit": 41,
      "temperature_max_fahrenheit": 50,
      "chance_of_rain_percent": 20,
      "sunrise": "07:24",
      "sunset": "18:01"
    }
  },
  "alerts": []
}
```

- prompt with expected output of JSON schema; Simulate a weather API response for Paris today.”expected JSON schema{Location; , temperature_celsius:, condition:}

# output; 
```json
{
  "Location": "Paris",
  "temperature_celsius": 12,
  "condition": "Partly cloudy"
}
```

- prompt with expected output of JSON schema; Simulate a weather API response for Lagos today.”expected JSON schema{Location; , temperature_celsius:, condition:}


# output;
```json
{
  "Location": "Lagos",
  "temperature_celsius": 30,
  "condition": "Partly Cloudy"
}
```

- prompt with expected output of JSON schema; Simulate a weather API response for Benue today.”expected JSON schema{Location; , temperature_celsius:, condition:}


# output;
```json
{
  "Location": "Benue",
  "temperature_celsius": 29.5,
  "condition": "Partly cloudy"
}
```

Tested the model with different cities and saw that each of the cities has a different temperature weather degree figure, showing that each city has a different weather situation. 


