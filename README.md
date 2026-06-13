# SensorApp - Kevin Simmons
### CS 360 Mobile Architecture & Programming | SNHU

## Overview
An Android application that reads and displays real-time accelerometer sensor data using the Android SensorManager API. The app displays live X, Y, and Z axis values on screen, updating continuously as the device moves.

## Features
- Real-time accelerometer data display
- X, Y, and Z axis readings updated live
- Proper sensor lifecycle management (registers in onResume, unregisters in onPause)
- Clean, simple UI built with LinearLayout

## Tech Stack
- **Language:** Java
- **Min SDK:** API 34 (Android 14)
- **Target SDK:** API 35
- **Build System:** Gradle (Groovy DSL)
- **Sensor:** TYPE_ACCELEROMETER via Android SensorManager

## Project Structure
```
SensorAppKevinSimmons/
├── app/
│   ├── src/main/
│   │   ├── java/com/example/sensorappkevinsimmons/
│   │   │   └── MainActivity.java
│   │   ├── res/layout/
│   │   │   └── activity_main.xml
│   │   └── AndroidManifest.xml
│   └── build.gradle
└── README.md
```

## How It Works
1. On launch, the app retrieves the `SensorManager` system service
2. It requests the default `TYPE_ACCELEROMETER` sensor
3. A `SensorEventListener` is registered to receive updates
4. Each sensor event updates the X, Y, Z TextViews on screen
5. The listener is unregistered when the app is paused to save battery

## Course Information
- **Course:** CS 360 - Mobile Architecture & Programming
- **School:** Southern New Hampshire University (SNHU)
- **Student:** Kevin Simmons
