## Create your first config class
Config creation is really simple - all you have to do is to create new class and add `@Config` annotation.

### @Config
You need to provide ID for your config via `id` parameter. This is used as identifier for your config, so it needs to be **unique**! Unless you are creating multiple configs, you can just enter your `mod id` into the parameter and be done with it.

However there are 2 more parameters that you can use for config customization:
- `filename` - Quite obvious, this will be used as file name on your disk. **Do not include file extension, that is handled automatically**.
- `group` - This is useful when you have 2 or more config files. By default this is set to be same as your config's ID, but it is also used to link all configs to your mod. So if you have **more config files, make sure their group identifier is same as your mod ID**, otherwise the configs won't be accessible automatically via GUI!\

So your config class should now look like this:
```java
@Config(id = MyMod.MOD_ID)
public class MyConfig {
}
```

### @Config.NoAutoSync
Config changes are automatically loaded from disk when changed during runtime, but if you want to disable this feature, just simply add this annotation to your config file.

## Adding properties
Properties are added simply by annotating your config fields with `@Configurable` annotation.\
Config fields have to be `public`, `non-final` and `instance` fields only.

### Supported datatypes
- `boolean`, `boolean[]`
- `char`
- `int`, `int[]`
- `long`, `long[]`
- `float`, `float[]`
- `double`, `double[]`
- `String`, `String[]`
- Enums
- Enum arrays (since `2.2.0`)
- Object \
Objects are used for config nesting/splitting into multiple categories. Just include some `@Configurable` fields in the nested object instance.

### Example
Some simple config setup may look like this
```java
@Config(id = MyMod.MOD_ID)
public class MyConfig {

    @Configurable
    public boolean myConfigurableBoolean = true;

    @Configurable
    public int[] myConfigurableIntArray = {15, 10, 5, 0};

    @Configurable
    public MyEnum myConfigurableEnum = MyEnum.SOME_VALUE;

    @Configurable
    public MyNestedStructure myConfigurableStructure = new MyNestedStructure();

    public static class MyNestedStructure {

        @Configurable
        public double myConfigurableDouble = 123.456;
    }
}
```

## Registering the config
Now the config needs to be registered. This should be done as soon as possible so the config is loaded. So you can use for example your mod constructor for registration. Registration is done via method `Configuration.registerConfig(Class<T> configClass, IConfigFormatHandler format)`

```java
public class MyMod {

    public static MyConfig config;

    public MyMod() {
        config = Configuration.registerConfig(MyConfig.class, ConfigFormats.json()).getConfigInstance();
    }
}
```

Currently supported formats are `JSON`, `PROPERTIES` or `YAML`. However you're free to provide your own format.

Now you're done, if you did everything correctly then you have functional config. Or you can [further improve your config](https://github.com/Toma1O6/Configuration/wiki/Improving-config-values).