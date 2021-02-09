This type holds `integer` object.

This type is [Ranged](https://github.com/Toma1O6/Configuration/blob/master/src/main/java/dev/toma/configuration/internal/Ranged.java)

This type supports different [display types](https://github.com/Toma1O6/Configuration/wiki/NumberDisplayType)

## Special methods
### `setDisplay(NumberDisplayType)`
Changes how this type is rendered in UI

## Creating instances
- Using Constructor (not recommended)
- `ConfigCreator#createInt(ID, value, min, max, description[])`
This method will throw `IllegalArgumentException` when `max` value is smaller than `min`
- `ConfigCreator#createInt(ID, value, description[])`
Creates unbounded type