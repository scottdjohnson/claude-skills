---
name: daily-update
description: Fetches a quick daily briefing - current weather in Oakland and San Francisco, the USD to ILS exchange rate, and the WDAY (Workday) stock price. Use when the user asks for their "daily update", "morning update", or similar recurring check-in.
---

Gather and report the following current information:

1. **Weather - Oakland, CA** and **2. Weather - San Francisco, CA**: use the free Open-Meteo API via WebFetch (no key required, not blocked like scraping AccuWeather/etc.) rather than web search — web search results for weather are often stale/cached and unreliable. Fetch:
   - Oakland: `https://api.open-meteo.com/v1/forecast?latitude=37.8044&longitude=-122.2712&current=temperature_2m,weather_code,wind_speed_10m,relative_humidity_2m&temperature_unit=fahrenheit&timezone=America%2FLos_Angeles`
   - San Francisco: `https://api.open-meteo.com/v1/forecast?latitude=37.7749&longitude=-122.4194&current=temperature_2m,weather_code,wind_speed_10m,relative_humidity_2m&temperature_unit=fahrenheit&timezone=America%2FLos_Angeles`
   - Prompt WebFetch to extract `temperature_2m`, `weather_code`, `wind_speed_10m`, `relative_humidity_2m`, and the observation time from the JSON.
   - Translate `weather_code` (WMO code) to a short condition label, e.g.: 0 = clear, 1-2 = mostly clear/partly cloudy, 3 = overcast, 45/48 = fog, 51-57 = drizzle, 61-67 = rain, 71-77 = snow, 80-82 = rain showers, 95-99 = thunderstorm.
   - Cite the source as [Open-Meteo](https://open-meteo.com/).
3. **Exchange rate**: current USD to ILS (Israeli New Shekel) rate — use web search.
4. **Stock price**: current WDAY (Workday, Inc.) stock price, including change amount/percentage — use web search; if results across sources disagree, cross-check with a WebFetch of `https://www.google.com/finance/quote/WDAY:NASDAQ`.

Instead of printing the results in chat, write a self-contained HTML file to `~/Desktop/daily-update.html` (overwrite if it already exists) that displays the results as a concise, scannable summary grouped by category (weather, exchange rate, stock), including source links for each data point. Prominently display a "Last updated" timestamp near the top (date + local time, e.g. from the Open-Meteo observation time or the current system time — not a placeholder) so it's clear at a glance how fresh the file is. Format the time in 24-hour notation, including seconds and the time zone abbreviation (e.g. "14:23:05 PDT"), not 12-hour AM/PM. After writing the file, send it to the user with SendUserFile (display: "render") and give a one-sentence confirmation in chat — do not also print the full results as text.
