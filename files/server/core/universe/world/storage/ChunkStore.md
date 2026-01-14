# server/core/universe/world/storage/ChunkStore.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/ChunkStore.java`

## Types

### class `ChunkStore`

```java
public class ChunkStore implements WorldProvider
```

#### Fields

- `BlockChunk blockChunk`
- `ChunkColumn chunkColumnComponent`
- `ChunkColumn chunkColumnComponent`
- `ChunkColumn chunkColumnComponent`
- `Long2ObjectConcurrentHashMap<ChunkLoadState> chunks`  
  _final_
- `ChunkLoadState chunkState`
- `ChunkLoadState chunkState`
- `ChunkLoadState chunkState`
- `ChunkLoadState chunkState`
- `ChunkLoadState chunkState`
- `ChunkLoadState chunkState`
- `IChunkStorageProvider chunkStorageProvider`
- `int count`
- `int count`
- `ChunkStore data`
- `ChunkStore data`
- `long diff`
- `long diff`
- `ChunkPreLoadProcessEvent> dispatcher`
- `long end`
- `long end`
- `Long2ObjectMap.Entry<ChunkLoadState> entry`
- `ChunkPreLoadProcessEvent event`
- `int failedCounter`  
  _private_
- `long failedWhen`  
  _private_
- `long FAILURE_BACKOFF_NANOS`  
  _final_
- `return false`
- `return false`
- `return false`
- `int flags`  
  _private_
- `CompletableFuture<Ref<ChunkStore>> future`
- `CompletableFuture<GeneratedChunk> future`
- `CompletableFuture<GeneratedChunk> future`
- `CompletableFuture<Ref<ChunkStore>> future`  
  _private_
- `IWorldGen generator`  
  _private_
- `CompletableFuture<Void> generatorLoaded`  
  _private_
- `boolean hasLoadingChunks`
- `return holder`
- `CodecKey<Holder<ChunkStore>> HOLDER_CODEC_KEY`  
  _final_
- `long index`
- `SystemGroup<ChunkStore> INIT_GROUP`  
  _final_
- `boolean isNew`
- `long l`
- `LoadFuturePacketDataQuerySystem> LOAD_FUTURE_PACKETS_DATA_QUERY_SYSTEM_TYPE`
- `LoadPacketDataQuerySystem> LOAD_PACKETS_DATA_QUERY_SYSTEM_TYPE`
- `IChunkLoader loader`  
  _private_
- `StampedLock lock`  
  _final_
- `HytaleLogger LOGGER`  
  _final_
- `long MAX_FAILURE_BACKOFF_NANOS`  
  _final_
- `MetricsRegistry<ChunkStore> METRICS_REGISTRY`  
  _final_
- `long nanosSince`
- `long nanosSince`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectIterator<Long2ObjectMap.Entry<ChunkLoadState>> objectIterator`
- `IChunkLoader oldLoader`
- `Ref<ChunkStore> oldReference`
- `IChunkSaver oldSaver`
- `WorldChunk oldWorldChunkComponent`
- `Ref<ChunkStore> ref`
- `return ref`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> reference`
- `return reference`
- `Ref<ChunkStore> reference`
- `Ref<ChunkStore> reference`
- `return reference`
- `return reference`
- `Ref<ChunkStore> reference`
- `return reference`
- `Ref<ChunkStore> reference`  
  _private_
- `ComponentRegistry<ChunkStore> REGISTRY`  
  _final_
- `ChunkSavingSystems.Data> SAVE_RESOURCE`
- `IChunkSaver saver`  
  _private_
- `int seed`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long stamp`
- `long start`
- `long start`
- `long start`
- `Store<ChunkStore> store`  
  _private_
- `Store<ChunkStore> store`
- `Throwable throwable`  
  _private_
- `AtomicInteger totalGeneratedChunksCount`  
  _final_
- `AtomicInteger totalLoadedChunksCount`  
  _final_
- `return true`
- `UnloadPacketDataQuerySystem> UNLOAD_PACKETS_DATA_QUERY_SYSTEM_TYPE`
- `ChunkUnloadingSystem.Data> UNLOAD_RESOURCE`
- `World world`  
  _final_
- `World world`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `int x`
- `int z`

#### Methods / Constructors

- **method** `Ref<ChunkStore> add(@Nonnull Holder<ChunkStore> holder)`  
  _private_
- **ctor** `add(holder)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **ctor** `addStore(this, resourceStorage, store -> this.store = store)`
- **method** `new AtomicInteger()`
- **method** `new AtomicInteger()`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IOException e)`
- **method** `public ChunkStore(@Nonnull World world)`
- **ctor** `clear()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `new CodecKey("ChunkHolder")`
- **ctor** `completedFuture(chunkState.reference)`
- **ctor** `completedFuture(reference)`
- **ctor** `completedFuture(reference)`
- **ctor** `completedFuture(reference)`
- **method** `new ComponentRegistry()`
- **ctor** `consumeTaskQueue()`
- **ctor** `consumeTaskQueue()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `debugAssertInTickingThread()`
- **ctor** `fail(throwable)`
- **ctor** `fail(throwable)`
- **ctor** `fail(throwable)`
- **method** `void fail(Throwable throwable)`  
  _private_
- **ctor** `forEnclosingClass()`
- **ctor** `generate(seed, index, x, z, null)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `getAndIncrement()`
- **ctor** `getAndIncrement()`
- **method** `T getChunkComponent(long index, @Nonnull ComponentType<ChunkStore, T> componentType)`
- **method** `LongSet getChunkIndexes()`  
  _public_
