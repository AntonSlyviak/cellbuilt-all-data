# Cellbuilt All Data

A data-dense watch face for the Garmin fēnix 7 Pro (47 mm), made for its reflective MIP screen.

<img src="screenshot.png" alt="Cellbuilt All Data with cyan icons on a fēnix 7 Pro" width="360">

*Simulator screenshot with test data and cyan icons.*

<img src="preview.png" alt="Default colors" width="260">

*Mockup of the default colors with sample data.*

## Install

This face works **only on the fēnix 7 Pro 47 mm** (Solar and Sapphire Solar included). It will not run on other models.

1. Download `CellbuiltAllData.prg` from the [latest release](../../releases/latest).
2. Connect the watch to a computer with its USB cable. If it does not show up, set its USB mode to **MTP**.
3. Copy the file into the `GARMIN/Apps` folder on the watch.
4. Disconnect the cable, hold **UP/MENU**, open **Watch Face** and choose **Cellbuilt All Data**.

On a Mac you need an app that can open MTP devices.

To update, copy the newer file the same way.

## What it shows

- Above the time: battery, temperature, 3-hour pressure change, date, heart rate, Body Battery, stress.
- Middle: time, seconds, number of notifications.
- Below the time: steps, calories, floors, respiration, altitude, sunrise and sunset.
- Bottom: New York time, or another value of your choice.
- Six side arcs: steps, calories, floors, Body Battery, stress and watch battery, each replaceable.

Touch and hold a field or an arc to open its widget. Garmin does not pass short taps to watch faces.

## Settings

Open them on the watch, from the watch face menu:

- text colours: hours, minutes, seconds, date, values;
- **Icons**: one color for all icons, or automatic;
- **Grid**: color of the grid lines, or off;
- **Bottom field**: New York time, next event, resting heart rate, battery days, VO2 max, 5K and 10K prediction, Pulse Ox, solar;
- **Side arcs**: what each arc shows, or off;
- **Arc colors**: one color for all arcs, a color for each, or automatic.

The calorie arc is full at 2500 kcal, because Garmin gives watch faces no calorie goal.

## Privacy

The face reads sensor history, your heart rate profile and the data of the watch's own widgets. It has no internet or location permission, so nothing leaves the watch.

Not affiliated with Garmin.
