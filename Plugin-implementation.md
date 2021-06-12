`IConfigPlugin` provides few methods which must be implemented by your mod and some default ones

## Mandatory methods
### `getModID`
This is really simple. Just return your mod's ID

### `buildConfig`
This is base of your config. Use supplied `IConfigWriter` to instantiate and assign config types

## Default methods
### `getConfigFilename`
Allows you to control name of your config file. By default it's the same as your mod ID

### `getClientHandles`
Do you want custom background in UI? Or even completely custom UI? Then overide this method.
**Do not create instance inside this method because this method is triggered with every config screen creation.**