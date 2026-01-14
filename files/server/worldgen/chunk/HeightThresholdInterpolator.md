# server/worldgen/chunk/HeightThresholdInterpolator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/HeightThresholdInterpolator.java`

## Types

### class `HeightThresholdInterpolator`

```java
public class HeightThresholdInterpolator
```

#### Fields

- `ZoneBiomeResult biomeResult`
- `ZoneBiomeResult center`
- `int cz`
- `int cz`
- `int distance2`
- `CoreDataCacheEntry[] entries`  
  _final_
- `CoreDataCacheEntry entry`
- `CoreDataCacheEntry entry`
- `ChunkGeneratorExecution execution`  
  _final_
- `ChunkGenerator generator`
- `int ix`
- `int iz`
- `InterpolatedBiomeCountList list`
- `int MAX_RADIUS`  
  _final_
- `int MAX_RADIUS2`  
  _final_
- `< mx`
- `< mz`
- `int radius`  
  _final_
- `int radius`
- `int radius2`
- `InterpolatedBiomeCountList.BiomeCountResult result`
- `int size`  
  _final_
- `return this`
- `int totalSize`  
  _final_

#### Methods / Constructors

- **ctor** `add(biomeResult, distance2)`
- **ctor** `for(cx = -this.radius, mx = this.size + this.radius; cx < mx; cx++)`
- **ctor** `for(int cz = -this.radius, mz = this.size + this.radius; cz < mz; cz++)`
- **ctor** `for(cx = 0; cx < this.size; cx++)`
- **ctor** `for(int cz = 0; cz < this.size; cz++)`
- **ctor** `for(int ix = -radius; ix <= radius; ix++)`
- **ctor** `for(int iz = -radius; iz <= radius; iz++)`
- **ctor** `generateInterpolatedBiomeCountAt(cx, cz, list)`
- **method** `void generateInterpolatedBiomeCountAt(int cx, int cz, @Nonnull InterpolatedBiomeCountList biomeCountList)`  
  _public_
- **ctor** `generateInterpolatedHeightNoise(entry.biomeCountList)`
- **ctor** `generateInterpolatedThreshold(seed, x, z, y, entry.biomeCountList)`
- **ctor** `getChunkGenerator()`
- **method** `CoreDataCacheEntry[] getEntries()`  
  _public_
- **method** `double getHeightNoise(int cx, int cz)`  
  _public_
- **method** `float getHeightThreshold(int seed, int x, int z, int y)`  
  _public_
- **method** `int getHighestNonZero(int cx, int cz)`  
  _public_
- **method** `int getLowestNonOne(int cx, int cz)`  
  _public_
- **ctor** `getRadius()`
- **method** `public HeightThresholdInterpolator(ChunkGeneratorExecution execution)`
- **ctor** `if(entry.biomeCountList == null)`
- **ctor** `if(entry.heightNoise == Double.NEGATIVE_INFINITY)`
- **ctor** `if(ix != 0 || iz != 0)`
- **ctor** `if(distance2 <= radius2)`
- **method** `int indexLocal(int x, int z)`  
  _protected_
- **method** `new InterpolatedBiomeCountList()`
- **method** `return interpolateHeightThreshold(seed, x, z, y)`
- **method** `float interpolateHeightThreshold(int seed, int x, int z, int y)`  
  _private_
- **method** `HeightThresholdInterpolator populate(int seed)`  
  _public_
- **ctor** `setCenter(center)`
- **method** `void setTableEntry(int cx, int cz, CoreDataCacheEntry entry)`  
  _protected_
- **ctor** `tableEntry(cx, cz)`
- **method** `CoreDataCacheEntry tableEntry(int cx, int cz)`  
  _protected_
- **method** `ZoneBiomeResult zoneBiomeResult(int cx, int cz)`  
  _protected_

