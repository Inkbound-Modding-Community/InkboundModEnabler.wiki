## List of known Mods
- [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/): BepInEx modloader adjusted with the InkboundModEnabler. **Currently pretty much necessary to use any mods.** Now also offers Force Offline functionality.
- [Remove Gleam](https://github.com/xADDBx/RemoveGleam/releases): As of writing this, there exists a bug that the quest button will shine occasionally even with all quests completed. This mod fixes that and optionally lets you disable it completely or ignore daily quests for it.
- [UnityExplorer for Inkbound](https://github.com/Inkbound-Modding-Community/InkboundModEnabler/releases/tag/UnityExplorer): A mod that helps mod developer by letting them inspect UI, Scene Hierarchy and more. Mod original from Sinai-Dev, ported for Inkbound.

## Installing mods
Download [BepInEx for Inkbound](https://github.com/xADDBx/InkboundModEnabler/releases/). Unzip it into the `Inkbound\` directory so that the path is something like `Inkbound\BepInEx\...`. Now you can install any other mod by dropping it into `Inkbound\BepInEx\plugins`

The Inkbound directory is located in the `steamapps\common\` directory. If you don't know where that is, you can get there using Steam by:

Right Click game in the library -> "Properties..." -> "Installed Files" -> "Browse..."
![grafik](https://github.com/xADDBx/InkboundModEnabler/assets/62178123/c99d89ac-66c8-4a29-bd62-fe362f8aff56)


## Configuring mods
BepInEx has a built-in method to provide options for plugins written for it. If a mod provides a config, a .cfg file with the mods name will be automatically created after starting the game once in the `Inkbound\BepInEx\config\` directory. The config file should normally include a description for each option.

## Creating mods
See [[Assembly Publicizing]] for information on that. 

See [[Vestige Template]] for information on how to create new Vestiges by simply using a text file.

Feel free to ask on Discord in case you encounter any problems or have questions.

Do note that plugins will automatically force Offline mode in the game. This is to prevent synchronization issues and similar stuff from happening. If your changes solely affect the client (e.g. UI), reference the InkboundModEnabler Assembly and add the [CosmeticPlugin] attribute to your plugin class. When this attribute is attached to the Plugin Class, the system will now no longer force offline mode because of your mod.