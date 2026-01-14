# server/worldgen/loader/container/TintContainerJsonLoader$TintContainerEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/TintContainerJsonLoader$TintContainerEntryJsonLoader.java`

## Types

### class `TintContainerEntryJsonLoader`

```java
public class TintContainerEntryJsonLoader extends JsonLoader<SeedStringResource, TintContainer.TintContainerEntry> /* */
```

#### Fields

- `WeightedMap.Builder<Integer> builder`
- `int color`
- `int color`
- `IWeightedMap<Integer> colorMapping`
- `JsonArray colors`
- `JsonElement colorsElement`
- `int i`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(int i = 0; i < colors.size()`
- **ctor** `get("Colors")`
- **ctor** `getAsDouble()`
- **ctor** `getAsJsonArray()`
- **method** `new IllegalArgumentException("Could not find colors. Keyword: Colors")`
- **method** `new IllegalArgumentException("Tint weights array size does not fit color array size.")`
- **method** `new IllegalArgumentException("Could not find value noise. Keyword: Noise")`
- **method** `TintContainer.TintContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadColorMapping()`
- **method** `IWeightedMap<Integer> loadColorMapping()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `NoiseProperty loadValueNoise()`  
  _protected_
- **method** `public TintContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`

