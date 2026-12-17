# Weather Report (Python)

A command-line script that asks for a city, fetches its current weather from the OpenWeatherMap API, and writes a small report to `weather_info.txt`.

Built for the ShapeAI Python bootcamp.

## Output

```
-------------------------------------------------------------
Weather Stats for - PUNE  || 17 Dec 2026 | 10:30:00 PM
-------------------------------------------------------------
Current temperature is: 21.40 deg C
Current weather desc  : clear sky
Current Humidity      : 45 %
Current wind speed    : 2.1 kmph
```

## Run it

```bash
pip install requests
cd Shapeai_project
python weather_data.py
```

You need a free API key from [openweathermap.org](https://openweathermap.org/api); set it as `api_key` in `weather_data.py`.
