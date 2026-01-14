# builtin/hytalegenerator/density/nodes/MultiCacheDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/MultiCacheDensity.java`

## Types

### class `MultiCacheDensity`

```java
public class MultiCacheDensity extends Density
```

#### Fields

- `Cache cache`
- `MultiCacheDensity.Entry[] entries`
- `MultiCacheDensity.Entry entry`
- `return entry`
- `int i`
- `int index`
- `Density input`  
  _private_
- `Entry matchingEntry`
- `return null`
- `int oldestIndex`
- `Vector3d position`
- `< size`
- `int startIndex`
- `WorkerIndexer.Data<Cache> threadData`  
  _final_
- `double value`

#### Methods / Constructors

- **ctor** `assign(context.position)`
- **ctor** `Cache(int size)`
- **ctor** `Entry()`
- **ctor** `Entry()`
- **ctor** `find(context.position)`
- **method** `MultiCacheDensity.Entry find(@Nonnull Vector3d position)`
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `get(context.workerId)`
- **ctor** `getNext()`
- **method** `MultiCacheDensity.Entry getNext()`
- **ctor** `if(matchingEntry == null)`
- **ctor** `if(matchingEntry.position == null)`
- **method** `public MultiCacheDensity(@Nonnull Density input, int threadCount, int capacity)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d()`
- **ctor** `while(index != startIndex)`

### class `Cache`

```java
static class Cache
```

#### Fields

- `MultiCacheDensity.Entry[] entries`
- `MultiCacheDensity.Entry entry`
- `return entry`
- `int i`
- `int index`
- `return null`
- `int oldestIndex`
- `< size`
- `int startIndex`

#### Methods / Constructors

- **ctor** `Cache(int size)`
- **ctor** `Entry()`
- **method** `MultiCacheDensity.Entry find(@Nonnull Vector3d position)`
- **ctor** `for(int i = 0; i < size; i++)`
- **method** `MultiCacheDensity.Entry getNext()`
- **ctor** `while(index != startIndex)`

### class `Entry`

```java
static class Entry
```

#### Fields

- `Vector3d position`
- `double value`

#### Methods / Constructors

- **ctor** `Entry()`

