# Part Linking

Part Linking lets an installed part control other parts on the same car. A part can:

- **choose which parts may go in another slot** (for example, a Silvia front bumper on a 240SX that only fits the
  Silvia hood and headlights);
- **remove another part slot** while it's installed (for example, a front bumper with its own headlights takes the
  headlight slot away);
- **stay out of the menus**, so it only arrives because another part brought it in.

Everything is set up as custom attributes on the parts themselves, added with Binarius' **Add Custom Attribute**
feature. Each car opts in with one setting in its Unlimiter data file. There's nothing else to configure.

The game already does this for one case: a wide body kit removes the front bumper, skirts and fenders and fits its own
doors. Part Linking lets any part do the same.

## Turning it on for a car

Part Linking is off by default. Turn it on per car in that car's `.ini` in `UnlimiterData`, or for every car in
`UnlimiterData\_General.ini` (not recommended) :

```ini
[PartLink]
Enabled = 1                                 // Enables the part linking feature for this car. (0 = False (Default), 1 = True)
```

While it's off, Part Linking attributes on that car are completely ignored.

## Attributes

Attributes marked with **+** are custom, so add them with Binarius' **Add Custom Attribute** feature.  
**The attribute type matters:** Binarius only saves the field that matches the type. A Key attribute keeps its key value, while a
Boolean attribute ignores it.

| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| SWAPSLOT_{SLOT} | + | Key | Goes on the part that chooses. While it's installed, {SLOT} may only hold parts with a matching SWAPSLOT_FILTER. | S15 |
| SWAPSLOT_FILTER & SWAPSLOT_FILTER_x (x = 0-9) | + | Key | Goes on the parts that can be chosen. The filter this part answers to. A part matches if any of its filters match. | S15 |
| HIDESLOT_{SLOT} | + | Boolean | While this part is installed, {SLOT} is emptied and hidden, and its category disappears from the body shop. | True |
| HIDE_MENU & HIDEMENU | + | Boolean | The part is never listed in the menus. Only a SWAPSLOT_{SLOT} can install it. | True |

> {SLOT} is part of the attribute's **name**, as in SWAPSLOT_HOOD or HIDESLOT_HEADLIGHT.

## Slot names

Use the game's own slot names (CarSlotID), listed below. **They don't always match the part group names Binarius shows as they come from a different list.**

| | | | |
|---|---|---|---|
| `BASE` | `FRONT_BUMPER` | `REAR_BUMPER` | `LEFT_SIDE_MIRROR` |
| `RIGHT_SIDE_MIRROR` | `BODY` | `WIDE_BODY` | `ROOF` |
| `TOP` | `HOOD` | `TRUNK` | `SKIRT` |
| `SPOILER` | `ENGINE` | `HEADLIGHT` | `BRAKELIGHT` |
| `EXHAUST` | `DOOR_LEFT` | `DOOR_RIGHT` | `DOOR_PANEL_LEFT` |
| `DOOR_PANEL_RIGHT` | `DOOR_SILL_LEFT` | `DOOR_SILL_RIGHT` | `FENDER` |
| `QUARTER` | `HOOD_UNDER` | `TRUNK_UNDER` | `FRONT_BRAKE` |
| `REAR_BRAKE` | `FRONT_WHEEL` | `REAR_WHEEL` | `SPINNER` |
| `WING_MIRROR` | `LICENSE_PLATE` | `TRUNK_AUDIO` | `TRUNK_AUDIO_COMP_0` … `TRUNK_AUDIO_COMP_11` |
| `DAMAGE_FRONT` | `DAMAGE_REAR` | `DAMAGE_LEFT` | `DAMAGE_RIGHT` |
| `DAMAGE_TOP` | `DECAL_HOOD` | `DECAL_FRONT_WINDOW` | `DECAL_REAR_WINDOW` |
| `DECAL_LEFT_DOOR` | `DECAL_RIGHT_DOOR` | `DECAL_LEFT_QUARTER` | `DECAL_RIGHT_QUARTER` |
| `WIDEBODY_DECAL_LEFT_DOOR` | `WIDEBODY_DECAL_RIGHT_DOOR` | `WIDEBODY_DECAL_LEFT_QUARTER` | `WIDEBODY_DECAL_RIGHT_QUARTER` |

