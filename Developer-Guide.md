## Creating a Project

1. Install InkboundModEnabler for the game
2. Open cmd in directory which should contain project directory
3. `dotnet new --install Inkbound.Templates`
4. `dotnet new inkboundplugin -n PluginIdentifier -D "Plugin Name"`
5.  Build resulting project twice

PluginIdentifier should be unique. It's the name of the Assembly and the name of the created directory. Example is `Author.MyTestMod`

## Other

See [[Assembly Publicizing]] for information on that. 

See [[Vestige Template]] for information on how to create new Vestiges by simply using a text file.

Feel free to ask on Discord in case you encounter any problems or have questions.

Do note that plugins will automatically force Offline mode in the game. This is to prevent synchronization issues and similar stuff from happening. If your changes solely affect the client (e.g. UI), reference the InkboundModEnabler Assembly and add the [CosmeticPlugin] attribute to your plugin class. When this attribute is attached to the Plugin Class, the system will now no longer force offline mode because of your mod.