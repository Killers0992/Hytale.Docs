# server/core/universe/world/path/WorldPathConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/path/WorldPathConfig.java`

## Types

### class `WorldPathConfig`

```java
public class WorldPathConfig
```

#### Fields

- `BsonValue bsonValue`
- `BuilderCodec<WorldPathConfig> CODEC`  
  _final_
- `WorldPathConfig config`
- `WorldPathChangedEvent> dispatcher`
- `Path oldPath`
- `Path path`
- `WorldPath> paths`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `catch(IOException iOException)`
- **ctor** `dispatchFor(WorldPathChangedEvent.class)`
- **ctor** `encode(this)`
- **ctor** `get(name)`
- **method** `WorldPath getPath(String name)`  
  _public_
- **method** `WorldPath> getPaths()`
- **method** `CompletableFuture<WorldPathConfig> load(World world)`  
  _static_
- **ctor** `move(oldPath, path, new java.nio.file.CopyOption[0])`
- **method** `WorldPath putPath(@Nonnull WorldPath worldPath)`  
  _public_
- **ctor** `remove(path)`
- **method** `WorldPath removePath(String path)`  
  _public_
- **ctor** `requireNonNull(worldPath)`
- **ctor** `requireNonNull(path)`
- **ctor** `resolve("paths.bson")`
- **ctor** `resolve("paths.json")`
- **method** `CompletableFuture<Void> save(World world)`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `unmodifiableMap(this.paths)`
- **method** `new WorldPathConfig()`

