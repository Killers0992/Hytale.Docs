# builtin/fluid/FluidSystems$ReplicateChanges.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/fluid/FluidSystems$ReplicateChanges.java`

## Types

### class `ReplicateChanges`

```java
public class ReplicateChanges extends EntityTickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */
```

#### Fields

- `int change`
- `int change`
- `IntOpenHashSet changes`
- `long chunkIndex`
- `ChunkSection chunkSectionComponent`
- `SetFluidCmd[] cmds`
- `int fluid`
- `int fluid`
- `FluidSection fluidSectionComponent`
- `int i`
- `IntIterator iter`
- `byte level`
- `byte level`
- `ObjectListIterator<PlayerRef> objectListIterator`
- `ServerSetFluid packet`
- `ServerSetFluids packet`
- `PlayerRef playerRef`
- `Collection<PlayerRef> playerRefs`
- `ObjectArrayList<PlayerRef> playersCopy`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `int sectionY`
- `ChunkTracker tracker`
- `ChunkTracker tracker`
- `ChunkTracker tracker`
- `World world`
- `WorldChunk worldChunkComponent`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `for(PlayerRef playerRef : playerRefs)`
- **ctor** `getAndClearChangedPositions()`
- **ctor** `getChunkTracker()`
- **ctor** `getChunkTracker()`
- **ctor** `getChunkTracker()`
- **method** `Set<Dependency<ChunkStore>> getDependencies()`  
  _public_
- **ctor** `getFluidId(change)`
- **ctor** `getFluidId(change)`
- **ctor** `getFluidLevel(change)`
- **ctor** `getFluidLevel(change)`
- **ctor** `getPlayerRefs()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getReference()`
- **ctor** `getWorld()`
- **ctor** `getY()`
- **ctor** `if(throwable != null)`
- **ctor** `intIterator()`
- **ctor** `invalidateLightInChunkSection(worldChunkComponent, sectionY)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `iterator()`
- **ctor** `lastSet()`
- **ctor** `log("Exception when compressing chunk fluids:")`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `nextInt()`
- **ctor** `nextInt()`
- **method** `new ObjectArrayList(playerRefs)`
- **method** `new ServerSetFluid(x, y, z, fluid, level)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `xFromIndex(change)`
- **ctor** `yFromIndex(change)`
- **ctor** `zFromIndex(change)`

