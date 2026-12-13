---
title: WeatherSCW privacy policy
---

# WeatherSCW privacy policy

Effective December 13, 2026 (updated for version 0.5.0)

WeatherSCW is a weather app and set of home-screen widgets for Android. It has no accounts, no
advertising, no analytics, and no crash reporting. The developer does not run a server and never
receives your data. Nothing is sold or shared for advertising.

## What the app sends, and to whom

To show a forecast, the app asks weather services for it directly over an encrypted (HTTPS)
connection:

- **The National Weather Service (weather.gov)** receives the coordinates of a US location to return
  its forecast, any weather alerts in effect there, and, unless you choose the forecast for current
  conditions in Settings, recent readings from a nearby weather station.
- **Open-Meteo (open-meteo.com)** receives the coordinates of a location to return its forecast:
  locations outside the US, days 8 to 16 of the 16-day forecast, and any time the National Weather
  Service is unavailable. When you search for a place, the text you type (a city name, ZIP code, or
  postal code) is sent to Open-Meteo to find matching places.
- **Your device's own location-naming service.** To show a name such as "Springfield"
  for your current location, the app asks Android to turn the coordinates into a place name. That
  service is part of your phone's software, not the app.

Coordinates for your current location are rounded to about 100 meters before they are sent. Each
request identifies the app and the developer's contact address, which the National Weather Service
requires; this is the same for every installation and does not identify you or your device. The app
never sends an advertising ID, device ID, account, or any contact information of yours.

These services handle the requests under their own terms:
[National Weather Service](https://www.weather.gov/documentation/services-web-api) and
[Open-Meteo](https://open-meteo.com/en/terms).

## Location

Location permission is optional. The app asks for it only when you choose to use your current
location; searched and saved places work without it.

If you set up a current-location widget or turn on **Follow my location** in Settings, the app first
explains why, then asks for location access all the time, so a widget can follow you while the app
is closed. It then uses only locations your phone has already found for other apps, reacts only to
moves of about 1.5 km (1 mile) or more, and checks your location when a widget refreshes. Your
location is used only to name the place and get its forecast. It is not logged or kept as a
history: only the most recent current location is stored, on your phone.

You can remove the app's location access at any time, from Settings → Follow my location →
Location access in the app, or from Android's settings.

## What stays on your phone

The app keeps the following in its private storage on your device:

- places you save, and the most recent current location;
- your settings, such as units and widget colors;
- each widget's chosen place;
- recent forecasts and weather alerts, so widgets and the app work offline (kept for up to seven
  days);
- which weather warnings you have already been notified about, until each warning ends.

This data is excluded from Android cloud backup and device transfer. It never leaves your phone
except as described above, and it is deleted when you clear the app's storage or uninstall it.

## Notifications

If you allow notifications, the app posts one when the National Weather Service issues a warning
for a place the app or a widget shows. Notifications are created on your phone from the alerts
described above; no notification service or server is involved. You can turn them off in the app's
Settings or in Android's settings.

## Children

WeatherSCW is a general-audience app and is not directed at children. It does not knowingly collect
personal information from anyone.

## Changes

If the app's data handling changes, this page will be updated and the effective date above will
change.

## Contact

Questions about this policy: [muzicman0@gmail.com](mailto:muzicman0@gmail.com)
