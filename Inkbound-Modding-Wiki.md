## List of known Mods
- [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/): ***Currently pretty much necessary to use any mods.*** BepInEx modloader adjusted with the InkboundModEnabler. Now also offers Force Offline functionality.
- [Remove Gleam](https://github.com/xADDBx/RemoveGleam/releases): As of writing this, there exists a bug that the quest button will shine occasionally even with all quests completed. This mod fixes that and optionally lets you disable it completely or ignore daily quests for it.
- [InkboundDamagePlugin](https://github.com/Selliott452/InkboundDamagePlugin) **WIP** overlay that shows damage numbers etc. Currently no release yet. This is the attempt to better integrate [this python executable](https://raw.githubusercontent.com/Selliott452/InkboundDamage/main/dist/InkboundDamage/InkboundDamage.exe) from [this repo](https://github.com/Selliott452/InkboundDamage) into the game.
- [UnityExplorer for Inkbound](https://github.com/Inkbound-Modding-Community/UnityExplorer/releases/tag/v1.0.0): A mod that helps mod developer by letting them inspect UI, Scene Hierarchy and more. Mod original from Sinai-Dev, modified for Inkbound.
- [InkboundDebugCheats](https://github.com/Inkbound-Modding-Community/InkboundDebugCheats/releases/): A mod which provides a few cheats which are mostly useful for debugging/testing some stuff.
- [InkyBubbleTweaks](https://github.com/Inkbound-Modding-Community/InkyBubbleTweaks/releases): Quality-of-life/UI improvements. Currently, adds a tab besides Milestones which shows all the season rewards from level 1 to 200.
- [Projected Damage](https://github.com/Ergoglobe/Projected-Damage/releases): Add a display near the enemy health bars that shows the exact amount of damage that is lost.

## Installing mods
Download [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/). Unzip it into the `Inkbound\` directory so that the path is something like `Inkbound\BepInEx\...`. Now you can install any other mod by dropping it into `Inkbound\BepInEx\plugins`

The Inkbound directory is located in the `steamapps\common\` directory. If you don't know where that is, you can get there using Steam by:

Right Click game in the library -> "Properties..." -> "Installed Files" -> "Browse..."
![grafik](https://github.com/xADDBx/InkboundModEnabler/assets/62178123/c99d89ac-66c8-4a29-bd62-fe362f8aff56)


## Configuring mods
BepInEx has a built-in method to provide options for plugins written for it. If a mod provides a config, a .cfg file with the mods name will be automatically created after starting the game once in the `Inkbound\BepInEx\config\` directory. The config file should normally include a description for each option.

## Creating mods
[[Developer Guide]]