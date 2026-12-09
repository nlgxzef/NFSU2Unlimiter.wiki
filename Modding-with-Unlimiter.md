In this section, you will find some key points to build mods which utilize Unlimiter's features.

# Configuration
Car-specific configuration is done through **CARNAME**.ini and **_General**.ini in the `UnlimiterData` folder.
> * **_General**.ini contains the default values and used for cars without any configuration.
> * **CARNAME**.ini is specific to the car that shares its name with.
> * To start, just copy **_General**.ini as **CARNAME**.ini and modify the options as you want.
> * Or you can start with an empty file and add the sections and options you need manually.

Some options worth knowing about:
> * **ForceLODA** (`[Main]`): the car always renders its LOD A parts (body and tires) at any distance, including reflections. Enable it if your car doesn't have LOD parts.
> * **Enabled** (`[PartLink]`): turns on [Part Linking](https://github.com/nlgxzef/NFSU2Unlimiter/wiki/Part-Linking) for the car.

Position markers (for license plates, exhaust tips and more) can also be added to a car's models without editing `GEOMETRY.BIN`, through `CARS\CARNAME\MARKERS.ini`. See [Position Markers](https://github.com/nlgxzef/NFSU2Unlimiter/wiki/Position-Markers).

***

# Part Attributes
NFSU2 Unlimiter adds a bunch of part attributes (vanilla and custom) to allow more customization for your cars. Modders can add attributes to their parts via [Binarius](https://www.github.com/nlgxzef/Binarius)' Modder Mode.

> Attributes marked with a **+** are custom and should get added by using **Add Custom Attribute** feature of Binarius. The others can be added with **Add Attribute**.  
> For custom attributes, **the type matters**: Binarius only saves the field that matches the type, so use the type listed here.

More attributes are documented on their own pages:
> * [Part Linking](https://github.com/nlgxzef/NFSU2Unlimiter/wiki/Part-Linking): `SWAPSLOT_{SLOT}`, `SWAPSLOT_FILTER`, `HIDESLOT_{SLOT}`, `HIDE_MENU`.
> * Part Animations: `ANIM_HOOD`, `ANIM_TRUNK`, `ANIM_LEFT_DOOR`, `ANIM_RIGHT_DOOR` (and their `2` versions), `ANIM_LOCATION` and `ANIM_LOCATION2`.

## Attributes you can add to the majority of car parts

| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `TEXTUREHASH` |  | Key | Sets a custom menu icon for the part. Allows texture names. | `VISUAL_PART_NLGXZEF` |
| `COST` | + | Integer | Sets the cost of the part for career mode. | 1337 |
| `REP` | + | Integer | Sets the rep (visual rating) of the part for career mode. | 727 |
| `MAINOVERRIDE_{SLOT}` | + | Key | While this part is installed, {`SLOT}` uses this part collection instead of its own. | `SPOILER_HATCH` |
| `STOCKOVERRIDE_{SLOT}` | + | Key | While this part is installed, {`SLOT}` uses this part collection for its stock parts instead of its own. | `SPOILER_HATCH` |
| `CARBONFIBRE_BODY` | + | Boolean | The part turns carbon fibre with the carbon body kit. | True |
| `CARBONFIBRE_HOOD` | + | Boolean | The part turns carbon fibre with a carbon fibre hood. | True |
| `CARBONFIBRE_TRUNK` | + | Boolean | The part turns carbon fibre with the carbon trunk. | True |
| `CARBONFIBRE_DOORS` | + | Boolean | The part turns carbon fibre with the carbon doors. | True |

> You need to add these attributes to the very first part if you want to use them with paired parts.  
> {`SLOT}` is part of the attribute's **name**, as in `MAINOVERRIDE_SPOILER`. Use the game's slot names, listed on the [Part Linking](https://github.com/nlgxzef/NFSU2Unlimiter/wiki/Part-Linking#slot-names) page.

***

## Paintable parts
`UNPAINTABLE` decides whether a part gets a paint option. Its default depends on the part:

| Part | Paintable when |
|---|---|
| `ENGINE`, `TRUNK_AUDIO` | Upgrade level 3 is always paintable. Set `UNPAINTABLE` to False to make levels 0-2 paintable too. |
| `SPOILER`, `ROOF`, `WING_MIRROR` | The part has an upgrade level above 0, isn't `CARBONFIBRE` and doesn't have `UNPAINTABLE` set to True. |
| `FRONT_WHEEL`, `REAR_WHEEL`, `FRONT_BRAKE`, `REAR_BRAKE`, `EXHAUST` | The part has an upgrade level above 0 and doesn't have `UNPAINTABLE` set to True. |
| `FRONT_BUMPER`, `REAR_BUMPER`, `SKIRT`, `WIDE_BODY` | The part isn't `CARBONFIBRE` and doesn't have `UNPAINTABLE` set to True. |
| `HOOD`, `TRUNK`, `FENDER`, `QUARTER`, `DAMAGE_*` | These are painted with the body. `UNPAINTABLE` or `CARBONFIBRE` only removes the paintable icon in the details pane. |
| Tire texture (`LEFT_SIDE_MIRROR`) | Only when `UNPAINTABLE` is set to False. |

| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `UNPAINTABLE` |  | Boolean | Sets if the part is paintable. See the table above for what happens when it isn't added. | False |

***

## Attributes you can add to specific car parts

### Body Kits (`BODY` & `WIDE_BODY`)
These attributes are useful if you want to use different values per body kit instead of the fixed values in CarTypeInfo. Except for `DOORLINE` and `DOORLINE_MASK`, they're only read from **`WIDE_BODY`** parts, and only while the wide body is installed.
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `FRONT_TIRE_OFFSET` | + | Floating | Adds offset (like spacers) to the front wheels. [meters] | 0.025 |
| `REAR_TIRE_OFFSET` | + | Floating | Adds offset (like spacers) to the rear wheels. [meters] | 0.05 |
| `FRONT_TIRE_WIDTH` | + | Floating | Replaces the front tire width. [meters] | 0.245 |
| `REAR_TIRE_WIDTH` | + | Floating | Replaces the rear tire width. [meters] | 0.275 |
| `FRONT_TIRE_RADIUS` | + | Floating | Replaces the front tire radius used by physics. [meters] | 0.32 |
| `REAR_TIRE_RADIUS` | + | Floating | Replaces the rear tire radius used by physics. [meters] | 0.33 |
| `CAMBER` | + | Floating | Adds camber on top of the car's CamberStock / CamberKit / CamberCoilOver values in its .ini. | 1.5 |
| `KITNUMBER` |  | Integer | Sets the kit number used to find this wide body's door and quarter decal parts (`CARNAME_WIDE<n>_DECAL_...`). If not set, the number from the part's upgrade group is used. | 3 |
| `DOORLINE` | + | Key | Replaces doorline texture to get used with this body kit. | `CARNAME_DOORLINE_CUSTOM_WIDEBODY` |
| `DOORLINE_MASK` | + | Key | Replaces doorline mask texture to get used with this body kit. | `CARNAME_DOORLINE_CUSTOM_WIDEBODY_MASK` |
> * `DOORLINE` and `DOORLINE_MASK` are checked in this order: `WIDE_BODY`, `FRONT_BUMPER`, `REAR_BUMPER`, `SKIRT`, `BODY`. The first part with an upgrade level wins. `BODY` is also read at upgrade level 0, as the stock fallback.
> * If none of them sets it, `CARNAME_DOORLINE_WIDEBODY`, `CARNAME_DOORLINE_KIT` or `CARNAME_DOORLINE` is used (plus _MASK for the mask).

***

### Bumpers and Skirts (`FRONT_BUMPER`, `REAR_BUMPER` & `SKIRT`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `DOORLINE` | + | Key | Replaces doorline texture to get used with this body kit. Requires the part to have an upgrade level. | `CARNAME_DOORLINE_CUSTOM_KIT` |
| `DOORLINE_MASK` | + | Key | Replaces doorline mask texture to get used with this body kit. Requires the part to have an upgrade level. | `CARNAME_DOORLINE_CUSTOM_KIT_MASK` |
> A wide body with its own `DOORLINE` wins over these. See the order above.

***

### Front Fender Flares (`FENDER`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `FRONT_TIRE_OFFSET` | + | Floating | Adds offset (like spacers) to the front wheels. [meters] | 0.025 |

### Rear Quarter Panels (`QUARTER`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `REAR_TIRE_OFFSET` | + | Floating | Adds offset (like spacers) to the rear wheels. [meters] | 0.05 |
> * Only used while the part is visible. With a wide body installed, they're added on top of the wide body's offsets if **AccumulateTireOffsets** is enabled in **NFSU2UnlimiterSettings.ini** (default). Otherwise they're only used without a wide body.
> * Fenders and quarters turn carbon fibre with the carbon body kit, like the bumpers. Use the `CARBONFIBRE_*` attributes to make them follow something else.

***

### Interior (`BASE`)
Interior parts can replace the `CARNAME_INTERIOR` texture with anything else. 
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `TEXTURE_NAME` |  | Key | Sets the texture to replace the one used for the interior. | `CARNAME_STYLE03_INTERIOR` |

***

### Hood (`HOOD`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `HOODUNDER` |  | Key | Sets the `HOOD_UNDER` part installed with this hood. If not set, the first `HOOD_UNDER` part is used. Ignored if `HOOD_UNDER` is used as an attachment slot. | `CARNAME_STYLE03_HOOD_UNDER` |
| `SHOWENGINE` | + | Boolean | Shows the engine (with its neon and lighting) through this hood, even while it's closed. | True |

***

### Trunk (`TRUNK`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `TRUNKUNDER` | + | Key | Sets the `TRUNK_UNDER` part installed with this trunk. If not set, the first `TRUNK_UNDER` part is used. Ignored if `TRUNK_UNDER` is used as an attachment slot. | `CARNAME_STYLE02_TRUNK_UNDER` |
| `SHOWTRUNK` | + | Boolean | Shows the trunk audio (with its neon and lighting) through this trunk, even while it's closed. | True |

***

### Engine (`ENGINE`) & Trunk Audio (`TRUNK_AUDIO`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `UNPAINTABLE` |  | Boolean | Set to False to make upgrade levels 0-2 paintable. Level 3 is always paintable. | False |
| `NEON` | + | Boolean | Set to True to allow neon on upgrade levels 0-2. Level 3 always allows it. | True |

***

### Attachments (`DAMAGE_FRONT`, `DAMAGE_LEFT`, `DAMAGE_RIGHT`, `DAMAGE_REAR`, `DAMAGE_TOP`)
Since Unlimiter v4, attachments can be used to replace textures using the general texture replacement table of a car (utilized by most of the parts). 
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `TEXTURE_NAME_OLD` | + | Key | Sets a texture to get replaced when this part is installed. Only works for the first 5 attachment slots (`DAMAGE_FRONT`, `DAMAGE_LEFT`, `DAMAGE_RIGHT`, `DAMAGE_REAR`, `DAMAGE_TOP`). | `CARNAME_MISC` |
| `TEXTURE_NAME` |  | Key | Sets the texture to replace the one specified with `TEXTURE_NAME_OLD`.  | `CARNAME_STYLE03_MISC` |

***

### Taillights (`BRAKELIGHT`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `RED` |  | Integer | Sets the red amount of the flare color for `LEFT_BRAKELIGHT` position marker. [0-255] | 65 |
| `GREEN` |  | Integer | Sets the green amount of the flare color for `LEFT_BRAKELIGHT` position marker. [0-255] | 120 |
| `BLUE` |  | Integer | Sets the blue amount of the flare color for `LEFT_BRAKELIGHT` position marker. [0-255] | 84 |
| `DISPRED` |  | Integer | Sets the red amount of the flare color for `CENTRE_BRAKELIGHT` position marker. [0-255] | 65 |
| `DISPGREEN` |  | Integer | Sets the green amount of the flare color for `CENTRE_BRAKELIGHT` position marker. [0-255] | 120 |
| `DISPBLUE` |  | Integer | Sets the blue amount of the flare color for `CENTRE_BRAKELIGHT` position marker. [0-255] | 84 |
| `RED2` |  | Integer | Sets the red amount of the flare color for `RIGHT_BRAKELIGHT` position marker. [0-255] | 65 |
| `GREEN2` |  | Integer | Sets the green amount of the flare color for `RIGHT_BRAKELIGHT` position marker. [0-255] | 120 |
| `BLUE2` |  | Integer | Sets the blue amount of the flare color for `RIGHT_BRAKELIGHT` position marker. [0-255] | 84 |
| `REDR` | + | Integer | Sets the red amount of the flare color for `LEFT_REVERSE` position marker. [0-255] | 10 |
| `GREENR` | + | Integer | Sets the green amount of the flare color for `LEFT_REVERSE` position marker. [0-255] | 120 |
| `BLUER` | + | Integer | Sets the blue amount of the flare color for `LEFT_REVERSE` position marker. [0-255] | 180 |
| `REDR2` | + | Integer | Sets the red amount of the flare color for `RIGHT_REVERSE` position marker. [0-255] | 10 |
| `GREENR2` | + | Integer | Sets the green amount of the flare color for `RIGHT_REVERSE` position marker. [0-255] | 120 |
| `BLUER2` | + | Integer | Sets the blue amount of the flare color for `RIGHT_REVERSE` position marker. [0-255] | 180 |
| `TEXTURE_NAME` |  | Key | Sets the texture used for this style of taillights. `CARNAME` prefix is required while state (`ON`/`OFF`/`ONF`/`DAMAGE0`) and `GLASS` suffixes aren't. This texture is mapped to any part via `BRAKELIGHT_LEFT` and `BRAKELIGHT_RIGHT` dynamic texture names while converting the car to allow switching between states. If not set, `CARNAME_KIT00_BRAKELIGHT` is used. | `CARNAME_STYLE02_BRAKELIGHT` |
| `TEXTURE_NAME_REVERSE` | + | Key | Sets the texture used by reverse lights. If not enabled in car's config file (`[Textures] Reverse`), the game will keep using the brakelight texture and dynamic switching will not work. If not set, the game will use the default name (`CARNAME_REVERSE_ON`/`OFF`/`DAMAGE0`). This texture is mapped to any part via `REVERSE_LEFT` and `REVERSE_RIGHT` dynamic texture names while converting the car to allow switching between states. | `CARNAME_STYLE02_REVERSE` |
| `TEXTURE_NAME_CENTRE` | + | Key | Sets the texture used by centre brakelight. Only used if enabled in car's config file (`[Textures] CentreBrake`). If not enabled or not set, the game will use the default name (`CARNAME_CENTRE_BRAKELIGHT_ON`/`OFF`/`DAMAGE0`). This texture is mapped to any part via `BRAKELIGHT_CENTRE` dynamic texture name while converting the car to allow switching between states. | `CARNAME_STYLE02_CENTRE_BRAKELIGHT` |
> If the centre (`DISP...`) or right (`...2`) colors are all 0 or not added, the left color is used for them. The same goes for the right reverse color (`...R2`), which falls back to the left reverse color.

***

### Headlights (`HEADLIGHT`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `RED` |  | Integer | Sets the red amount of the flare color for `LEFT_HEADLIGHT` position marker. [0-255] | 180 |
| `GREEN` |  | Integer | Sets the green amount of the flare color for `LEFT_HEADLIGHT` position marker. [0-255] | 60 |
| `BLUE` |  | Integer | Sets the blue amount of the flare color for `LEFT_HEADLIGHT` position marker. [0-255] | 40 |
| `DISPRED` |  | Integer | Sets the red amount of the flare color for `CENTRE_HEADLIGHT` position marker. [0-255] | 90 |
| `DISPGREEN` |  | Integer | Sets the green amount of the flare color for `CENTRE_HEADLIGHT` position marker. [0-255] | 30 |
| `DISPBLUE` |  | Integer | Sets the blue amount of the flare color for `CENTRE_HEADLIGHT` position marker. [0-255] | 20 |
| `RED2` |  | Integer | Sets the red amount of the flare color for `RIGHT_HEADLIGHT` position marker. [0-255] | 180 |
| `GREEN2` |  | Integer | Sets the green amount of the flare color for `RIGHT_HEADLIGHT` position marker. [0-255] | 60 |
| `BLUE2` |  | Integer | Sets the blue amount of the flare color for `RIGHT_HEADLIGHT` position marker. [0-255] | 40 |
| `TEXTURE_NAME` |  | Key | Sets the texture used for this style of headlights. `CARNAME` prefix is required while state (`ON`/`OFF`/`DAMAGE0`) and `GLASS` suffixes aren't. This texture is mapped to any part via `HEADLIGHT_LEFT` and `HEADLIGHT_RIGHT` dynamic texture names. If not set, `CARNAME_KIT00_HEADLIGHT` is used. | `CARNAME_STYLE02_HEADLIGHT` |
| `US_PARKING_LIGHTS` | + | Boolean | Forces front signals (`FRONT_LEFT_SIGNAL`, `FRONT_RIGHT_SIGNAL`) on with headlights. | True |
> * If the centre (`DISP...`) or right (`...2`) colors are all 0 or not added, the left color is used for them.
> * The installed headlight bulb (`HEADLIGHT_BULB`) part's `RED`, `GREEN` and `BLUE` override these colors.

***

### Neon (`NEON`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `LED` | + | Boolean | Hides tubes rendered via position markers. Also hides the part from Engine, Trunk and Cabin Neon categories. | True |
| `TEXTURE_NAME` |  | Key | Sets a custom neon texture to use. If not set, `CARNAME_NEON` is used. | `CARSHADOW_NEON_LED` |

***

### Rims (`FRONT_WHEEL`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `LANGUAGEHASH` |  | Key | Sets the name of the rim. If not set, the debug name will get used. | `PN_RIM_OEM_STEELIE` |
> `SPINNEROFFSET` is also read from the rear rim (`REAR_WHEEL`) for the rear wheels.

***

### Vinyls (`VINYL_LAYER0` - `VINYL_LAYER3`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `COLOR0LANGUAGEHASH` |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | `VINYL_COLOR_FILL` |
| `COLOR1LANGUAGEHASH` |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | `VINYL_COLOR_OUTLINE` |
| `COLOR2LANGUAGEHASH` |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | `VINYL_COLOR_DETAILS` |
| `COLOR3LANGUAGEHASH` |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | `VINYL_COLOR_EXTRA` |
| `REMAP` |  | Boolean | After installing this vinyl, the game goes straight to its color screen. | True |

***

### Decals (`DECAL_FRONT_WINDOW_WIDE_MEDIUM`, `DECAL_REAR_WINDOW_WIDE_MEDIUM`, `DECAL_LEFT_DOOR_RECT_MEDIUM`, `DECAL_RIGHT_DOOR_RECT_MEDIUM`, `DECAL_LEFT_QUARTER_RECT_MEDIUM`, `DECAL_RIGHT_QUARTER_RECT_MEDIUM`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `NUM_DECALS` |  | Integer | Declares number of slots to install decals onto this decal dummy part. The stock parts use 1 for windows, 1 or 2 (according to layout) for quarter panels and 6 for doors. **Custom layout parts must set it:** if not added, it counts as 0 and no decals can be installed. | 4 |

***

### Exhaust Flame (`MISC`)
It uses `VINYL_PAINT` part group by default so you have the same options as the vinyl colors.  
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `RED` |  | Integer | Sets the red amount of the flame color. [0-255] | 180 |
| `GREEN` |  | Integer | Sets the green amount of the flame color. [0-255] | 60 |
| `BLUE` |  | Integer | Sets the blue amount of the flame color. [0-255] | 40 |
> * The very first part (`VINYL_L1_COLOR01`) in the list is considered stock as it is too dark to provide a custom color.  
> * It also customizes Nitrous Gauge color on HUD if the **NOSGaugeColorFromExhaustFlame** option is enabled in **NFSU2UnlimiterSettings.ini**.  
> * Uses its own AcidEmitter called XES_NOS_FlameA_UL with group `CARFX_NITRO_UL` and texture `SFX_FIREB_UL`.

***

### Tire Smoke (`WHEEL_MANUFACTURER`)
It uses `VINYL_PAINT` part group by default so you have the same options as the vinyl colors.  
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `RED` |  | Integer | Sets the red amount of the smoke color. [0-255] | 180 |
| `GREEN` |  | Integer | Sets the green amount of the smoke color. [0-255] | 60 |
| `BLUE` |  | Integer | Sets the blue amount of the smoke color. [0-255] | 40 |
> * The very first part (`VINYL_L1_COLOR01`) in the list is considered stock as it is too dark to provide a custom color.  

***

### Custom HUD (`CUSTOM_HUD`)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `HUDINDEX` |  | Integer | Sets the HUD layout. | 2 |
| `TEXTURE_NAME` |  | Key | Sets the prefix of the HUD textures, without the trailing underscore. The tachometer textures use it too. If not set, `3RDPERSON` is used. | `MYHUD` |
| `LANGUAGEHASH` |  | Key | Sets the name of the HUD in the menu. | `HUD_NAME_MYHUD` |
> The HUD color parts (`HUD_BACKING_COLOUR`, `HUD_NEEDLE_COLOUR` and `HUD_CHARACTER_COLOUR`) use `RED`, `GREEN` and `BLUE` for their colors.

***

### License Plate (`LICENSE_PLATE`)
Since v4.0.0.800, License Plates have given their own texture replacement table. These set of attributes let you customize them further.  
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| `TEXTURE_NAME` |  | Key | Sets a custom main/background texture to use. If not set, `LICENSE_PLATE` or the texture assigned to the model itself is used as default. | `LICENSE_PLATE_CUSTOM` |
| `TEXTURE_NAME_FRAME` | + | Key | Sets a custom frame texture to use. If not set, `LICENSE_PLATE_FRAME` or the texture assigned to the model itself is used as default. | `LICENSE_PLATE_FRAME` |
| `TEXTURE_NAME_STICKERS` | + | Key | Sets a custom stickers texture to use. If not set, `LICENSE_PLATE_STICKERS` or the texture assigned to the model itself is used as default. | `LICENSE_PLATE_STICKERS` |
| `TEXTURE_NAME_CHAR_PREFIX` | + | Key | Sets a custom prefix for the character textures to use. If not set, `LP_CHAR` is used as default. | `LP_CHAR` |
| `MORPHTARGET_NUM` |  | Integer | Declares number of customizable aspect of this license plate. First 2 is used for frame and stickers and the rest is used for characters. If not added, the plate's text can't be customized. | 9 |
> This texture replacement table adds 12 dynamic texture names to assign while compiling a geometry for your license plate part(s):
> * `LICENSE_PLATE`
> * `LICENSE_PLATE_FRAME`
> * `LICENSE_PLATE_STICKERS`
> * `LICENSE_PLATE_DIGIT1`-`9` (Gets replaced with `<TEXTURE_NAME_CHAR_PREFIX>_x` / `<TEXTURE_NAME_CHAR_PREFIX>_DASH` by the first few characters in the driver/profile name. The name gets centered if it's shorter than the number of allowed characters. For example: A part with `MORPHTARGET_NUM` set to 11 will show `TEST` as `..TEST...`)
