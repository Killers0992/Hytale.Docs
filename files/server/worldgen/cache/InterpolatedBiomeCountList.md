# server/worldgen/cache/InterpolatedBiomeCountList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cache/InterpolatedBiomeCountList.java`

## Types

### class `InterpolatedBiomeCountList`

```java
public class InterpolatedBiomeCountList
```

#### Fields

- `Biome biome`
- `Biome biome`
- `Biome biome`  
  _final_
- `int biomeId`
- `IntList biomeIds`  
  _final_
- `Biome center`  
  _private_
- `int count`  
  _public_
- `double heightNoise`  
  _public_
- `double heightThresholdContext`  
  _public_
- `BiomeCountResult r`
- `Int2ObjectMap<BiomeCountResult> results`  
  _final_

#### Methods / Constructors

- **method** `void add(@Nonnull ZoneBiomeResult result, int distance2)`  
  _public_
- **ctor** `add(biomeId)`
- **ctor** `add(r.heightNoise, result.heightmapNoise, r.count)`
- **method** `public BiomeCountResult(@Nonnull Biome biome, double heightThresholdContext, double heightNoise)`
- **method** `BiomeCountResult get(@Nonnull Biome biome)`  
  _public_
- **method** `BiomeCountResult get(int index)`  
  _public_
- **ctor** `get(index)`
- **ctor** `get(biomeId)`
- **ctor** `getBiome()`
- **ctor** `getBiome()`
- **method** `IntList getBiomeIds()`  
  _public_
- **ctor** `getId()`
- **ctor** `if(r == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new IntArrayList()`
- **method** `void setCenter(@Nonnull ZoneBiomeResult result)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `BiomeCountResult`

```java
static class BiomeCountResult
```

#### Fields

- `Biome biome`  
  _final_
- `int count`  
  _public_
- `double heightNoise`  
  _public_
- `double heightThresholdContext`  
  _public_

#### Methods / Constructors

- **method** `public BiomeCountResult(@Nonnull Biome biome, double heightThresholdContext, double heightNoise)`
- **method** `String toString()`  
  _public_

