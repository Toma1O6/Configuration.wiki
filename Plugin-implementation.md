`ConfigPlugin` provides few methods which must be implemented by your mod and some default ones

## Methods to implement
### `getModID`
This is really simple. Just return your mod's ID

### `buildConfigStructure`
This is base of your config. Use supplied `ConfigCreator` to instantiate and assign config types

## Default methods
### `builder`
You can override this to create your own implementation of `ConfigCreator`. This instance is then passed into `buildConfigStructure` method

### `getBackgroundRenderer`
Do you want custom background in UI? Override this and return your instance of `BackgroundRenderer`.
Do not create instance inside this method because this method is triggered with every config screen creation.

## [Implementation example](https://github.com/Toma1O6/Configuration/blob/master/src/main/java/dev/toma/configuration/example/ExampleConfig.java)