[WORK IN PROGRESS. TODO: Check all available attributes for each part, sort them by category and backport whatever is possible from MW ULv4 for parity.]

In this section, you will find some key points to build mods which utilize Unlimiter's features.

# Configuration
Car-specific configuration is done through **CARNAME**.ini and **_General**.ini.
> * **_General**.ini contains the default values and used for cars without any configuration.
> * **CARNAME**.ini is specific to the car that shares its name with.
> * To start, just copy **_General**.ini as **CARNAME**.ini and modify the options as you want.
> * Or you can start with an empty file and add the sections and options you need manually.

***

# Part Attributes
NFSU2 Unlimiter adds a bunch of part attributes (vanilla and custom) to allow more customization for your cars. Modders can add attributes to their parts via [Binarius](https://www.github.com/nlgxzef/Binarius)' Modder Mode.

> Attributes marked with a **+** are custom and should get added by using **Add Custom Attribute** feature of Binarius.

## Attributes you can add to the majority of car parts

| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| TEXTUREHASH |  | Key | Sets a custom menu icon for the part. Allows texture names. | VISUAL_PART_NLGXZEF |
| COST | + | Integer | Sets the cost of the part for career mode. | 1337 |
| REP | + | Integer | Sets the rep (visual rating) of the part for career mode. | 727 |

> You need to add these attributes to the very first part if you want to use them with paired parts. (LEFT_HEADLIGHT, LEFT_BRAKELIGHT, LEFT_SIDE_MIRROR, etc.)

***

## Attributes you can add to specific car parts

### Body Kits (BODY & WIDE_BODY)
These attributes are useful if you want to use different values per body kit instead of the fixed values in CarTypeInfo.  
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| FRONT_TIRE_OFFSET | + | Floating | Adds offset (like spacers) to the front wheels. [meters] | 0.025 |
| REAR_TIRE_OFFSET | + | Floating | Adds offset (like spacers) to the rear wheels. [meters] | 0.05 |
| DOORLINE | + | Key | Replaces doorline texture to get used with this body kit. Requires the part to have an upgrade level. | CARNAME_DOORLINE_CUSTOM_WIDEBODY |
| DOORLINE_MASK | + | Key | Replaces doorline texture to get used with this body kit. Requires the part to have an upgrade level. | CARNAME_DOORLINE_CUSTOM_WIDEBODY_MASK |

***

### Bumpers and Skirts (FRONT/REAR_BUMPER & SKIRT)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| DOORLINE | + | Key | Replaces doorline texture to get used with this body kit. Requires the part to have an upgrade level. | CARNAME_DOORLINE_CUSTOM_KIT |
| DOORLINE_MASK | + | Key | Replaces doorline texture to get used with this body kit. Requires the part to have an upgrade level. | CARNAME_DOORLINE_CUSTOM_KIT_MASK |

***

### Front/Rear Fender Flares / Quarter Panels (FENDER & QUARTER)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| FRONT_TIRE_OFFSET | + | Floating | Adds offset (like spacers) to the front wheels. [meters] | 0.025 |
| REAR_TIRE_OFFSET | + | Floating | Adds offset (like spacers) to the rear wheels. [meters] | 0.05 |

***

### Interior (BASE)
Interior parts can replace the CARNAME_INTERIOR texture with anything else. 
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| TEXTURE_NAME |  | Key | Sets the texture to replace the one used for the interior. Its normal map will also get replaced. | CARNAME_STYLE03_INTERIOR |

***

### Hood (HOOD)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| UNPAINTABLE |  | Boolean | Sets if the part is paintable. If not added, vanilla defaults will get applied. (Upgrade Level 0-2 = True, 3 = False) | False |

***

### Engine (ENGINE)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| UNPAINTABLE |  | Boolean | Sets if the part is paintable. If not added, vanilla defaults will get applied. (Upgrade Level 0-2 = True, 3 = False) | False |
| NEON | + | Boolean | Sets if the part can have neons. If not added, vanilla defaults will get applied. (Upgrade Level 0-2 = False, 3 = True) | False |

***

### Attachments (DAMAGE_FRONT/LEFT/RIGHT/REAR/TOP)
Since Unlimiter v4, attachments can be used to replace textures using the general texture replacement table of a car (utilized by most of the parts). 
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| TEXTURE_NAME_OLD | + | Key | Sets a texture to get replaced when this part is installed. Also replaces normal map of the same texture for the first 5 attachment slots. (DAMAGE_FRONT/LEFT/RIGHT/REAR/TOP) | CARNAME_MISC |
| TEXTURE_NAME |  | Key | Sets the texture to replace the one specified with TEXTURE_NAME_OLD.  | CARNAME_STYLE03_MISC |

***

### Taillights (BRAKELIGHT)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| RED |  | Integer | Sets the red amount of the flare color for LEFT_BRAKELIGHT position marker. [0-255] | 65 |
| GREEN |  | Integer | Sets the green amount of the flare color for LEFT_BRAKELIGHT position marker. [0-255] | 120 |
| BLUE |  | Integer | Sets the blue amount of the flare color for LEFT_BRAKELIGHT position marker. [0-255] | 84 |
| DISPRED |  | Integer | Sets the red amount of the flare color for CENTRE_BRAKELIGHT position marker. [0-255] | 65 |
| DISPGREEN |  | Integer | Sets the green amount of the flare color for CENTRE_BRAKELIGHT position marker. [0-255] | 120 |
| DISPBLUE |  | Integer | Sets the blue amount of the flare color for CENTRE_BRAKELIGHT position marker. [0-255] | 84 |
| RED2 |  | Integer | Sets the red amount of the flare color for RIGHT_BRAKELIGHT position marker. [0-255] | 65 |
| GREEN2 |  | Integer | Sets the green amount of the flare color for RIGHT_BRAKELIGHT position marker. [0-255] | 120 |
| BLUE2 |  | Integer | Sets the blue amount of the flare color for RIGHT_BRAKELIGHT position marker. [0-255] | 84 |
| REDR | + | Integer | Sets the red amount of the flare color for LEFT_REVERSE position marker. [0-255] | 10 |
| GREENR | + | Integer | Sets the green amount of the flare color for LEFT_REVERSE position marker. [0-255] | 120 |
| BLUER | + | Integer | Sets the blue amount of the flare color for LEFT_REVERSE position marker. [0-255] | 180 |
| REDR2 | + | Integer | Sets the red amount of the flare color for RIGHT_REVERSE position marker. [0-255] | 10 |
| GREENR2 | + | Integer | Sets the green amount of the flare color for RIGHT_REVERSE position marker. [0-255] | 120 |
| BLUER2 | + | Integer | Sets the blue amount of the flare color for RIGHT_REVERSE position marker. [0-255] | 180 |
| TEXTURE_NAME |  | Key | Sets the texture used for this style of taillights. CARNAME prefix is required while state (ON/OFF/ONF/DAMAGE0) and GLASS suffixes aren't. This texture is mapped to any part via BRAKELIGHT_LEFT and BRAKELIGHT_RIGHT dynamic texture names while converting the car to allow switching between states. | CARNAME_STYLE02_BRAKELIGHT |
| TEXTURE_NAME_REVERSE | + | Key | Sets the texture used by reverse lights. If not enabled in car's config file, the game will keep using the brakelight texture and dynamic switching will not work. If not set, the game will use the default name (CARNAME_REVERSE_ON/OFF/DAMAGE0). This texture is mapped to any part via REVERSE_LEFT and REVERSE_RIGHT dynamic texture names while converting the car to allow switching between states. | CARNAME_STYLE02_REVERSE |
| TEXTURE_NAME_CENTRE | + | Key | Sets the texture used by centre brakelight. If not enabled in car's config file, the game will keep using the brakelight texture. If not set, the game will use the default name (CARNAME_CENTRE_BRAKELIGHT_ON/OFF/DAMAGE0). This texture is mapped to any part via BRAKELIGHT_CENTRE dynamic texture name while converting the car to allow switching between states. | CARNAME_STYLE02_CENTRE_BRAKELIGHT |

***

### Headlights (HEADLIGHT)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| RED |  | Integer | Sets the red amount of the flare color for LEFT_HEADLIGHT position marker. [0-255] | 180 |
| GREEN |  | Integer | Sets the green amount of the flare color for LEFT_HEADLIGHT position marker. [0-255] | 60 |
| BLUE |  | Integer | Sets the blue amount of the flare color for LEFT_HEADLIGHT position marker. [0-255] | 40 |
| DISPRED |  | Integer | Sets the red amount of the flare color for CENTRE_HEADLIGHT position marker. [0-255] | 90 |
| DISPGREEN |  | Integer | Sets the green amount of the flare color for CENTRE_HEADLIGHT position marker. [0-255] | 30 |
| DISPBLUE |  | Integer | Sets the blue amount of the flare color for CENTRE_HEADLIGHT position marker. [0-255] | 20 |
| RED2 |  | Integer | Sets the red amount of the flare color for RIGHT_HEADLIGHT position marker. [0-255] | 180 |
| GREEN2 |  | Integer | Sets the green amount of the flare color for RIGHT_HEADLIGHT position marker. [0-255] | 60 |
| BLUE2 |  | Integer | Sets the blue amount of the flare color for RIGHT_HEADLIGHT position marker. [0-255] | 40 |

***

### Neon (BRAKELIGHT)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| LED | + | Boolean | Hides tubes rendered via position markers. Also hides the part from Engine, Trunk and Cabin Neon categories. | True |
| TEXTURE_NAME |  | Key | Sets a custom neon texture to use. If not set, CARSHADOW_NEON is used as neon and CARSHADOW_NEON_CUT is used as the static car shadow. | CARSHAOW_NEON_LED |

***

### Rims (FRONT_WHEEL)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| LANGUAGEHASH |  | Key | Sets the name of the rim. If not set, the debug name will get used. | PN_RIM_OEM_STEELIE |

***

### Vinyls (VINYL_LAYER0/3)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| COLOR0LANGUAGEHASH |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | VINYL_COLOR_FILL |
| COLOR1LANGUAGEHASH |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | VINYL_COLOR_OUTLINE |
| COLOR2LANGUAGEHASH |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | VINYL_COLOR_DETAILS |
| COLOR3LANGUAGEHASH |  | Key | Replaces Change Vinyl Colors text while painting the vinyl. | VINYL_COLOR_EXTRA |

***

### Decals (DECAL_FRONT/REAR_WINDOW_WIDE_MEDIUM, DECAL_LEFT/RIGHT_DOOR/QUARTER_RECT_MEDIUM)
| Attribute Name | Custom? | Type | Description | Example |
|---|---|---|---|---|
| NUM_DECALS |  | Integer | Declares number of slots to install decals onto this decal dummy part. If not set, it's 1 for windows, 1 or 2 (according to layout) for quarter panels and 6 for doors. | 4 |
