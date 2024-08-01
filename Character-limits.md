# `@Configurable.Gui.CharacterLimit` annotation
Allows you to configure custom character limit for edit boxes. By default all editboxes allow max of 32 characters.

## Supported data types
_This has no effect on supported types which are marked as a slider_
```
- byte, short, int, long, float, double, String + their array variants
```

## Attributes
- `value: int` (default `32`) - Max allowed character count