`NumberDisplayType` is an `enum` which is used to determine how specific component should be rendered in UI.
This is only supported for `Number` types.
To set a display type on specific object, call `setDisplay` method. Currently you can implement it to `int` and `double` types using `IntType#setDisplay(NumberDisplayType)` and `DoubleType#setDisplay(NumberDisplayType)`.

## Values
### TEXT_FIELD
Provides single text field for changing value.

### SLIDER
Provides slider for changing value. Only use this with smaller number ranges or use `TEXT_FIELD_SLIDER` option

### TEXT_FIELD_SLIDER
Provides both text field and slider. Useful when you have larger number ranges and want to be able to accurately set values.