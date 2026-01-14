# server/core/universe/world/storage/component/ChunkSavingSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkSavingSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends TickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */
```

#### Fields

- `WorldChunk chunk`
- `ChunkSavingSystems.Data data`
- `Holder<ChunkStore> holder`
- `int i`
- `int parallelSaves`
- `< parallelSaves`
- `Ref<ChunkStore> reference`
- `IChunkSaver saver`
- `World world`

#### Methods / Constructors

- **ctor** `consumeNeedsSaving()`
- **ctor** `copySerializableEntity(reference)`
- **ctor** `for(int i = 0; i < parallelSaves; i++)`
- **ctor** `forEachChunk(ChunkSavingSystems.QUERY, ChunkSavingSystems::tryQueueSync)`
- **ctor** `getAndIncrement()`
- **ctor** `getComponent(reference, ChunkSavingSystems.WORLD_CHUNK_COMPONENT_TYPE)`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getParallelism()`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getSaver()`
- **ctor** `getWorld()`
- **ctor** `if(throwable != null)`
- **ctor** `lastSet()`
- **ctor** `log("Chunk reference in queue is for a chunk that has been removed!")`
- **ctor** `poll()`
- **ctor** `removeIf(CompletableFuture::isDone)`
- **ctor** `setFlag(ChunkFlag.ON_DISK, true)`
- **ctor** `setSaving(true)`
- **ctor** `setSaving(false)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_

