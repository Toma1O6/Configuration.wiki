# `@Configurable.StringPattern` annotation
Allows you to restrict which string pattern will be allowed to be set into the config value. Useful for example for ResourceLocations and so on

## Supported data types
```
- String, String[]*
```

\* String[] data types have to specify the `defaultValue` attribute as it is used for generation of new elements for the array

## Attributes
- `value: String` - String pattern, must be valid Java Pattern!
- `flags: int (default 0)` - Flags for generated pattern from the `value` attribute
- `errorDescriptor: String` - Translation key for custom error messages for this pattern. The translation key is supplied with `inputText` and `pattern` values which can be added into the translated value.
- `defaultValue: String` - Default value to added into String array when creating new element. **Must match the declared pattern, otherwise error will be thrown on game start up**!

### Behaviour
Treated as additional input validation - when the entered string does not match the specified pattern, error is displayed in GUI and value is not applied.