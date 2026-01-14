# server/worldgen/loader/context/ZoneFileContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/context/ZoneFileContext.java`

## Types

### class `ZoneFileContext`

```java
public class ZoneFileContext extends FileContext<FileLoadingContext> /* */
```

#### Fields

- `FileContext.Registry<BiomeFileContext> customBiomes`  
  _final_
- `JsonElement element`
- `String filePath`
- `int nameEnd`
- `int nameStart`
- `JsonObject object`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `FileContext.Registry<BiomeFileContext> tileBiomes`  
  _final_
- `String ZONE_PREFIX`  
  _final_
- `String zoneName`
- `FileContext.Registry<ZoneFileContext> zoneRegistry`

#### Methods / Constructors

- **method** `BiomeFileContext createBiome(String name, Path path, BiomeFileContext.Type type)`  
  _protected_
- **method** `BiomeFileContext createBiome(int id, String name, Path path, BiomeFileContext.Type type)`  
  _protected_
- **ctor** `get(key)`
- **ctor** `get(zoneName)`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **method** `FileContext.Registry<BiomeFileContext> getBiomes(@Nonnull BiomeFileContext.Type type)`  
  _public_
- **method** `FileContext.Registry<BiomeFileContext> getCustomBiomes()`  
  _public_
- **ctor** `getCustomBiomes()`
- **method** `FileContext.Registry<BiomeFileContext> getTileBiomes()`  
  _public_
- **ctor** `getZones()`
- **ctor** `indexOf('.', nameStart)`
- **ctor** `length()`
- **method** `ZoneFileContext matchContext(@Nullable JsonElement json, String key)`  
  _public_
- **method** `return matchContext(filePath)`
- **method** `ZoneFileContext matchContext(@Nonnull String filePath)`  
  _public_
- **method** `new MatchException(null, null)`
- **ctor** `substring(nameStart, nameEnd)`
- **ctor** `super(id, name, filepath, context)`
- **ctor** `switch(type)`
- **method** `public ZoneFileContext(int id, String name, Path filepath, FileLoadingContext context)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ZONE_PREFIX`  
  _final_

