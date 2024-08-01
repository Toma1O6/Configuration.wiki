Even though for most config values the default descriptions should be sufficient, you may want to add custom descriptions to the fields or even replace it entirely.

For that you can utilize the `IDescriptionProvider` interface. You can also check default implementations in [NoteDescriptionProvider](https://github.com/Toma1O6/Configuration/blob/dev/1.21.x/common/src/main/java/dev/toma/configuration/config/util/NoteDescriptionProvider.java) which is used by this library to append information abount numeric ranges or update restrictions.

Let's implement custom description provider which will add information that specific int array field has static size. So first we will implement the `IDescriptionProvider` interface
```java
public class FixedSizeDescriptionProvider<T> implements IDescriptionProvider<T> {

  public static final Component LABEL = Component.translatable("description.array_fixed_size");

  @Override
  public List<Component> generate(IConfigValueReadable<T> value) {
    return Collections.singletonList(LABEL);
  }

  @Override
  public boolean replaceDefaultDescription() {
    return false; // We want to keep the original description
  }
}
```

Let's also defined our config file
```java
@Config(id = "mod_id")
public class MyConfig {
  
  @Configurable
  @Configurable.FixedSize
  public int[] numbers = { 1, 2, 3 };
}
```

And now we need to apply the description provider to our config field during config registration
```java
public class ModMain {

  public ModMain() {
    ConfigHolder<MyConfig> holder = Configuration.registerConfig(MyConfig.class, ConfigFormats.JSON);

    // This is probably not the best example, as the API does not allow to add global description providers as that could affect other configs.
    // However in the future support for ConfigHolder wide providers may be added if this feature proves to be useful

    holder.getConfigValue("numbers", Integer[].class).ifPresent(value -> {
      IDescriptionProvider<Integer[]> provider = new FixedSizeDescriptionProvider<>();
      value.addDescriptionProvider(provider);
    });
  }
}
```