# wttr.in Weather

A compact weather widget showing current conditions and a multi-day forecast, powered by [wttr.in](https://wttr.in). Requires no API key or account — just set your city name.

![Preview](preview.png)

## Features

- Current temperature and "feels like"
- Weather description (e.g. "Partly cloudy")
- Daily high/low, wind speed + direction, humidity
- Multi-day forecast strip (today + next days)

## Setup

### 1. Set the environment variable

In your `glance.yml` environment or `.env` file:

```
WEATHER_CITY=Toronto
```

You can use any city name, e.g. `London`, `New York`, `Tokyo`, or a more precise location like `Paris,France`.

### 2. Add the widget

```yaml
- type: custom-api
  title: ${WEATHER_CITY}
  cache: 30m
  url: https://wttr.in/${WEATHER_CITY}?format=j1
  template: |
    <div class="flex flex-column gap-10">
      <div class="flex gap-15 items-center">
        <div class="text-center" style="min-width: 4.5rem">
          <div class="color-highlight" style="font-size: 2.8rem; line-height: 1.1">{{ .JSON.String "current_condition.0.temp_C" }}°</div>
          <div class="size-h6 color-subdue margin-top-3">feels {{ .JSON.String "current_condition.0.FeelsLikeC" }}°</div>
        </div>
        <div class="flex flex-column gap-4">
          <div class="size-h4">{{ .JSON.String "current_condition.0.weatherDesc.0.value" }}</div>
          <div class="size-h5 color-subdue">↑ {{ .JSON.String "weather.0.maxtempC" }}°  ↓ {{ .JSON.String "weather.0.mintempC" }}°</div>
          <div class="size-h5 color-subdue">{{ .JSON.String "current_condition.0.windspeedKmph" }} km/h {{ .JSON.String "current_condition.0.winddir16Point" }}</div>
          <div class="size-h5 color-subdue">Humidity {{ .JSON.String "current_condition.0.humidity" }}%</div>
        </div>
      </div>
      <div class="flex justify-between text-center">
        {{ range $i, $day := .JSON.Array "weather" }}
          <div>
            {{ if eq $i 0 }}<div class="size-h6 uppercase color-subdue">Today</div>
            {{ else if eq $i 1 }}<div class="size-h6 uppercase color-subdue">Tmrw</div>
            {{ else }}<div class="size-h6 uppercase color-subdue">{{ slice ($day.String "date") 5 10 }}</div>
            {{ end }}
            <div class="size-h4 color-highlight">{{ $day.String "maxtempC" }}°</div>
            <div class="size-h6 color-subdue">{{ $day.String "mintempC" }}°</div>
          </div>
        {{ end }}
      </div>
    </div>
```

### Fahrenheit variant

Swap `temp_C` → `temp_F`, `FeelsLikeC` → `FeelsLikeF`, `maxtempC`/`mintempC` → `maxtempF`/`mintempF` throughout the template. The API URL remains the same.

## Notes

- wttr.in is a free, no-auth service. Rate limiting is generous for dashboard use at a `30m` cache interval.
- The API returns 3 days of forecast data (today + 2 more), so the forecast strip will always show 3 entries.
- `weatherDesc` is a plain-English string (e.g. "Overcast", "Light rain", "Sunny").
