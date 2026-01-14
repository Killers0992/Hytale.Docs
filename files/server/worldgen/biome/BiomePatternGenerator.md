# server/worldgen/biome/BiomePatternGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/biome/BiomePatternGenerator.java`

## Types

### class `BiomePatternGenerator`

```java
public class BiomePatternGenerator
```

#### Fields

- `Biome[] biomes`  
  _final_
- `ResultBuffer.ResultBuffer2d buf`
- `CustomBiome customBiome`
- `return customBiome`
- `CustomBiomeGenerator customBiomeGenerator`
- `CustomBiome[] customBiomes`  
  _final_
- `int extents`  
  _final_
- `int maxExtent`
- `return maxExtent`
- `int n`
- `return null`
- `int parentBiomeIndex`
- `TileBiome parentResult`
- `IPointGenerator pointGenerator`  
  _final_
- `IWeightedMap<TileBiome> tileBiomes`  
  _final_

#### Methods / Constructors

- **method** `public BiomePatternGenerator(IPointGenerator pointGenerator, @Nonnull IWeightedMap<TileBiome> tileBiomes, @Nonnull CustomBiome[] customBiomes)`
- **ctor** `for(CustomBiome customBiome : this.customBiomes)`
- **ctor** `for(Biome biome : biomes)`
- **method** `Biome generateBiomeAt(@Nonnull ZoneGeneratorResult zoneResult, int seed, int x, int z)`  
  _public_
- **method** `TileBiome getBiome(int seed, int x, int z)`  
  _public_
- **ctor** `getBiome(seed, x, z)`
- **method** `TileBiome getBiomeDirect(int seed, int x, int z)`  
  _public_
- **method** `double getBiomeIndex(int seed, int x, int z)`  
  _protected_
- **method** `Biome[] getBiomes()`  
  _public_
- **ctor** `getCustomBiomeAt(seed, x, z, zoneResult, parentResult)`
- **method** `CustomBiome getCustomBiomeAt(int seed, double x, double z, @Nonnull ZoneGeneratorResult zoneResult, @Nonnull Biome parentResult)`  
  _public_
- **ctor** `getCustomBiomeGenerator()`
- **method** `CustomBiome[] getCustomBiomes()`  
  _public_
- **ctor** `getExtents(this.biomes)`
- **method** `int getExtents()`  
  _public_
- **method** `int getExtents(@Nonnull Biome[] biomes)`  
  _static_
- **ctor** `getId()`
- **ctor** `if(this.customBiomes.length > 0)`
- **ctor** `nearest2D(seed, x, z)`
- **ctor** `random(seed, buf.ix, buf.iy)`
- **ctor** `requireNonNullElse(customBiome, parentResult)`
- **method** `String toString()`  
  _public_

