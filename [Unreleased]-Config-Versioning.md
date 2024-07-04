# Config versioning - What and Why
Sometimes you encounter need to update default config values and you would like to let the users know about this change along with offering simple way to update their config. For now you always had to include the note in release notes for your mod version or some update channel on your social media, but not all users may read that.

This is where this feature comes into play. Upon detecting new version of your config being loaded for the first time, users will be shown menu in main menu with some general description about what has been changed (provided by you of course) with offer to continue playing with their config or to reset the updated config to default.

## The @Config.Version annotation
Now you may be asking - how do I implement this? Well, it is really simple. You just have to add the annotation into your `@Config` class
```java
@Config(id = "mycfg")
@Config.Version(version = 2, changelog = {"Updated X"})
public final class MyConfig {}
```
And that is basically it.

## Opting out from the update system as a user
Since nobody likes random unwanted features being forced onto them, users can disable this feature inside Configuration's internal config (`config/configuration.yaml`) under `configVersioningNotificationMenu` option. Disable on your own risk, mod authors are not responsible for you having the old config value.