# `@Configurable.Comment` annotation
Generates comments for specific config value

## Supported data types
```
All
```

## Attributes
- `value: String[]` - Comment lines. This value is also saved into the config file if comments are supported by the config format.
- `localize: boolean` (default `false`) - Whether translation keys should be generated for each line for GUI display

### Translation key generation
If `localize` attribute is set to `true`, translation key will be generated for each line from `value` array in following format: <br>
`config.<config_id>.option.<field_translation_key>.comment.<line_index>` <br>
Let's break it down a little bit:
- `config_id` - This should be obvious, will be the `id` attribute from `@Config` annotation under which this field is registered
- `field_translation_key` - Base translation key generation is explained on [Config Basics](https://github.com/Toma1O6/Configuration/wiki/Config-basics) page
- `line_index` - Array index from `value` attribute (starting with 0)

## Example
```java
@Config(id = "my_config_id")
public class MyConfig {
  
  @Configurable
  @Configurable.Comment("Single line untranslated comment")
  public int number1 = 1;

  @Configurable
  @Configurable.Comment(value = {"First translated line", "Second translated line"}, localize = true)
  public int number2 = 2;
}
```

For the `number1` field no translation will be generated and `Single line untranslated comment` text will be saved to file and displayed on GUI
<br><br>
For the `number2` field `First translated line` and `Second translated line` strings will be only saved into the file, but for GUI following translation keys will be generated:
- `config.my_config_id.option.number2.comment.0`
- `config.my_config_id.option.number2.comment.1`

So now you only need to add these lines into your localization files