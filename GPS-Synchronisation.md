# GPS Time & Location Synchronisation

Gordon's Sun Clock can optionally use **GPS** for location and for correcting the time displayed by the app. This is mainly useful on devices without a network connection, or where precise local sunrise and sunset timing is required.

> **Note:** GPS synchronisation is optional. The app works without it.

## GPS location

With **Auto location** enabled, GPS provides the current coordinates used for the astronomical calculations. In Agnihotra mode this gives the app the location needed for precise local sunrise and sunset times.

## GPS time correction

The app does **not** set or alter the Android system clock. When Auto location and Agnihotra mode are enabled, it can use GPS time as an independent reference and correct the **time shown inside Sun Clock** if the device clock is slightly wrong. This is useful for tablets that remain offline for long periods and therefore cannot synchronise their system clock through the network.

The **"+" symbol** next to the Agnihotra times indicates that the last GPS position is less than three minutes old.

## How to enable GPS synchronisation

1. Open **Settings** in Sun Clock.
2. Enable **"Location/Auto-locate"**.
3. Grant location permissions when prompted.
4. Enable **"Modes/Agnihotra (GPS)"**.
5. The app can now use GPS for location and displayed-time correction.

## Privacy & Data

GPS processing for these functions happens on the device. The GPS synchronisation itself does not require location data to be sent to an external service.

[Temporal Hours >](Temporal-Hours)
