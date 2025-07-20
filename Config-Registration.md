### Config registration
Declare your config class and annotate it with `@Config` annotation <br>
_Note: You do not have to include the `group` attribute if your `configID` matches with your `modID`_
```java
@Config(id = "my_config_id", group = "mod_id")
public final class MyConfig {}
```
You can also change the filename if you want using the `filename` attribute under `@Config` annotation
```java
@Config(id = "my_config_id", filename = "MyFilename", group = "mod_id") // Config file will be generated as `MyFilename.<extension>`
public final class MyConfig {}
```

Now you need to register the config - inside your mod constructor call the `registerConfig` method
```java
public class MyMod {
    
    public static MyConfig config;
    
    public MyMod() {
        // Since 4.0 versions you can register the config instance easily like this:
        config = Configuration.registerSimpleYmlConfig(MyConfig.class);

        // For older versions follow this patern
        // You can also use JSON/PROPERTIES config formats. More types may be supported in the future if needed
        ConfigHolder<MyConfig> configHolder = Configuration.registerConfig(MyConfig.class, ConfigFormats.YAML);
        config = configHolder.getConfigInstance();
        // You can use the config holder to declare custom value descriptions etc.
    }
}
```
And now we can start adding configurable parameters
```java
@Config(id = "my_config_id", group = "mod_id")
public final class MyConfig {

    // All values have to be non-final instance fields!

    @Configurable
    @Configurable.Comment(value = "Random boolean value", localize = true)
    public boolean randomBool = false; // The assigned value is treated as default value

    @Configurable
    @Configurable.Comment(value = "This value will be synchronized to all clients", localize = true)
    @Configurable.Synchronized // sent to all clients on log in, value cannot be modified by player while playing on server
    @Configurable.Gui.Slider // render value as slider in GUI
    public int synchronizedIntValue = 132;
    
    @Configurable
    @Configurable.Comment(value = "This value will be updated only after game restart", localize = true)
    @Configurable.UpdateRestriction(UpdateRestrictions.GAME_RESTART)
    public String text = "Text";
    
    @Configurable
    public SubCategory subCategory = new SubCategory();
    
    public static class SubCategory {
        
        // The key attribute allows you to specify how translation key will be generated for this field.
        // SHORT - Only the field name will be used for translation key => config.my_config_id.option.subcategoryNumber
        // FULL - All parent field names will be used as prefix => config.my_config_id.option.subSategory.subcategoryNumber
        // So it makes sense to only use this on nested config fields, otherwise the behaviour will be the same
        // However in most cases using the default SHORT value should be sufficient
        @Configurable(key = Configurable.LocalizationKey.FULL)
        @Configurable.Range(min = 0, max = 9) // Only values between 0-9 (inclusive) are allowed
        @Configurable.Comment("This value is within subcategory. Use this for config value grouping and organization") // Non-translated comment
        public int subcategoryNumber = 1;
    }
}
```

For more details about the config basic properties, visit the [Config Basics](https://github.com/Toma1O6/Configuration/wiki/Config-basics) page