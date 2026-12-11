# Moon Night - Galaxy Watch face (Watch Face Format 2)
Needs Galaxy Watch4 or newer with Wear OS 5 (One UI Watch 6) or later. Not for Tizen watches.

## Build
Android Studio: open this folder, let it sync (accept SDK 34), then Build > Build APK.
Or push the folder to a GitHub repository; the workflow builds the APK and attaches it to the run.

## Install
1. Watch: Settings > About watch > Software information > tap "Software version" 5 times.
2. Settings > Developer options > ADB debugging and Wireless debugging on (same Wi-Fi as the PC).
3. PC: `adb pair IP:PAIRPORT` (enter code), `adb connect IP:PORT`,
   `adb install watchface/build/outputs/apk/debug/watchface-debug.apk`
4. Long-press the current watch face and pick "Moon Night".

## Weather and location
Watch Face Format cannot read GPS itself. Weather comes from the system for the device location:
enable location on phone and watch and set up the Weather app.

## Limits
- Customise: long-press the face > Customise (colour, hands, numbers, second hand, info texts).
- Customise > Mondphase / Wolken: 'Automatisch' follows real phase and weather; the other entries force a fixed phase or cloud type (self-test).
- Outer ring: battery (left), steps towards the daily goal (right). Night temperature = forecast daily low.
- No moonrise/moonset: "visible" means phase plus cloud cover, not whether the moon is above the horizon.
- Moon is drawn as seen from the northern hemisphere, without sky tilt.
- Full moon countdown table runs for about 10 years from late 2026.
