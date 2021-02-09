Holds `double` object.\
Is [Ranged](https://github.com/Toma1O6/Configuration/blob/master/src/main/java/dev/toma/configuration/internal/Ranged.java)\
Is [Formattable](https://github.com/Toma1O6/Configuration/blob/master/src/main/java/dev/toma/configuration/internal/Formatting.java)\
Supports different [display types](https://github.com/Toma1O6/Configuration/wiki/NumberDisplayType)

## Special methods
### `setDisplay(NumberDisplayType)`
Changes how this type is rendered in UI

### `setFormatting(DecimalFormat)`
Changes number formatting

## Creating instances
- Using Constructor (not recommended)
- `ConfigCreator#createDouble(ID, value, min, max, description[])`\
Throws `IllegalArgumentException` when `max` value is smaller than `min`
- `ConfigCreator#createDouble(ID, value, description[])`\
Creates unbounded type