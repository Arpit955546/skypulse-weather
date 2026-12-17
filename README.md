# SkyPulse Weather

[**Open the live app ↗**](https://arpit955546.github.io/skypulse-weather/) · [Run locally](#run-locally) · [How it works](#how-it-works)

Check the weather where you are or search for a city. SkyPulse shows current conditions and a five-day forecast. Select any day to see when rain is most likely and how much to expect.

| Current conditions in Lucknow | Hourly forecast for Greater Noida |
| --- | --- |
| [![Lucknow weather dashboard with temperature, humidity and wind](./skypulse-current.jpg)](./skypulse-current.jpg) | [![Five-day forecast with tomorrow’s hourly breakdown for Greater Noida](./skypulse-forecast.jpg)](./skypulse-forecast.jpg) |

## Try it

1. Search for **Greater Noida** or choose **Use My Location** and allow location access.
2. Compare the current temperature with the feels-like temperature, humidity and wind speed.
3. Select **Tomorrow** in the five-day forecast. Compare the morning and evening hours to plan a trip. **%** shows the chance of precipitation and **mm** shows the expected amount.

## How it works

SkyPulse runs in the browser using [HTML](./index.html), [CSS](./style.css) and [vanilla JavaScript](./script.js). GitHub Pages serves the static files.

- **City search** uses the first match from the [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) to get coordinates.
- **Use My Location** requests coordinates from the browser and uses [BigDataCloud](https://www.bigdatacloud.com/) to look up the place name. City search works without location permission.
- **Forecasts** come from [Open-Meteo](https://open-meteo.com/). The app uses the hourly and daily data to display rain chances, temperatures and the selected day's details.

> The clock and the starting hour for today's forecast use your device time. They can differ from local time in a city outside your time zone.

## Run locally

With Git and Python 3 installed, run the following commands in a terminal.

~~~sh
git clone https://github.com/Arpit955546/skypulse-weather.git
cd skypulse-weather
python -m http.server 5500 --bind 127.0.0.1
~~~

Open [127.0.0.1:5500](http://127.0.0.1:5500/). On Windows, you can use `py` in place of `python`. The app needs an internet connection for weather data. No build step or API key is required.
