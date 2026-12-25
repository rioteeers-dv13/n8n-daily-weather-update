# Daily Weather Report to Discord (n8n)

This is my first n8n project. It sends me a weather report for Cavite on Discord every morning at 8 AM.

![Workflow](screenshots/workflow.png)

## What it does

Every day at 8 AM the workflow gets the current weather from Open-Meteo and posts it to my Discord channel. The message has the date, temperature, humidity, rain and the weather condition.

I used Open-Meteo because it's free and you don't need an account or API key.

![Discord message](screenshots/discord-message.png)

## How it works

The workflow has 3 nodes:

1. **Schedule Trigger** - runs the workflow every day at 8 AM (Manila time).
2. **HTTP Request** - gets the weather data from the Open-Meteo API using the latitude and longitude of Cavite.
3. **Discord** - sends the message to my channel using a webhook.

This is the message I set up in the Discord node:

```
Magandang Umaga, Allen! ☀️

This is your personal weather report for today:
🌤️ Weather in Cavite - {{ $now.setZone('Asia/Manila').toFormat('cccc, LLL d') }}
🌡️ Temperature: {{ $json.current.temperature_2m }} °C
💧 Humidity: {{ $json.current.relative_humidity_2m }}%
🌧️ Rain: {{ $json.current.rain }} mm
☁️ Condition: {{ ({0:'Clear sky', 1:'Mainly clear', 2:'Partly cloudy', 3:'Overcast', ...})[$json.current.weather_code] || 'Code ' + $json.current.weather_code }}
```

The values inside `{{ }}` come from the HTTP Request output. For the condition, Open-Meteo only gives a number (weather code), so I used their WMO code table to turn the number into words like "Clear sky". If the code is not on my list it just shows the number.

## Tools used

- n8n (self-hosted on my PC)
- Open-Meteo API
- Discord webhook

## How to set it up

1. Import `workflow.json` in n8n.
2. Create a webhook in your Discord server (Server Settings > Integrations > Webhooks) and copy the URL.
3. Add the webhook URL as a credential in the Discord node.
4. Change the latitude and longitude in the HTTP Request if you want a different city.
5. Set the timezone in the workflow settings.
6. Save and click **Publish** so the schedule runs on its own.

Note: since n8n runs on my PC, the report only goes out if n8n is running at 8 AM.

## Problems I ran into

- My first messages showed `[object Object]` instead of the weather. I was pointing to the whole `current` object instead of one value. I fixed it by using the exact field, like `current.temperature_2m`.
- The schedule was using New York time at first so it would have posted at night here. I changed the timezone in the workflow settings.
- Open-Meteo's timezone list didn't have Asia/Manila, so I used a timezone with the same UTC+8 offset for the weather data.
- After editing, the Discord node showed a warning and stopped sending. I re-selected the operation (Send a Message) and it worked again.
- The schedule didn't run until I clicked Publish. In my n8n version that's what turns the workflow on.
- n8n would not start after it crashed once. The error was about the expression engine, and I fixed it by setting n8n to use the legacy engine.

## What I want to add next

- A warning when heavy rain is expected
- A 3 day forecast every Monday
- Saving the daily weather to Google Sheets
