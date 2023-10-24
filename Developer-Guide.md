## Creating a Project

1. Use a project template to make setting up easier. For that, install the templates with

```
dotnet new install Inkbound.Templates
```

2. And create a new project using the template with

```
dotnet new inkboundplugin -n GUID -D "Plugin Name"
```

After that, open the .csproj file in your idea and **build the project twice**. Now the project should work.

## Other

See [[Assembly Publicizing]] for information on that. 

See [[Vestige Template]] for information on how to create new Vestiges by simply using a text file.

Feel free to ask on Discord in case you encounter any problems or have questions.

Do note that plugins will automatically force Offline mode in the game. This is to prevent synchronization issues and similar stuff from happening. If your changes solely affect the client (e.g. UI), reference the InkboundModEnabler Assembly and add the [CosmeticPlugin] attribute to your plugin class. When this attribute is attached to the Plugin Class, the system will now no longer force offline mode because of your mod.