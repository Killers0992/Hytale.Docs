# server/core/universe/world/worldgen/WorldGenTimingsCollector.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/WorldGenTimingsCollector.java`

## Types

### class `WorldGenTimingsCollector`

```java
public class WorldGenTimingsCollector
```

#### Fields

- `int BLOCKS`  
  _final_
- `int CAVES`  
  _final_
- `AtomicLong chunkCounter`  
  _final_
- `int CHUNKS`  
  _final_
- `long count`
- `long count`
- `AtomicLongArray counts`  
  _final_
- `MetricsRegistry<WorldGenTimingsCollector> METRICS_REGISTRY`  
  _final_
- `double NANOS_TO_SECONDS`  
  _final_
- `int PREFABS`  
  _final_
- `int PREPARE`  
  _final_
- `long sum`
- `long sum`
- `ThreadPoolExecutor threadPoolExecutor`  
  _final_
- `AtomicLongArray times`  
  _final_
- `int WARMUP`  
  _final_
- `double WARMUP_VALUE`  
  _final_
- `int ZONE_BIOME_RESULT`  
  _final_

#### Methods / Constructors

- **method** `return addAndGet(0, nanos)`
- **method** `return addAndGet(1, nanos)`
- **method** `return addAndGet(2, nanos)`
- **method** `return addAndGet(3, nanos)`
- **method** `return addAndGet(4, nanos)`
- **method** `return addAndGet(5, nanos)`
- **method** `double addAndGet(int index, long nanos)`  
  _protected_
- **ctor** `addAndGet(index, nanos)`
- **method** `new AtomicLong()`
- **method** `new AtomicLongArray(6)`
- **method** `new AtomicLongArray(6)`
- **method** `double blocksGeneration()`  
  _public_
- **method** `double caveGeneration()`  
  _public_
- **method** `return get(1)`
- **method** `return get(2)`
- **method** `return get(3)`
- **method** `return get(4)`
- **method** `return get(5)`
- **ctor** `get()`
- **method** `return get(0)`
- **method** `double get(int index)`  
  _protected_
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `getActiveCount()`
- **method** `return getAvgSeconds(sum, count)`
- **method** `return getAvgSeconds(sum, count)`
- **method** `double getAvgSeconds(long nanos, long count)`  
  _static_
- **method** `long getChunkCounter()`  
  _public_
- **method** `double getChunkTime()`  
  _public_
- **method** `int getGeneratingCount()`  
  _public_
- **method** `int getQueueLength()`  
  _public_
- **method** `double getWarmupValue()`  
  _public_
- **ctor** `incrementAndGet(index)`
- **method** `double prefabGeneration()`  
  _public_
- **method** `double prepare()`  
  _public_
- **method** `double reportBlocksGeneration(long nanos)`  
  _public_
- **method** `double reportCaveGeneration(long nanos)`  
  _public_
- **method** `double reportChunk(long nanos)`  
  _public_
- **method** `double reportPrefabGeneration(long nanos)`  
  _public_
- **method** `double reportPrepare(long nanos)`  
  _public_
- **method** `double reportZoneBiomeResult(long nanos)`  
  _public_
- **ctor** `size()`
- **method** `String toString()`  
  _public_
- **method** `public WorldGenTimingsCollector(ThreadPoolExecutor threadPoolExecutor)`
- **method** `double zoneBiomeResult()`  
  _public_

