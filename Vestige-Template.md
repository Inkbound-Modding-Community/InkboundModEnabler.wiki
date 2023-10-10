Vestige Template is a system built into the InkboundModEnabler mod. 

## How it works.
You create a file at a certain place. This file has to include "Vestige" in its name and have its content in json format. An example is the following file:

```
{
	// Don't even know where this is used
	"InternalName": "Test Vestige Int",
	// Self-Explanatory
	"DisplayName": "Test Vestige",
	// Just generate a valid one; should be unique
	"GUID": "CB90F870D9FC4F9697F6E18AEF2B7D79",
	// Self-Explanatory
	"Description": "Test Vestige Desc",
	// Common, Uncommon, Rare, Epic, Legendary
	"Rarity": "Common",
	// Path to the png containing a 64x64 icon
	"SmallIconPath": "MyTestSprite.png",
	// Normal is 1
	"Weight": 99999,
	// List of affected stats
	"statChanges": [
		{
			// identified by guid/internal name/display name
			"identifier": "Will Per Orb",
			// value is the amount that should be changed
			"value": 3
		},
		{
			"identifier": "Core_DamageReduction",
			"value": 100
		}
	],
	// List of status affects
	"statusEffects": [
		{
			// identified by guid/internal name/display name
			"identifier": "Resistant_StatusEffect",
			// Number of stacks provided
			"stackCount": 1,
			// What even is this
			"isPrimaryAttribute": false
		}
	]
}
```

Using that file, the following Vestige will be added into the game:

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/5372df3f-e522-4c13-9cf2-f27c9433b274)

The name of the file is irrelevant as long as it has Vestige in its name. The icon path is relative to the root Custom Vestiges directory. The icon has to be in .png or .jpg format.

![grafik](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/assets/62178123/3d13243e-5a2a-433c-bb53-502b73081914)

## Relevant BepInEx Plugin Settings
- checkForCustomVestiges -> on by default; can be used to disable Custom Vestiges without deleting them
- customVestigeRootDirectory -> can be used to adjust the root directory

## Changing base game Vestiges
While limited, it is possible to modify base game Vestiges using the templates. Just have either the internal name or the guid field match that of the base game Vestige. Once a match has been found it is possible to change:
- Display Name
- Description
- Rarity
- Stats
- Status Effects
- Weight in everything lootlist

When modifying existing Vestiges using the template, it is not possible to:
- Set weight to 0
- Change weight in other loot lists
- Change Icon
- Change internal name or guid