- **method** `Ref<ChunkStore> getChunkReference(long index)`  
  _public_
- **ctor** `getChunkReference(index)`
- **method** `CompletableFuture<Ref<ChunkStore>> getChunkReferenceAsync(long index)`  
  _public_
- **method** `return getChunkReferenceAsync(index, 0)`
- **method** `CompletableFuture<Ref<ChunkStore>> getChunkReferenceAsync(long index, int flags)`  
  _public_
- **method** `Ref<ChunkStore> getChunkSectionReference(int x, int y, int z)`  
  _public_
- **method** `Ref<ChunkStore> getChunkSectionReference(@Nonnull ComponentAccessor<ChunkStore> commandBuffer, int x, int y, int z)`  
  _public_
- **method** `CompletableFuture<Ref<ChunkStore>> getChunkSectionReferenceAsync(int x, int y, int z)`  
  _public_
- **ctor** `getChunkStorageProvider()`
- **ctor** `getComponent(reference, componentType)`
- **ctor** `getExternalData()`
- **ctor** `getExternalData()`
- **method** `IWorldGen getGenerator()`  
  _public_
- **method** `SystemGroup<ChunkStore> getGroup()`  
  _public_
- **ctor** `getIndex()`
- **method** `int getLoadedChunksCount()`  
  _public_
- **method** `IChunkLoader getLoader()`  
  _public_
- **ctor** `getLoader(store)`
- **method** `IChunkSaver getSaver()`  
  _public_
- **ctor** `getSaver(store)`
- **ctor** `getSection(y)`
- **ctor** `getSection(y)`
- **ctor** `getSection(y)`
- **ctor** `getSeed()`
- **method** `Store<ChunkStore> getStore()`  
  _public_
- **ctor** `getStore()`
- **method** `int getTotalGeneratedChunksCount()`  
  _public_
- **method** `int getTotalLoadedChunksCount()`  
  _public_
- **ctor** `getValue()`
- **method** `World getWorld()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(this.generator != null)`
- **ctor** `if(generator != null)`
- **ctor** `if(!hasLoadingChunks)`
- **ctor** `if(chunkState == null)`
- **ctor** `if(chunkState.future == null)`
- **ctor** `if(chunkState.reference != null)`
- **ctor** `if(oldReference != null)`
- **ctor** `if(chunkState.future != null)`
- **ctor** `if(y < 0 || y >= 10)`
- **ctor** `if(chunkState.throwable != null)`
- **ctor** `if(chunkState.future == null)`
- **ctor** `if(chunkState.future == null)`
- **ctor** `if(this.generator == null)`
- **ctor** `if(this.generator == null)`
- **ctor** `if(chunkState.future != null)`
- **ctor** `if(chunkState.future == null)`
- **ctor** `if(worldChunkComponent == null)`
- **ctor** `if(blockChunk == null)`
- **ctor** `if(data.loader != null)`
- **ctor** `if(data.saver != null)`
- **method** `new IllegalStateException("Expected the ChunkLoadState to exist!")`
- **method** `new IllegalStateException("Expected the ChunkLoadState to have a future!")`
- **ctor** `init(worldChunkComponent)`
- **ctor** `initFlags()`
- **method** `boolean isChunkOnBackoff(long index, long maxFailureBackoffNanos)`  
  _public_
- **method** `boolean isChunkStillNeeded(long index)`  
  _private_
