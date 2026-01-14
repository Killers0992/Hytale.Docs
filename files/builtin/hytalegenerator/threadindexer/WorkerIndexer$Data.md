# builtin/hytalegenerator/threadindexer/WorkerIndexer$Data.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/threadindexer/WorkerIndexer$Data.java`

## Types

### class `Data`

```java
public class Data
```

#### Fields

- `T[] data`  
  _private_
- `Supplier<T> initialize`  
  _private_

#### Methods / Constructors

- **method** `public Data(int size, @Nonnull Supplier<T> initialize)`
- **method** `T get(@Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `get()`
- **ctor** `if(this.data[id.id] == null)`
- **method** `boolean isValid(@Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `return(id != null && id.id < this.data.length && id.id >= 0)`

