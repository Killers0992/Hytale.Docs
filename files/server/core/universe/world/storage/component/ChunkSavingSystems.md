# server/core/universe/world/storage/component/ChunkSavingSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkSavingSystems.java`

## Types

### class `ChunkSavingSystems`

```java
public class ChunkSavingSystems
```

#### Fields

- `WorldChunk chunk`
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `List<CompletableFuture<Void>> chunkSavingFutures`  
  _final_
- `ChunkStore chunkStore`
- `ChunkSavingSystems.Data data`
- `Data data`
- `ChunkSavingSystems.Data data`
- `Data data`
- `Set<Dependency<ChunkStore>> dependencies`  
  _final_
- `ChunkSaveEvent event`
- `ChunkSaveEvent event`
- `return false`
- `CompletableFuture<Void> future`
- `IWorldGen generator`
- `Holder<ChunkStore> holder`
- `Holder<ChunkStore> holder`
- `int i`
- `int index`
- `int index`
- `boolean isSaving`  
  _public_
- `HytaleLogger logger`
- `HytaleLogger LOGGER`  
  _final_
- `return null`
- `int parallelSaves`
- `< parallelSaves`
- `Query<ChunkStore> QUERY`  
  _final_
- `Deque<Ref<ChunkStore>> queue`  
  _final_
- `float QUEUE_UPDATE_INTERVAL`  
  _final_
- `Ref<ChunkStore> reference`
- `Ref<ChunkStore> reference`
- `Ref<ChunkStore> reference`
- `return reference`
- `AtomicInteger savedCount`  
  _final_
- `IChunkSaver saver`
- `IChunkSaver saver`
- `Set<Ref<ChunkStore>> set`  
  _final_
- `Store<ChunkStore> store`
- `float time`  
  _private_
- `AtomicInteger toSaveTotal`  
  _final_
- `return true`
- `World world`
- `World world`
- `World world`
- `WorldChunk> WORLD_CHUNK_COMPONENT_TYPE`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `add(future)`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `boolean checkTimer(float dt)`  
  _public_
- **method** `new ChunkSaveEvent(worldChunkComponent)`
- **method** `new ChunkSaveEvent(worldChunkComponent)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearSaveQueue()`  
  _public_
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **ctor** `consumeNeedsSaving()`
- **ctor** `consumeNeedsSaving()`
- **ctor** `copySerializableEntity(reference)`
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `for(int i = 0; i < parallelSaves; i++)`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **ctor** `forEachChunk(ChunkSavingSystems.QUERY, ChunkSavingSystems::tryQueueSync)`
- **ctor** `forEnclosingClass()`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **ctor** `getComponent(reference, ChunkSavingSystems.WORLD_CHUNK_COMPONENT_TYPE)`
- **ctor** `getComponent(index, WORLD_CHUNK_COMPONENT_TYPE)`
- **ctor** `getComponent(index, WORLD_CHUNK_COMPONENT_TYPE)`
- **ctor** `getComponent(reference, WORLD_CHUNK_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getExternalData()`
- **ctor** `getGenerator()`
- **ctor** `getLogger()`
- **ctor** `getParallelism()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getResource(ChunkStore.SAVE_RESOURCE)`
- **ctor** `getSaver()`
- **ctor** `getSaver()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(generator != null)`
- **ctor** `if(throwable != null)`
- **ctor** `if(throwable != null)`
- **ctor** `if(report)`
- **ctor** `if(this.time <= 0.0F)`
- **ctor** `join()`
- **ctor** `lastSet()`
- **ctor** `log("Shutting down chunk generator...")`
- **ctor** `log("This world has opted to disable chunk saving so it will not be saved on shutdown")`
- **ctor** `log("Saving Chunks...")`
- **ctor** `log("Done Saving Chunks!")`
- **ctor** `log("Queuing Chunks...")`
- **ctor** `log("Saving All Chunks...")`
- **ctor** `log("Waiting for Saving Chunks...")`
- **ctor** `log("Chunk reference in queue is for a chunk that has been removed!")`
- **ctor** `log("Chunk reference in queue is for a chunk that has been removed!")`
- **ctor** `newKeySet()`
- **method** `new ObjectArrayList()`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `poll()`
- **method** `Ref<ChunkStore> poll()`  
  _public_
- **ctor** `poll()`
- **ctor** `push(chunkRef)`
- **ctor** `push(chunkRef)`
- **method** `void push(@Nonnull Ref<ChunkStore> reference)`  
  _public_
- **ctor** `push(reference)`
- **ctor** `remove(reference)`
- **ctor** `removeIf(CompletableFuture::isDone)`
- **ctor** `saveChunk(reference, data, true, store)`
- **method** `void saveChunk(@Nonnull Ref<ChunkStore> reference, @Nonnull Data data, boolean report, @Nonnull Store<ChunkStore> store)`  
  _static_
- **method** `CompletableFuture<Void> saveChunksInWorld(@Nonnull Store<ChunkStore> store)`  
  _static_
- **ctor** `set(0)`
- **ctor** `set(0)`
- **ctor** `setFlag(ChunkFlag.ON_DISK, true)`
- **ctor** `setFlag(ChunkFlag.ON_DISK, true)`
- **ctor** `setSaving(true)`
- **ctor** `setSaving(false)`
- **ctor** `shutdown()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `toHolder()`
- **method** `void tryQueue(int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store)`  
  _static_
- **method** `void tryQueueSync(@Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _static_
- **ctor** `waitForSavingChunks()`
- **method** `CompletableFuture<Void> waitForSavingChunks()`  
  _public_

### class `WorldRemoved`

```java
static class WorldRemoved extends StoreSystem<ChunkStore> /* */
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

### class `Ticking`

```java
static class Ticking extends TickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */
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

### class `Data`

```java
static class Data implements Resource<ChunkStore> /* */
```

#### Fields

- `List<CompletableFuture<Void>> chunkSavingFutures`  
  _final_
- `return false`
- `boolean isSaving`  
  _public_
- `return null`
- `Deque<Ref<ChunkStore>> queue`  
  _final_
- `float QUEUE_UPDATE_INTERVAL`  
  _final_
- `Ref<ChunkStore> reference`
- `return reference`
- `AtomicInteger savedCount`  
  _final_
- `Set<Ref<ChunkStore>> set`  
  _final_
- `float time`  
  _private_
- `AtomicInteger toSaveTotal`  
  _final_
- `return true`

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **method** `boolean checkTimer(float dt)`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearSaveQueue()`  
  _public_
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `if(this.time <= 0.0F)`
- **ctor** `newKeySet()`
- **method** `new ObjectArrayList()`
- **method** `Ref<ChunkStore> poll()`  
  _public_
- **ctor** `poll()`
- **method** `void push(@Nonnull Ref<ChunkStore> reference)`  
  _public_
- **ctor** `push(reference)`
- **ctor** `remove(reference)`
- **method** `CompletableFuture<Void> waitForSavingChunks()`  
  _public_

