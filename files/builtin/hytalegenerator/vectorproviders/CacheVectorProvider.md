# builtin/hytalegenerator/vectorproviders/CacheVectorProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/vectorproviders/CacheVectorProvider.java`

## Types

### class `CacheVectorProvider`

```java
public class CacheVectorProvider extends VectorProvider
```

#### Fields

- `Cache cache`
- `Vector3d position`
- `WorkerIndexer.Data<Cache> threadData`  
  _final_
- `Vector3d value`
- `VectorProvider vectorProvider`  
  _final_

#### Methods / Constructors

- **ctor** `assign(context.position)`
- **method** `public CacheVectorProvider(@Nonnull VectorProvider vectorProvider, int threadCount)`
- **ctor** `Data(threadCount, Cache::new)`
- **ctor** `get(context.workerId)`
- **ctor** `if(threadCount <= 0)`
- **ctor** `if(cache.position == null)`
- **method** `new IllegalArgumentException("threadCount must be greater than 0")`
- **method** `Vector3d process(@Nonnull VectorProvider.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `new Vector3d()`

### class `Cache`

```java
static class Cache
```

#### Fields

- `Vector3d position`
- `Vector3d value`