- **ctor** `iterator()`
- **ctor** `loadFromHolder(holder)`
- **ctor** `log("Failed to load chunk! %s, %s", x, z)`
- **ctor** `log("Failed to generate chunk! %s, %s", x, z)`
- **ctor** `log("Failed to set chunk ticking! %s, %s", x, z)`
- **ctor** `log("Failed to close storage!")`
- **method** `new Long2ObjectConcurrentHashMap(true, ChunkUtil.NOT_FOUND)`
- **ctor** `markNeedsSaving()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `next()`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `Ref<ChunkStore> postLoadChunk(@Nullable Holder<ChunkStore> holder)`  
  _private_
- **method** `return preLoadChunkAsync(index, holder, false)`
- **method** `Holder<ChunkStore> preLoadChunkAsync(long index, @Nonnull Holder<ChunkStore> holder, boolean newlyGenerated)`  
  _private_
- **ctor** `putCodecSupplier(HOLDER_CODEC_KEY, REGISTRY::getEntityCodec)`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `readLock()`
- **ctor** `registerResource(ChunkUnloadingSystem.Data.class, com.hypixel.hytale.server.core.universe.world.storage.component.ChunkUnloadingSystem.Data::new)`
- **ctor** `registerResource(ChunkSavingSystems.Data.class, com.hypixel.hytale.server.core.universe.world.storage.component.ChunkSavingSystems.Data::new)`
- **ctor** `registerSystemGroup()`
- **ctor** `registerSystemType(LoadPacketDataQuerySystem.class)`
- **ctor** `registerSystemType(LoadFuturePacketDataQuerySystem.class)`
- **ctor** `registerSystemType(UnloadPacketDataQuerySystem.class)`
- **method** `void remove(@Nonnull Ref<ChunkStore> reference, @Nonnull RemoveReason reason)`  
  _public_
- **ctor** `remove(index, chunkState)`
- **ctor** `removeEntity(oldReference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(reference, reason)`
- **ctor** `requireNonNull(REGISTRY)`
- **ctor** `set(0)`
- **ctor** `setFlag(ChunkFlag.TICKING, false)`
- **ctor** `setFlag(ChunkFlag.TICKING, false)`
- **ctor** `setFlag(ChunkFlag.TICKING, true)`
- **ctor** `setFlag(ChunkFlag.TICKING, true)`
- **ctor** `setFlag(ChunkFlag.TICKING, true)`
- **ctor** `setFlag(ChunkFlag.NEWLY_GENERATED, newlyGenerated)`
- **ctor** `setFlag(ChunkFlag.START_INIT, true)`
- **method** `void setGenerator(@Nullable IWorldGen generator)`  
  _public_
- **ctor** `setLightingUpdatesEnabled(false)`
- **ctor** `setLightingUpdatesEnabled(true)`
- **ctor** `setReference(ref)`
- **ctor** `shutdown()`
- **method** `void shutdown()`  
  _public_
- **ctor** `shutdown()`
- **ctor** `size()`
- **ctor** `sneakyThrow(throwable)`
- **ctor** `sneakyThrow(throwable)`
- **ctor** `sneakyThrow(throwable)`
- **ctor** `sneakyThrow(e)`
- **method** `new StampedLock()`
- **method** `void start(@Nonnull IResourceStorage resourceStorage)`  
  _public_
- **ctor** `thenApplyAsync(reference -> { if (reference != null)`
- **ctor** `thenCompose(reference -> { /* */ CompletableFuture<GeneratedChunk> future; /* */ /* */ /* */ /* */ if (reference != null)`
- **ctor** `toNanos(10L)`
- **ctor** `toNanos(1L)`
- **ctor** `tryOptimisticRead()`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockRead(l)`
- **ctor** `unlockRead(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **ctor** `unlockWrite(stamp)`
- **method** `new UnsupportedOperationException("Unable to add the chunk to the world!")`
- **method** `void waitForLoadingChunks()`  
  _public_
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `writeLock()`
- **ctor** `xOfChunkIndex(index)`
- **ctor** `yield()`
- **ctor** `zOfChunkIndex(index)`

### class `ChunkLoadState`

```java
static class ChunkLoadState
```

#### Fields

- `int failedCounter`  
  _private_
- `long failedWhen`  
  _private_
- `int flags`  
  _private_
- `CompletableFuture<Ref<ChunkStore>> future`  
  _private_
- `StampedLock lock`  
  _final_
- `Ref<ChunkStore> reference`  
  _private_
- `long stamp`
- `Throwable throwable`  
  _private_

#### Methods / Constructors

- **method** `void fail(Throwable throwable)`  
  _private_
- **ctor** `nanoTime()`
- **method** `new StampedLock()`
- **ctor** `unlockWrite(stamp)`
- **ctor** `writeLock()`

### class `LoadPacketDataQuerySystem`

```java
abstract class LoadPacketDataQuerySystem extends EntityDataSystem<ChunkStore, PlayerRef, Packet>
```

### class `LoadFuturePacketDataQuerySystem`

```java
abstract class LoadFuturePacketDataQuerySystem extends EntityDataSystem<ChunkStore, PlayerRef, CompletableFuture<Packet>>
```

### class `UnloadPacketDataQuerySystem`

```java
abstract class UnloadPacketDataQuerySystem extends EntityDataSystem<ChunkStore, PlayerRef, Packet>
```

### class `ChunkLoaderSaverSetupSystem`

```java
static class ChunkLoaderSaverSetupSystem extends StoreSystem<ChunkStore> /* */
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

