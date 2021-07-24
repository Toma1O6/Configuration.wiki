In previous tutorial we have created implementation for our config and ended up with empty method body for `buildConfig` method. The config is now functional, but there are no configurable values. So we're going to add boolean, integer, double and string values to config. For this we will use the `IConfigWriter` instance which has been supplied to us.

First we need some field in which we're going to store our config value. It might look like this <br/>
```java
public static BooleanType imBoolean;
```
The field is static, as it simplifies config access. There is only one instance of your config anyway. If you don't like this, you can obtain your config using `Configuration#getConfig(modID)` which will return an `Optional<ModConfig>` object. I don't like this approach, so I'm going to stick to using static fields in main config class. <br/>
The field is now obviously null, so let's assign value to it. We're going to call `IConfigWriter#writeBoolean(name, value, description...)` so we end up with something like this
```java
@Override
public void buildConfig(IConfigWriter writer) {
    imBoolean = writer.writeBoolean("Im Boolean", true, "This is an boolean value");
}
```
And that's all what is needed for working config. Our config now has one configurable boolean with `true` default value. But we can do much more. Let's take a look at numbers. I'm going to create few extra fields and we're slowly going to assign values to them while explaining what and why is it done.
```java
public static IntType imInt;
public static IntType imBoundedInt;
public static DoubleType imDouble;
public static DoubleType imDoubleWithCustomDisplay;
public static DoubleType imFormattedDouble;
```
You may have noticed that we have created multiple fields for each type. That's because numbers allow some extra properties like value bounds, display type or number format. But we will get there, time to start writing new instances. Starting with first field which is an `Integer`
```java
imInt = writer.writeInt("ImInt", 123, "This is an integer value with default java Integer bounds");
```
This creates int value with bounds from `Integer.MIN_VALUE` to `Integer.MAX_VALUE`. But we want custom bounds. Luckily the `IConfigWriter` has our back, because we just need 2 extra parameters for it.
First number parameter is default value, second is `MIN` value and third is `MAX` value.
```java
imBoundedInt = writer.writeBoundedInt("Bounded int", 123, 100, 150, "This is bounded int with bounds from 100 to 150");
```
The same method applies to `double` types, but since it's decimal number you may want to change it's formatting. All you have to do is to call `DoubleType#setFormatting(DecimalFormat)` on the object returned by `IConfigWriter`. Here's an example:
```java
imFormattedDouble = writer.writeDouble("Formatted double", 0.123D, "This number will be always formatted to 2 decimal spaces").setFormatting(new DecimalFormat("#.##"));
```