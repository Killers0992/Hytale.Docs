# server/worldgen/loader/container/EnvironmentContainerJsonLoader$EnvironmentContainerEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/EnvironmentContainerJsonLoader$EnvironmentContainerEntryJsonLoader.java`

## Types

### class `EnvironmentContainerEntryJsonLoader`

```java
public class EnvironmentContainerEntryJsonLoader extends JsonLoader<SeedStringResource, EnvironmentContainer.EnvironmentContainerEntry> /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `IWeightedMap<Integer> colorMapping`
- `JsonElement colorsElement`
- `int i`
- `int index`
- `int index`
- `int index`
- `String key`
- `String key`
- `String key`
- `JsonArray names`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public EnvironmentContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `for(int i = 0; i < names.size()`
- **ctor** `get("Names")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **ctor** `getIndex(key)`
- **method** `new IllegalArgumentException("Could not find names. Keyword: Names")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `EnvironmentContainer.EnvironmentContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadIdMapping()`
- **method** `IWeightedMap<Integer> loadIdMapping()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_

