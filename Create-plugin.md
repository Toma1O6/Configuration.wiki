## Plugin creation
Create new class which will act as main config file.\
Implement `IConfigPlugin` interface on this class. (For method implementation see [Implementation](https://github.com/Toma1O6/Configuration/wiki/Plugin-implementation))

## Plugin registration
### Automatic registration
Annotate your config class with `@Config` annotation. It will be automatically loaded when this library is loaded by Forge.

### Manual registration
Create new instance of your `IConfigPlugin` implementatino and pass it's reference into `Configuration#loadConfig`.<br />
This way you have complete control over config load.<br />

Currently supported version for this registration type:
| MC Version | First release with support |
| ---------- | -------------------------- |
| 1.16.5     | [1.2.2](https://www.curseforge.com/minecraft/mc-mods/configuration/files/3528605) |