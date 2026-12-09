# Position Markers (MARKERS.ini)

Position markers are points stored with a car's models in `GEOMETRY.BIN`. The game uses them to place things on
the car: the rear license plate and exhaust tips are drawn on them, and effects such as exhaust flames start from them.

With Unlimiter, a car can get new markers from a plain text file, `CARS\<CAR>\MARKERS.ini`, without editing
`GEOMETRY.BIN`. The markers are added to the car's models when they load, next to the ones the models already have.
This is handy for cars whose models came without markers, such as the traffic cars, which don't have a license plate
marker in the original game.

## Turning it on

There's nothing to turn on. Unlimiter reads every `MARKERS.ini` it finds in the game's `CARS` folder at startup. It
works whether Unlimiter is installed in `scripts` or in the game folder.

To turn the feature off, set this in `NFSU2UnlimiterSettings.ini`:

```ini
[Debug]
DisableExtraPositionMarkers = 1             // Disables loading position markers from CARS\<CAR>\MARKERS.ini files. (0 = False (Default), 1 = True)
```

## File format

Each section names the model(s) the markers go on, and each line under it is one marker:

```ini
[MODEL_NAME]
MARKER_NAME = x, y, z, rx, ry, rz, iParam0, fParam0, fParam1
```

| Value | Description |
|---|---|
| x, y, z | Position in meters, from the model's origin. X points forward, Y to the left and Z up. |
| rx, ry, rz | Rotation in degrees, around X, Y and Z. Optional, 0 by default. |
| iParam0 | Whole number stored with the marker. Optional, 0 by default. |
| fParam0, fParam1 | Decimal numbers stored with the marker. Optional, 0 by default. |

Only x, y and z are required. To give a later value, write all the ones before it.

### Sections

- **One LOD:** `[TAXI_BODY_A]` adds the markers to that model only.
- **Every LOD:** a model name without its `_A`.. `_E` ending, such as `[TAXI_BODY]`, adds the markers to all of its
  LODs (`TAXI_BODY_A` to `TAXI_BODY_E`).
- **Several models:** separate the names with commas, such as `[TAXI_KIT00_REAR_BUMPER, TAXI_KIT01_REAR_BUMPER]`.
- **Hashes:** a name starting with `0x` is used as the model's hash, such as `[0x1234ABCD]`. It's taken as is, so it
  only matches that one model.

The game reads markers from the **LOD A** models of the installed parts, so the markers that place parts and effects
have to be on the LOD A model.

### Names

Marker names aren't case-sensitive. A name starting with `0x` is used as a hash.

A name can only appear once in a section. To add the same marker more than once, such as two exhaust tips, add `:`
and anything after it. Only the part before `:` is used as the name:

```ini
[350Z_KIT00_REAR_BUMPER]
EXHAUST:1 = -2.10,  0.45, 0.28
EXHAUST:2 = -2.10, -0.45, 0.28
```

### Comments

Anything after `;`, `#` or `//` on a line is ignored.

## Marker names the game uses

| Marker Name | What it does |
|---|---|
| REAR_LICENSE_PLATE, LICENSE_PLATE_REAR | Draws the rear license plate, and places its effects. |
| FRONT_LICENSE_PLATE, LICENSE_PLATE_FRONT | Places the front license plate's effects. |
| EXHAUST, EXHAUST_LEFT, EXHAUST_RIGHT, LEFT_EXHAUST, RIGHT_EXHAUST, CENTRE_EXHAUST | Draws an exhaust tip, and places exhaust effects. |
| LEFT_SIDE_MIRROR, SIDE_MIRROR_LEFT | Places the left side mirror's effects. |
| RIGHT_SIDE_MIRROR, SIDE_MIRROR_RIGHT | Places the right side mirror's effects. |

The game also reads marker names for lights, such as LEFT_HEADLIGHT, RIGHT_BRAKELIGHT and CENTRE_BRAKELIGHT.

## License plates

The license plate hangs down from its marker: the marker is the top edge of the plate, in the middle. The plate is
0.306 m wide and 0.142 m tall.

Use `ry` to stand the plate up and tilt it:

- `ry = -90` stands the plate straight up, facing backward.
- A value above -90 tilts the plate's face up, like a plate on a sloped trunk lid. For example, `ry = -75.4` tilts it
  up by 14.6 degrees.
- A value below -90 tilts the plate's face down.

For example, you can create a `MARKERS.ini` file for Underground 2's default TAXI to add a rear license plate to it.
`CARS\TAXI\MARKERS.ini`:

```ini
[TAXI_BODY]
REAR_LICENSE_PLATE = -2.167, 0.000, 0.640, 0, -75.4, 0
```

## Limits

- A model can have at most 127 markers, counting the ones it already has. Markers past that are skipped.
- Markers are only added, so a marker already in `GEOMETRY.BIN` stays there.
