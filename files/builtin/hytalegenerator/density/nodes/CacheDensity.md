# builtin/hytalegenerator/density/nodes/CacheDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/CacheDensity.java`

## Types

### class `CacheDensity`

```java
public class CacheDensity extends Density
```

#### Fields

- `Cache cache`
- `Density input`  
  _private_
- `Vector3d position`
- `WorkerIndexer.Data<Cache> threadData`  
  _final_
- `double value`

#### Methods / Constructors

- **ctor** `assign(context.position)`
- **method** `public CacheDensity(@Nonnull Density input, int threadCount)`
- **ctor** `Data(threadCount, Cache::new)`
- **ctor** `get(context.workerId)`
- **ctor** `if(cache.position == null)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d()`

### class `Cache`

```java
static class Cache
```

#### Fields

- `Vector3d position`
- `double value`

