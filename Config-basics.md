## The `@Configurable` annotation
This is the main annotation for all config values used for creation of config file. Basically every field with this annotation will be added into your config file as long as its data type is supported. <br><br>
`key` attribute - Allows you to specify whether full field path will be used for translation key generation. By default only the current field name is used for translation key, but for example for nested config fields you may want to have full translation key in some cases.
For example when you have following config structure
```java
class Config {
  
  @Configurable
  public A fieldA = new A();

  class A {

    @Configurable
    public B fieldB = new B();
  }

  class B {

    @Configurable
    public int shortKey = 12;

    @Configurable(key = LocalizationKey.FULL)
    public int fullKey = 20;
  }
}
```

For the `shortKey` translation key would be `config.config_id.option.shortKey`. <br>
For the `fullKey` translation key would be `config.config_id.option.fieldA.fieldB.fullKey`.

## Supported data types
- Primitives
  - boolean
  - char
  - byte
  - short
  - int
  - long
  - float
  - double
  - String
- Primitive arrays
  - boolean[]
  - char[]
  - byte[]
  - short[]
  - int[]
  - long[]
  - float[]
  - double[]
  - String[]
- Enums
  - enum
  - enum[]
- Objects
  - any object, must contain `@Configurable` fields otherwise it won't generate any fields

## Special annotations
### 