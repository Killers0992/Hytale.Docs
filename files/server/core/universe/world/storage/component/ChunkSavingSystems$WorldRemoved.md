# server/core/universe/world/storage/component/ChunkSavingSystems$WorldRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkSavingSystems$WorldRemoved.java`

## Types

### class `WorldRemoved`

```java
public class WorldRemoved extends StoreSystem<ChunkStore> /* */
```

#### Fields

- `ChunkSavingSystems.Data data`
- `Set<Dependency<ChunkStore>> dependencies`  
  _final_
- `IWorldGen generator`
- `World world`

#### Methods / Constructors

- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getGenerator()`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getWorld()`
- **ctor** `if(generator != null)`
- **ctor** `join()`
- **ctor** `log("Shutting down chunk generator...")`
- **ctor** `log("This world has opted to disable chunk saving so it will not be saved on shutdown")`
- **ctor** `log("Saving Chunks...")`
- **ctor** `log("Done Saving Chunks!")`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `set(0)`
- **ctor** `set(0)`
- **ctor** `shutdown()`

