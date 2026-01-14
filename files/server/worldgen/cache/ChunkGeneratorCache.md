# server/worldgen/cache/ChunkGeneratorCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cache/ChunkGeneratorCache.java`

## Types

### class `ChunkGeneratorCache`

```java
public class ChunkGeneratorCache
```

#### Fields

- `BiomeCountFunction biomeCountFunction`  
  _final_
- `CoreDataCacheEntry> cache`
- `int CONCURRENCY_LEVEL`  
  _final_
- `long coord`
- `CoreDataCacheEntry entry`
- `CoreDataCacheEntry entry`
- `HeightFunction heightFunction`  
  _final_
- `HeightNoiseFunction heightNoiseFunction`  
  _final_
- `ObjectPool<CoordinateCache.CoordinateKey> keyPool`  
  _final_
- `InterpolatedBiomeCountList list`
- `int seed`
- `int x`
- `int z`
- `ZoneBiomeResultFunction zoneBiomeResultFunction`  
  _final_

#### Methods / Constructors

- **ctor** `apply(key)`
- **method** `public ChunkGeneratorCache(ZoneBiomeResultFunction zoneBiomeResultFunction, BiomeCountFunction biomeCountFunction, HeightFunction heightFunction, HeightNoiseFunction heightNoiseFunction, int maxSize, long expireAfterSeconds)`
- **ctor** `compute(seed, x, z, list)`
- **ctor** `compute(seed, x, z)`
- **ctor** `compute(entry.biomeCountList)`
- **method** `ZoneBiomeResult compute(int param1Int1, int param1Int2, int param1Int3)`
- **method** `void compute(int param1Int1, int param1Int2, int param1Int3, InterpolatedBiomeCountList param1InterpolatedBiomeCountList)`
- **method** `int compute(int param1Int1, int param1Int2, int param1Int3)`
- **method** `double compute(InterpolatedBiomeCountList param1InterpolatedBiomeCountList)`
- **method** `CoordinateCache.CoordinateKey computeKey(CoordinateCache.CoordinateKey key)`  
  _final_
- **method** `CoreDataCacheEntry computeValue(@Nonnull CoordinateCache.CoordinateKey key)`  
  _final_
- **method** `new ConcurrentSizedTimeoutCache(maxSize, CONCURRENCY_LEVEL, expireAfterSeconds, TimeUnit.SECONDS, this::computeKey, this::computeValue, this::destroyEntry)`
- **ctor** `coord()`
- **method** `void destroyEntry(CoordinateCache.CoordinateKey key, CoreDataCacheEntry value)`  
  _final_
- **ctor** `ensureBiomeCountList(seed, x, z, entry)`
- **method** `void ensureBiomeCountList(int seed, int x, int z, @Nonnull CoreDataCacheEntry entry)`  
  _public_
- **ctor** `ensureBiomeCountList(seed, x, z, entry)`
- **ctor** `ensureHeight(seed, x, z, entry)`
- **method** `void ensureHeight(int seed, int x, int z, @Nonnull CoreDataCacheEntry entry)`  
  _public_
- **method** `void ensureHeightNoise(int seed, int x, int z, @Nonnull CoreDataCacheEntry entry)`  
  _public_
- **method** `CoreDataCacheEntry get(int seed, int x, int z)`  
  _public_
- **ctor** `get(seed, x, z)`
- **ctor** `get(seed, x, z)`
- **method** `InterpolatedBiomeCountList getBiomeCountResult(int seed, int x, int z)`  
  _public_
- **method** `int getHeight(int seed, int x, int z)`  
  _public_
- **method** `ZoneBiomeResult getZoneBiomeResult(int seed, int x, int z)`  
  _public_
- **ctor** `if(entry.biomeCountList == null)`
- **ctor** `if(entry.height == -1)`
- **ctor** `if(entry.heightNoise == Double.NEGATIVE_INFINITY)`
- **method** `new InterpolatedBiomeCountList()`
- **method** `CoordinateCache.CoordinateKey localKey()`  
  _static_
- **ctor** `max(1, ChunkGenerator.POOL_SIZE / 2)`
- **method** `new ObjectPool(maxSize, CoordinateKey::new)`
- **method** `void putHeight(int seed, int x, int z, int height)`  
  _public_
- **ctor** `recycle(key)`
- **ctor** `seed()`
- **ctor** `xOfChunkIndex(coord)`
- **ctor** `zOfChunkIndex(coord)`

### interface `ZoneBiomeResultFunction`

```java
static interface ZoneBiomeResultFunction
```

#### Methods / Constructors

- **method** `ZoneBiomeResult compute(int param1Int1, int param1Int2, int param1Int3)`

### interface `BiomeCountFunction`

```java
static interface BiomeCountFunction
```

#### Methods / Constructors

- **method** `void compute(int param1Int1, int param1Int2, int param1Int3, InterpolatedBiomeCountList param1InterpolatedBiomeCountList)`

### interface `HeightFunction`

```java
static interface HeightFunction
```

#### Methods / Constructors

- **method** `int compute(int param1Int1, int param1Int2, int param1Int3)`

### interface `HeightNoiseFunction`

```java
static interface HeightNoiseFunction
```

#### Methods / Constructors

- **method** `double compute(InterpolatedBiomeCountList param1InterpolatedBiomeCountList)`

