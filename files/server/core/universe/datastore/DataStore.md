# server/core/universe/datastore/DataStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/datastore/DataStore.java`

## Types

### interface `DataStore`

```java
public interface DataStore
```

#### Fields

- `throws IOException`
- `throws IOException`
- `throws IOException`
- `T> object2ObjectOpenHashMap`
- `T value`

#### Methods / Constructors

- **method** `BuilderCodec<T> getCodec()`
- **method** `List<String> list()`
- **method** `T load(String paramString)`
- **ctor** `load(id)`
- **method** `T> loadAll()`
- **method** `new Object2ObjectOpenHashMap()`
- **ctor** `put(id, value)`
- **method** `void remove(String paramString)`
- **ctor** `remove(id)`
- **method** `void removeAll()`  
  _default_
- **method** `void save(String paramString, T paramT)`
- **method** `void saveAll(@Nonnull Map<String, T> objectsToSave)`  
  _default_

