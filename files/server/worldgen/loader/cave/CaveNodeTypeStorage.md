# server/worldgen/loader/cave/CaveNodeTypeStorage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveNodeTypeStorage.java`

## Types

### class `CaveNodeTypeStorage`

```java
public class CaveNodeTypeStorage
```

#### Fields

- `Path caveFolder`  
  _final_
- `JsonObject caveNodeJson`
- `CaveNodeType caveNodeType`
- `return caveNodeType`
- `CaveNodeType caveNodeType`
- `return caveNodeType`
- `CaveNodeType> caveNodeTypes`
- `Path dataFolder`  
  _final_
- `String ERROR_ALREADY_ADDED`  
  _final_
- `String ERROR_LOADING_CAVE_NODE_TYPE`  
  _final_
- `Path file`
- `String FILE_SUFFIX`  
  _final_
- `JsonReader reader`
- `SeedString<SeedStringResource> seed`  
  _final_
- `throw throwable`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **method** `void add(String name, CaveNodeType caveNodeType)`  
  _public_
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **method** `public CaveNodeTypeStorage(SeedString<SeedStringResource> seed, Path dataFolder, Path caveFolder, ZoneFileContext zoneContext)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `get(name)`
- **ctor** `getAsJsonObject()`
- **ctor** `getCaveNodeType(name)`
- **method** `CaveNodeType getCaveNodeType(String name)`  
  _public_
- **method** `CaveNodeType getOrLoadCaveNodeType(@Nonnull String name)`  
  _public_
- **method** `SeedString<SeedStringResource> getSeed()`  
  _public_
- **ctor** `if(caveNodeType == null)`
- **ctor** `load()`
- **ctor** `loadCaveNodeType(name)`
- **method** `CaveNodeType loadCaveNodeType(@Nonnull String name)`  
  _public_
- **ctor** `put(name, caveNodeType)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ALREADY_ADDED`  
  _final_
- `String ERROR_LOADING_CAVE_NODE_TYPE`  
  _final_
- `String FILE_SUFFIX`  
  _final_

