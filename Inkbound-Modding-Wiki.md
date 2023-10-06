## List of known Mods
- [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/): BepInEx modloader adjusted with the InkboundModEnabler. **Currently pretty much necessary to use any mods.**
- [Force Offline](https://github.com/xADDBx/InkboundForceOffline/releases): A mod that can force the game to start in offline mode. It additionally keeps the game from reporting offline progress after reconnecting, which allows the usage of Gameplay affecting mods (and cheats?).
- [Remove Gleam](https://github.com/xADDBx/RemoveGleam/releases): As of writing this, there exists a bug that the quest button will shine occasionally even with all quests completed. This mod fixes that and optionally lets you disable it completely or ignore daily quests for it.

## Installing mods
Download [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/). Unzip it into the `Inkbound\` directory so that the path is something like `Inkbound\BepInEx\...`. Now you can install any other mod by dropping it into `Inkbound\BepInEx\plugins`

The Inkbound directory is located in the `steamapps\common\` directory. If you don't know where that is, you can get there using Steam by:

Right Click game in the library -> "Properties..." -> "Installed Files" -> "Browse..."
![grafik](https://github.com/xADDBx/InkboundModEnabler/assets/62178123/c99d89ac-66c8-4a29-bd62-fe362f8aff56)


## Configuring mods
BepInEx has a built-in method to provide options for plugins written for it. If a mod provides a config, a .cfg file with the mods name will be automatically created after starting the game once in the `Inkbound\BepInEx\config\` directory. The config file should normally include a description for each option.

## Creating mods
This category might grow in the future. For now, see [[Assembly Publicizing]] for information on that. For anything else ask on Discord.