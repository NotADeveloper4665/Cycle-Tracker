# Cycle Tracker

A GPS ride tracker for Android, with e-bike battery reminders, a multi-bike garage and a searchable ride logbook.

## Features

- **Live tracking** that continues with the screen off, with auto-pause and GPS noise filtering
- **E-bike battery prompts**, a low-battery reminder and efficiency tracking
- **Bike garage** with automatic odometers and chain-check reminders
- **Logbook** with route replay, elevation profiles, photos, tags and milestones
- **GPX 1.1 export** with an optional Privacy Zone around your home
- **Imperial and metric** units

## Maps and Layers

The Esri and OpenStreetMap layers need no API key.

| Source | Layers | Tile order |
| --- | --- | --- |
| Esri ArcGIS Online (public REST) | Topographic (default), Imagery, Streets, Terrain, Dark Canvas, Light Canvas | `/{z}/{y}/{x}` |
| OpenStreetMap and cycling | OpenStreetMap, CyclOSM, OpenCycleMap | `/{z}/{x}/{y}` |

- **OpenCycleMap** is optional and uses your own Thunderforest API key, entered in Settings. No key is bundled or hardcoded.
- **Route heatmap:** overlays all saved routes on one map (Dark Canvas by default), with layer switching, total route and distance summary, and clickable photo pins.
- **Navigation:** auto-follow GPS toggle and a quick recenter button.
- **Attribution** for the active layer is shown on the map.

## Live GPS Tracking

A foreground service shows a persistent notification with live distance, moving time and average speed, plus **Pause / Resume** and **Finish** actions.

**Telemetry HUD:** distance, moving time, current, average and max speed, altitude, elevation gain and loss, and grade %.

**Noise and elevation filtering**

- Rejects fixes with accuracy worse than 35 m, and impossible GPS jumps
- Smooths altitude with a 5-sample rolling average and a 2.5 m hysteresis threshold

**Auto-pause** (on by default, can be turned off)

- Pauses moving time after 5 seconds below 1.8 mph (2.9 km/h)
- Resumes above 3.1 mph (5.0 km/h)
- Respects manual pauses

**Battery-saver GPS mode:** for long rides, lowers polling from high accuracy (1.5 s / 2 m) to balanced power (6 s / 10 m) and shows an indicator pill on the map.

## E-Bike Battery

- **Max Battery Time:** the time a full charge lasts, set by slider from 10 minutes to 2 hours (presets: 30m, 60m, 90m, 2h).
- **Start Ride prompt:** asks for remaining charge as a percentage or in bars. Turn it off for non-electric bikes.
- **Bar count:** match your bike's display, from 3 to 10 bars (default 5). Your answer scales the remaining ride time and pre-fills Battery Start % when saving.
- **Low-battery reminder** (on by default): one high-priority notification per ride, 5 minutes before the scaled battery time runs out.
- **Efficiency tracking:** tag rides None, Eco, Tour, Sport or Turbo, record start and end battery %, and view distance per battery percent (mi/% or km/%).

The reminder is based on an estimate of riding time, so check your bike's own battery display.

## Bike Garage and Maintenance

- Add, delete and set a default bike, each with a type and starting odometer
- Saving a ride adds its distance to the selected bike. Changing the bike on a saved ride adjusts both odometers
- Chain-check reminders at a configurable interval (default 500 mi / 800 km), with a progress bar, due alerts in the Garage and Logbook, and a one-tap **Mark Chain Checked** reset
- Bike photos from the camera or gallery, stored in internal app storage

## Ride Logbook

- **Search and filter** by title, notes, ride type, tags or assist mode
- **Lifetime summary:** total rides, distance, moving time, elevation gain, estimated calories and CO₂ saved
- **Ride details:** replay map, stats grid, elevation profile (gain, loss, min, max), notes, editing and deletion with confirmation
- **Tags:** Commute, Trail, Errand, Fitness, Group, Night, Hill Climb
- **Photos:** pinned where they were taken on the live, detail and heatmap maps, with a gallery strip, full-size preview and delete

### Estimates

Calories are estimated from moving time, speed, rider weight (set in Settings) and an e-bike assist reduction factor. CO₂ savings are estimated against a typical passenger car.

### Milestones

| Badge | Goal |
| --- | --- |
| First Roll | First ride |
| 10-Mile Club | 10 miles |
| Quarter Century | 25 miles |
| Century Total | 100 miles |
| Road Warrior | 500 miles |
| Hill Climber | 1,000 ft |
| CO₂ Saver | 10 kg |
| On a Roll | 5 or more rides |

Your longest ride also gets a **PR** badge.

## Export and Privacy

Share any ride as a GPX 1.1 file with elevation and timestamps.

Turn on **Privacy Zone** in Settings to trim start and end points within 200 m, 500 m or 1000 m of your saved home location **before exporting**.

## Data and Updates

Rides, GPS tracks, photos and bikes are stored in a Room database. Migrations (v1 → v2 → v3) are non-destructive, with no destructive fallback, so data is preserved across updates.

## Map Credits

Map data and tiles belong to their providers, including Esri, © OpenStreetMap contributors, CyclOSM and Thunderforest.
