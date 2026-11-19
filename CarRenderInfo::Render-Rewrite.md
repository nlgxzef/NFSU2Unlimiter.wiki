# CarRenderInfo::Render Rewrite

NFSU2 Unlimiter can replace the two functions the game uses to draw every car with its own versions:

- **`CarRenderInfo::Render`** draws cars up close: the player car, opponents, traffic and garage cars, and cars in reflections.
- **`CarRenderInfo::RenderFast`** draws distant cars in game.

The rewrite should work exactly as the original functions do, including all the changes done by Unlimiter before.  
On top of that, it fixes several bugs in the original game. Each fix can be turned on or off separately.

The rewrite is **disabled** by default.

## Turning it on

In `NFSU2UnlimiterSettings.ini`:

```ini
[Misc]
CarRenderInfoRenderRewrite = 1      // Use the rewritten CarRenderInfo::Render and RenderFast. You can configure them in the [CarRenderInfoRenderRewrite] section below. (0 = False (Default), 1 = True)
```

The setting is read when the game starts, so change it while the game is closed or restart the game for it to take effect.

## Options

These go in their own section and only have an effect while `CarRenderInfoRenderRewrite` is enabled. All of them are enabled (`1`)
by default. Set an option to `0` to get the game's original behaviour back for that one thing.

```ini
[CarRenderInfoRenderRewrite]
FullWheelCamber = 1
PushDownFromCamber = 1
BrakeCamberOnCopy = 1
WheelPivotUsesFallbackWidth = 1
StockMirrorsPerDoor = 1
NoDamagedPartAlloc = 1
NoEdgeOnTireLOD = 1
RenderAllModelsOnFast = 1
```

| Option | What it does | The original game |
|---|---|---|
| `FullWheelCamber` | Camber (the wheel tilt from the suspension tuning) is applied to all four wheels. It's applied at every level of detail, and also on distant cars. | Only the front wheels have camber, only on the two closest levels of detail (A & B). |
| `PushDownFromCamber` | Cambered wheels are lowered by an amount based on the camber, so they keep touching the road. | The amount is multiplied by a tuning value that is always 0, so the wheels are never lowered. |
| `BrakeCamberOnCopy` | The brakes are tilted using a copy of their position. | The game tilts the brake positions it's given, changing them for everyone else who uses them afterwards. |
| `WheelPivotUsesFallbackWidth` | A car without a wheel width set uses the standard wheel width for its wheel pivot too. | The car falls back to the standard width for drawing, but its pivot is calculated from a width of 0. |
| `StockMirrorsPerDoor` | Each stock mirror moves with its own door when the doors open. | Both stock mirrors only follow the doors while the left door is animating. |
| `NoDamagedPartAlloc` | Damaged parts that aren't drawn don't use any memory. | Some memory is reserved for each damaged part every frame, even though the part is never drawn. |
| `NoEdgeOnTireLOD` | Rear tires always use the right level of detail. | A rear tire seen from the side, edge-on, switches to a lower-detail model even up close. |
| `RenderAllModelsOnFast` | Distant cars draw both models of each part. | Distant cars only draw the first model of each part, so parts made of two models are missing pieces. |

## Fixes that are always on

With the rewrite on, these game bugs are always fixed. None of them has an option.

- **Rear rims get the rim paint.** The game painted the front rim twice and left the rear rims unpainted.
- **The cabin neon pulses on its own.** With `CabinNeonFix = 1`, it doesn't need an engine neon on the car any more.
- **Missing pieces don't crash the game.** It checks for missing things the game assumed were always there: no car,
  no front brake part, no trunk audio part, or no memory left for the frame.
- **Distant cars use the wide body wheel positions.** The game always placed their wheels as if there were no wide body kit.
- **Distant cars show carbon fibre parts as carbon fibre.** The game painted every distant part with the car's paint.
- **Spinners are drawn per axle.** A spinner on the rear rims alone is drawn. The game only drew spinners when the front rims had one.

## Differences from the game you might notice

Even with every option set to `0`, the rewrite differs from the original game in a few small ways:

- **Tire masks aren't drawn.** Unlimiter already turns them off without the rewrite.
- **The trunk audio always shows the real components.** Unlimiter already does this without the rewrite; the game shows a placeholder in game.
- **The projected car shadow is calculated with the correct values.** The original reads a value it never set.
- **Distant cars still don't draw spinners**, the same as the game.

## Compatibility with other Unlimiter features

The rewrite already includes all of Unlimiter's changes to these two functions, so these features work the same with it
on or off. They keep their own settings:

- `CabinNeonFix`, `CFDoorsFix` (carbon fibre doors) and `SeparateRims`;
- texture replacement, and `DisableTextureReplacement` / `DisableMaterialBasedReplacement`;
- extra attachments, opening parts and part animations;
- spoilers and license plates linked to the trunk;
- engines shown through hoods;
- the trunk audio and engine bay lighting.

Turning the rewrite off goes back to the game's functions with those same changes.

## Troubleshooting

- **Something looks wrong with the rewrite on:** set the option you suspect to `0`. If it's still wrong, set
  `CarRenderInfoRenderRewrite = 0` and compare with the game's own drawing.
- **Wheels sit too low or too high with camber:** set `PushDownFromCamber = 0`.
- **Rear wheels shouldn't have camber:** set `FullWheelCamber = 0`.
