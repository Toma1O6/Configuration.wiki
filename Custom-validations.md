In case the provided restrictions from default annotations are not sufficient for your usecase, you may want to implement custom validator for your config value.

## The basics
There are effectively 3 states which can be result of the validation:
- Success - Value is valid
- Warning - Value is valid, but may be problematic
- Error - Value is invalid and cannot be applied

Each config value can have many custom validators which are applied and then the highest validation severity level is counted as output from your validation. This means that if you have 10 validators and only single one of them returns `Error` state, the value is resolved as invalid and is not applied

## Implementing custom validator
For this example we will use numeric config value with range from -10 to 10 and display warning for values below 0 and error for values equal to 0
```java
@Configurable
@Configurable.Range(min = -10, max = 10)
public int validatedInt = 1;
```

Now obtain `IConfigValue<Integer>` from `ConfigHolder` and attach custom validator to it
```java
ConfigHolder<MyConfig> holder = Configuration.registerConfig(MyConfig.class, ConfigFormats.JSON);
holder.getConfigValue("validatedInt", Integer.class).ifPresent(value -> value.addValidator((newValue, wrapper) -> {
  if (newValue == 0) {
    return IValidationResult.error(Component.translatable("validation.number.error")); // Create your own error message as needed
  } else if (newValue < 0) {
    return IValidationResult.warning(Arrays.asList( // Multiline messages are supported too
        Component.translatable("validation.number.warning1"), 
        Component.translatable("validation.number.warning2")
    ));
  }
  return IValidationResult.success();
}));
```
And that's it, users will no longer be able to set `0` value for the `validatedInt` field