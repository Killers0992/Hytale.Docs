# server/core/universe/world/storage/ChunkStore$ChunkLoaderSaverSetupSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/ChunkStore$ChunkLoaderSaverSetupSystem.java`

## Types

### class `ChunkLoaderSaverSetupSystem`

```java
public class ChunkLoaderSaverSetupSystem extends StoreSystem<ChunkStore> /* */
```

#### Fields

- `IChunkStorageProvider chunkStorageProvider`
- `ChunkStore data`
- `ChunkStore data`
- `IChunkLoader oldLoader`
- `IChunkSaver oldSaver`
- `World world`

#### Methods / Constructors

- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `getChunkStorageProvider()`
- **ctor** `getExternalData()`
- **ctor** `getExternalData()`
- **method** `SystemGroup<ChunkStore> getGroup()`  
  _public_
- **ctor** `getLoader(store)`
- **ctor** `getSaver(store)`
- **ctor** `getWorld()`
- **ctor** `if(data.loader != null)`
- **ctor** `if(data.saver != null)`
- **ctor** `log("Failed to close storage!")`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `sneakyThrow(e)`

