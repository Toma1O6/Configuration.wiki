Config values can be further decorated via some annotations for improved value validations for example.

## Value affecting annotations
These annotations are used for setting up number bounds and more

### `@Comment`
This allows you to add extra description for your config value. The text will be visible in GUI and in config file if supported by file format.

Example:
```java
@Configurable
@Configurable.Comment({"First comment line", "Second comment line"})
public boolean commentedValue = false;
```
Can be applied to all `@Configurable` fields

### `@Synchronized`
Marks value as synchronized. This will cause server->client sync of config value when logging on server. Not applicable to nested objects, only their values!
Previous config values are restored once player leaves the server

Example:
```java
@Configurable
@Configurable.Synchronized
public int mySynchronizedNumber = 15;
```

### `@Range`
Integer range for configurable number fields. Can be applied to `int`, `long`, `int[]` and `long[]` data types.

Example:
```java
@Configurable
@Configurable.Range(min = 0, max = 100)
public int bounderInteger = 15; // Values 0 and 100 are inclusive!

@Configurable
@Configurable.Range(min = 1)
public long[] boundedLongs = {163L, 1L, 111L}; // The bounds are applied to all array values
```

### `@DecimalRange`
Same as `@Range`, but only for `float`, `double`, `float[]` and `double[]` data types.

### `@StringPattern`
Allows you to require specific pattern for string values. Applicable to `String` and `String[]` data types.

Custom parameters:
- `value` (Mandatory) - Regexp used for validations
- `flags` (Default) - Flags to be used by `Pattern` object.
- `errorDescriptor` (Default) - Allows you to provide custom localized error for GUI. The translation component has the user entered value and required pattern supplied as parameters.
- `defaultValue` (Mandatory for arrays) - Fallback/Default creation values for new elements

Example:
```java
@Configurable
@Configurable.StringPattern("[a-z]{1,3}\d+")
public String string = "abc123456";

@Configurable
@Configurable.StringPattern(value = "#[a-f0-9]{1,6}", flags = Pattern.CASE_INSENSITIVE, defaultValue = "#00FFCC")
public String[] colors = {"#FF9911"};
```

### `@FixedSize`
Allows you to lock array size to specific amount of elements (this is based on default array length). By common sense, this is applicable only on arrays.

Example:
```java
@Configurable
@Configurable.FixedSize
public boolean[] booleans = {false, true, false}; // This config value will always contain exactly 3 values
```

## GUI Altering parameters
You can help customize user experience by using some custom animations which affect their GUI display.

### `@NumberFormat`
Applicable for decimal numbers and their arrays (`float`, `double`). Define number format which will be used for GUI setting.

Example:
```java
@Configurable
@Configurable.Gui.NumberFormat("0.0#")
public double formattedDoubleValue = 123.065; // Will be displayed as 123.07 on GUI
```

### `@ColorValue`
Applicable for `String` and `String[]` values. On GUI will create small square rendering currently selected color. However the String value has to follow specific format that it can be processed via `Integer#decode` method.

Parameter `isARGB` (by default set to `false`) allows you to enable transparency rendering for the color widget.

### `@CharacterLimit`
Allows you to configure character limit for all text fields which are generated in GUI based on data type. By default uses value of 32 characters