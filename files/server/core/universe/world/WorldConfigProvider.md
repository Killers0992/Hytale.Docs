# server/core/universe/world/WorldConfigProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/WorldConfigProvider.java`

## Types

### interface `WorldConfigProvider`

```java
public interface WorldConfigProvider
```

#### Fields

- `Path oldPath`
- `Path path`

#### Methods / Constructors

- **ctor** `catch(IOException iOException)`
- **method** `CompletableFuture<WorldConfig> load(@Nonnull Path savePath, String name)`  
  _default_
- **ctor** `load(path)`
- **ctor** `move(oldPath, path, new java.nio.file.CopyOption[0])`
- **ctor** `resolve("config.bson")`
- **ctor** `resolve("config.json")`
- **method** `CompletableFuture<Void> save(@Nonnull Path savePath, WorldConfig config, World world)`  
  _default_

### class `Default`

```java
static class Default implements WorldConfigProvider
```

