# server/core/universe/world/chunk/systems/ChunkSystems$ReplicateChanges.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/chunk/systems/ChunkSystems$ReplicateChanges.java`

## Types

### class `ReplicateChanges`

```java
public class ReplicateChanges extends EntityTickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */
```

#### Fields

- `int blockId`
- `int blockId`
- `BlockSection blockSection`
- `int change`
- `int change`
- `IntOpenHashSet changes`
- `long chunkIndex`
- `SetBlockCmd[] cmds`
- `int filler`
- `int filler`
- `int i`
- `IntIterator iter`
- `return null`
- `ObjectListIterator<PlayerRef> objectListIterator`
- `ServerSetBlock packet`
- `ServerSetBlocks packet`
- `PlayerRef player`
- `Collection<PlayerRef> players`
- `ObjectArrayList<PlayerRef> playersCopy`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int rotation`
- `int rotation`
- `ChunkSection section`
- `CompletableFuture<CachedPacket<SetChunk>> set`
- `ChunkTracker tracker`
- `ChunkTracker tracker`
- `ChunkTracker tracker`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `exceptionally(throwable -> { /* */ if (throwable != null)`
- **ctor** `for(PlayerRef player : players)`
- **ctor** `for(PlayerRef player : players)`
- **ctor** `get(change)`
- **ctor** `get(change)`
- **ctor** `getAndClearChangedPositions()`
- **ctor** `getChunkTracker()`
- **ctor** `getChunkTracker()`
- **ctor** `getChunkTracker()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFiller(change)`
- **ctor** `getFiller(change)`
- **ctor** `getPlayerRefs()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getRotationIndex(change)`
- **ctor** `getRotationIndex(change)`
- **ctor** `intIterator()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `lastSet()`
- **ctor** `log("Exception when compressing chunk fluids:")`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `nextInt()`
- **ctor** `nextInt()`
- **method** `new ObjectArrayList(players)`
- **ctor** `thenAccept(s -> { /* */ ObjectListIterator<PlayerRef> objectListIterator = playersCopy.iterator()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `xFromIndex(change)`
- **ctor** `yFromIndex(change)`
- **ctor** `zFromIndex(change)`