> - Only parts installed in these slots can have models.  
> - A part can't link to its own slot.

## How it behaves

### Choosing parts for a slot (SWAPSLOT_{SLOT} and SWAPSLOT_FILTER)

While a part with `SWAPSLOT_{SLOT} = <key>` is installed:

- the body shop only lists parts for {SLOT} that have a SWAPSLOT_FILTER (or SWAPSLOT_FILTER_0–9) equal to `<key>`;
- if the part already in {SLOT} doesn't match, it's replaced by the **first** matching part for that car.

**When no installed part chooses for a slot, the rule reverses.** Only parts **without** any SWAPSLOT_FILTER are listed,
and a filtered part left in the slot is replaced by the first unfiltered one. So parts made for a link only appear
while that link is active, and they come off again when it isn't.

Things to watch for:

> - Once any link has chosen for or removed a slot on a car, that slot is kept filled and visible with the first part that fits. If no part for that car fits, the slot is left empty.  
> - If two installed parts set SWAPSLOT_{SLOT} for the same slot, the one in the higher-numbered slot (in the list above) wins.

### Removing a slot (HIDESLOT_{SLOT})

While the part is installed:

- the target slot is emptied and becomes invisible;
- its category disappears from the body shop. The Carbon Fibre category disappears only when all of its slots (hood,
  spoiler, roof, wing mirrors and doors) are hidden.

Some parts come off together, because the game treats them as one piece unless they are used as extra attachment (6-11) slots.

| Removing | Also removes |
|---|---|
| `HOOD` | `HOOD_UNDER`, `DECAL_HOOD`_+_ |
| `TRUNK` | `TRUNK_UNDER` |
| `DOOR_LEFT` | `DOOR_PANEL_LEFT`, `DOOR_SILL_LEFT` |
| `DOOR_RIGHT` | `DOOR_PANEL_RIGHT`, `DOOR_SILL_RIGHT` |
> + = DECAL_HOOD cannot be used as an extra attachment slot as it's already used by the game to show hood decals.

The exception is a slot that another part is choosing with SWAPSLOT_{SLOT}: that slot keeps its part.

**When the removing part comes off, the slot is filled again.** The slot gets the first part that fits:
- normally, the first part without a SWAPSLOT_FILTER;
- if another installed part chooses for that slot, the first part matching its filter.

The slot becomes visible again, and its category comes back to the body shop. For example, swapping back to a normal
bumper puts the first normal headlights back on the car.

### Hiding parts from the menus (HIDE_MENU / HIDEMENU)

A part with either attribute is never listed in a menu. Use it for parts that only make sense in one place, such as the
one hood shaped for a swapped front end. A SWAPSLOT_{SLOT} can still install it. The wide body's own doors already work
like this.

Leave it off when the player should be able to choose between several filtered parts. See the second example below.

### With a wide body kit

A wide body kit hides the front bumper, skirts and fenders but leaves those parts in their slots. A part hidden by the
wide body stops linking until the wide body comes off. Otherwise, for example, a front bumper underneath it would keep
choosing your hood.

### In the menus

In the body shop, a part that links to other parts shows the filter icon in the details pane. This only applies to the
categories that show that icon:
- wide body, bumpers, skirts, fenders and quarters;
- headlights, brakelights, hood, trunk and spoiler.

## Examples

### 240SX with a Silvia S15 front end swap

A Silvia S15 front bumper for the 240SX (S14) brings the S15 hood, headlights and fenders with it. Those parts only
fit this front end, so they're never offered on their own.

