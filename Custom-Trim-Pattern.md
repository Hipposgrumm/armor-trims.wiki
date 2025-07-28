Trim patterns are applied to items for cosmetic effect. Adding new trim patterns requires using the mod's API.

Registering a trim pattern is similar to registering any other type, and can be done in your mod's class initializer. For instance:
```java
public static final ArmorTrimPattern NYAA_TRIM = TrimRegistry.registerTrim(
                new ResourceLocation(MODID, "nyaa"),
                new ArmorTrimPattern(
                                new ResourceLocation(MODID, "textures/trims/models/armor/nyaa.png"),
                                new ResourceLocation(MODID, "textures/trims/models/armor/nyaa_leggings.png")
                )
);
```
The first parameter is the ID that the trim will use. The second is the actual trim pattern associated with that ID.  
Trim patterns don't necessarily need to be armor trims, though that is the most common usage.