# `@Configurable.UpdateRestriction` annotation
Specifies when config value can be updated - for example some config values may require game restart in order to work correctly and so on.

## Supported data types
```
All
```

## Attributes
- `value`: [UpdateRestrictions](https://github.com/Toma1O6/Configuration/blob/dev/1.21.x/common/src/main/java/dev/toma/configuration/config/UpdateRestrictions.java)

### Behaviour
#### `UpdateRestrictions.NONE`
There are no restrictions and values can be freely updated at any time

#### `UpdateRestrictions.MAIN_MENU`
These values can be only changed while user is not in game (singleplayer/multiplayer). While editing config in GUI, the values are disabled and cannot be changed. When updating the config file directly the changes are not applied. <br><br>
_Note: This restriction is automatically applied for all [@Synchronized](https://github.com/Toma1O6/Configuration/wiki/Config-synchronization) values_

#### `UpdateRestrictions.GAME_RESTART`
These values are only applied after game restart (or server restart). These values can be freely edited in GUI (but not when connected to server/singleplayer world), but the change is not applied and instead GUI warning is displayed. <br><br>

**Warning: This restriction CANNOT be combined with [@Synchronized](https://github.com/Toma1O6/Configuration/wiki/Config-synchronization) annotation!**