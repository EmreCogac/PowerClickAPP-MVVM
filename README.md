# PowerClick (Android app)

An Android app, written in Kotlin with the MVVM pattern, that works as a wireless remote: it sends left and right commands over your local network to the PowerClick desktop app running on a PC, which presses the matching arrow key.

Desktop companion: [fyne-PowerClick](https://github.com/EmreCogac/fyne-PowerClick) (also see [powerclick-WinApp](https://github.com/EmreCogac/powerclick-WinApp)).

## How to use

1. Start the PowerClick desktop app on your PC. It shows the PC's IP address and port (8080 by default) and a QR code.
2. Open this app on your phone, which must be on the same network, and enter or scan the address. The port can be changed (added in Beta 0.2).
3. Use the left and right controls to send key presses to the PC.

## Project layout

Kotlin sources are under `app/src/main/java/com/powerclick/app`, split into `model`, `repository`, `shared_preferences`, `view` and `viewModel` packages, plus `MainActivity.kt`.

## Build

Open the project in Android Studio and run the `app` module, or from the command line:

```bash
./gradlew assembleDebug
```

## Status

Beta (0.2).
