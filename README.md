# HeatWatch Android

A starter Android Studio project for local weather and estimated heat-index monitoring.

## Build an APK
1. Install Android Studio (current stable) and Android SDK 35.
2. Open this folder in Android Studio.
3. Allow Gradle sync and install any requested SDK/build components.
4. Select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Data and accuracy notes
- Weather fields are fetched live from the Open-Meteo forecast API over HTTPS.
- Default coordinates are an approximate General Santos City starting point, not a surveyed coordinate for Sitio Calfungal. Tap **Use GPS** outdoors for the phone's latest available location fix.
- Current temperature and humidity are forecast-model grid values, not necessarily readings from a nearby physical weather station.
- Heat index is calculated from temperature and relative humidity using the NOAA Rothfusz regression in Fahrenheit, then converted to Celsius. It is an estimate and may differ from PAGASA's official station-derived heat index.
- Heat category thresholds follow the commonly published PAGASA bands: 27–32°C Caution; 33–41°C Extreme Caution; 42–51°C Danger; 52°C+ Extreme Danger.
- The app does not claim to be an official PAGASA alert system. For official warnings, check PAGASA.
- The hourly list shows the next 12 forecast hours. The project currently has manual refresh and GPS selection; it does not yet implement background notifications or a 7-day forecast screen.

## Important
This project is source code, not a compiled APK. Build it in Android Studio to create and sign the APK. For distribution outside your own phone, create a release build and sign it securely.
