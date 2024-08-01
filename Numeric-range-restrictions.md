# `@Configurable.Range` / `@Configurable.DecimalRange` annotations
Allows you to specify custom lower and upper bound of all numeric values.

## Supported data types
```
@Range
- byte, short, int, long + their array variants

@DecimalRange
- float, double + their array variants
```

## Attributes
- `min: long/double` - min inclusive value
- `max: long/double` - max inclusive value

### Behaviour
Setting these limitations on config values will cause error to be displayed in GUI when user tries to enter value outside the allowed range. In GUI additional tooltip with allowed range will be displayed when hovering over the entry