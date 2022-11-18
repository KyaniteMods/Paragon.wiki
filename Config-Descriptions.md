_This is an unreleased feature that will be included in v3.0.0. It will be used for Paragon's addon mod, Epitome (which adds config screens using YACL)_

## Usage
Simply add the ```Description``` annotation to your ```ConfigOption``` or ```ConfigGroup```
Below is an example of the annotation.
```java
@Description("Paragon developer's discord username (aka me)")
public static final ConfigOption<String> DISCORD_USERNAME = new ConfigOption<>("username", new String("acee#1220"));
```