| Part | Attribute Name | Custom? | Type | Example |
|---|---|---|---|---|
| S15 front bumper `240SX_KIT01_FRONT_BUMPER_S15` | SWAPSLOT_HOOD | + | Key | S15 |
| S15 front bumper `240SX_KIT01_FRONT_BUMPER_S15` | SWAPSLOT_HEADLIGHT | + | Key | S15 |
| S15 front bumper `240SX_KIT01_FRONT_BUMPER_S15` | SWAPSLOT_FENDER | + | Key | S15 |
| S15 hood `240SX_STYLE01_HOOD_S15` | SWAPSLOT_FILTER | + | Key | S15 |
| S15 hood `240SX_STYLE01_HOOD_S15` | HIDE_MENU | + | Boolean | True |
| S15 headlights `240SX_STYLE01_HEADLIGHT_S15` | SWAPSLOT_FILTER | + | Key | S15 |
| S15 headlights `240SX_STYLE01_HEADLIGHT_S15` | HIDE_MENU | + | Boolean | True |
| S15 fenders `240SX_KIT01_FENDER_S15` | SWAPSLOT_FILTER | + | Key | S15 |
| S15 fenders `240SX_KIT01_FENDER_S15` | HIDE_MENU | + | Boolean | True |

Fitting the S15 front bumper puts the S15 hood, headlights and fenders on the car, and those menus offer nothing else.
Fitting any other front bumper takes them off again and puts back the first normal hood, headlights and fenders.

### Letting the player choose between compatible parts

The same S15 front end, this time with three hoods made for it. They have no HIDE_MENU, so the player can choose
between them.

| Part | Attribute Name | Custom? | Type | Example |
|---|---|---|---|---|
| S15 front bumper `240SX_KIT01_FRONT_BUMPER_S15` | SWAPSLOT_HOOD | + | Key | S15 |
| S15 hood `240SX_STYLE01_HOOD_S15` | SWAPSLOT_FILTER | + | Key | S15 |
| S15 vented hood `240SX_STYLE02_HOOD_S15` | SWAPSLOT_FILTER | + | Key | S15 |
| S15 carbon hood `240SX_STYLE01_HOOD_S15_CF` | SWAPSLOT_FILTER | + | Key | S15 |

Fitting the S15 front bumper installs the first of the three hoods. The Hood menu then lists exactly those three, so
the player can pick any of them. Fitting another front bumper hides them from the menu again and puts back the first
normal hood.

### A front bumper with its own headlights

This bumper is modelled with headlights, so the headlight slot goes away while it's fitted.

| Part | Attribute Name | Custom? | Type | Example |
|---|---|---|---|---|
| Front bumper with headlights `240SX_KIT01_FRONT_BUMPER_RB` | HIDESLOT_HEADLIGHT | + | Boolean | True |

### One part for several links

A hood that fits both the S15 and the S14 Kouki front ends lists both filters:

| Part | Attribute Name | Custom? | Type | Example |
|---|---|---|---|---|
| Aftermarket hood `240SX_STYLE01_HOOD_KOUKI` | SWAPSLOT_FILTER | + | Key | S15 |
| Aftermarket hood `240SX_STYLE01_HOOD_KOUKI` | SWAPSLOT_FILTER_0 | + | Key | S14_KOUKI |

## Troubleshooting

- **Nothing happens:**
  - check if Part Linking is enabled `[PartLink] Enabled = 1` for that car;
  - check the slot name in the attribute against the list above, especially brakes and wheels.
- **A swap doesn't pick the right part:**
  - make sure SWAPSLOT_{SLOT} and SWAPSLOT_FILTER are both Key attributes, not Boolean or Integer;
  - make sure their keys are spelled the same.
- **A normal part disappeared from a menu:** it probably has a SWAPSLOT_FILTER left on it. Parts with a filter only
  show while a link asks for them.
- **A slot is suddenly empty:** one of these is the cause:
  - a HIDESLOT_{SLOT} is active;
  - no part for that car fits the slot, either because a SWAPSLOT_{SLOT} filter matches nothing, or because every part
    there has a SWAPSLOT_FILTER and no link is asking for it.
