# FlashWake Android App (Kotlin + Jetpack Compose)

Simple Android alarm app that automatically turns ON the rear camera LED flashlight (`CameraManager.setTorchMode`) whenever an alarm rings — even when the screen is locked.

## Features
- Exact alarms via `AlarmManager.setAlarmClock()` (works through Android Doze mode)
- Automatic rear camera flashlight activation (`Steady`, `Strobe Blink`, `SOS`)
- Lockscreen `RingingActivity` with Snooze (5 min) and Stop Alarm buttons
- Automatically reschedules alarms after phone reboot (`BOOT_COMPLETED`)

## Option 1: Build APK in Android Studio (Recommended)
1. Open this unzipped folder in **Android Studio** (Ladybug or newer).
2. Let Gradle sync automatically.
3. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Copy `app/build/outputs/apk/debug/app-debug.apk` to your Android phone and install.

## Option 2: Build APK Free in Cloud (No Android Studio Needed)
1. Create a new GitHub repository and upload all files from this ZIP.
2. Open the **Actions** tab on GitHub and run **Build Android APK** (or push to `main`).
3. Download the generated **FlashWake-debug-apk** zip and install `app-debug.apk` on your Android phone.
