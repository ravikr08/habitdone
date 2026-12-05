# HabitDone

HabitDone is an offline-first Android habit tracker for building consistent routines. It supports parent habits and sub-habits, a 90-day activity heatmap, data backup and restore, and Android home-screen widgets.

## Features

- **Habit tracking:** Create and manage habits and their completion history.
- **Parent and sub-habits:** Organize related routines into a hierarchy.
- **90-day heatmaps:** Review recent consistency and activity patterns at a glance.
- **Home-screen widgets:** Check habit progress from the Android launcher using Glance widgets.
- **Backup and restore:** Export and restore habit data as JSON through Android's Storage Access Framework.
- **Offline-first:** Designed to keep habit data available locally on the device.

## Tech Stack

- Kotlin
- Jetpack Compose
- Material 3
- Room
- Kotlin Coroutines
- AndroidX Navigation Compose
- Android Glance App Widgets
- Gradle Kotlin DSL

## Requirements

- Android Studio with a compatible Android SDK
- Android SDK 24 (Android 7.0) or later
- JDK version supported by the project's Android Gradle Plugin

## Build and Run

1. Clone the repository:

   ```bash
   git clone https://github.com/ravikr08/habitdone.git
   cd habitdone
   ```

2. Open the project directory in Android Studio.
3. Allow Gradle to sync and install any required Android SDK components.
4. Select the `app` run configuration and launch it on an emulator or a connected Android device.

To create a debug APK, use the Gradle task **app → Tasks → build → assembleDebug** in Android Studio, or run the equivalent Gradle task if a Gradle wrapper is available in your checkout.

## Project Structure

```text
habitdone/
├── app/
│   └── src/
│       └── main/
│           ├── java/       # Kotlin application source
│           ├── res/        # Android resources
│           └── AndroidManifest.xml
├── gradle/                 # Gradle configuration
├── build.gradle.kts
├── settings.gradle.kts
└── README.md
```

## Data and Permissions

HabitDone is designed for local habit tracking. JSON backup and restore use Android's Storage Access Framework so the user can choose where to read or save backup files. The app manifest currently declares no runtime permissions.

## Repository

[View the source code](https://github.com/ravikr08/habitdone)
