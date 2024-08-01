# `@Configurable.Gui.NumberFormat` annotation
Allows you to specify custom decimal format for all numeric values.

## Supported data types
```
- byte, short, int, long, float, double + their array variants
```
Even though this annotation probably makes sense only for `float` and `double` you can set it to any numeric value

## Attributes
`value: String` - The [DecimalFormat](https://docs.oracle.com/javase/8/docs/api/java/text/DecimalFormat.html) format

### Behaviour
When rendering value in EditBox the value is formatted according to the decimal format specification. Value is not formatted when the EditBox field is active and being edited. The formatted value is also not saved into the file, it is purely display only.