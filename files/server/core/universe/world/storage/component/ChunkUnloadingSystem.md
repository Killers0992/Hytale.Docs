# server/core/universe/world/storage/component/ChunkUnloadingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/component/ChunkUnloadingSystem.java`

## Types

### class `ChunkUnloadingSystem`

```java
public class ChunkUnloadingSystem extends TickingSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */ implements RunWhenPausedSystem<ChunkStore> /* */
```

#### Fields

- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `ChunkTracker chunkTracker`
- `List<ChunkTracker> chunkTrackers`  
  _final_
- `ChunkTracker.ChunkVisibility chunkVisibility`
- `Data dataResource`
- `Data dataResource`
- `Data dataResource`
- `int DESPERATE_UNLOAD_MAX_POLL_COUNT`  
  _final_
- `double DESPERATE_UNLOAD_RAM_USAGE_THRESHOLD`  
  _final_
- `double desperatePercent`
- `ChunkUnloadEvent event`
- `return false`
- `int index`
- `boolean isVisible`
- `Box2D keepLoaded`
- `int maxX`
- `int maxZ`
- `int minX`
- `int minZ`
- `double percentOfRAMUsed`
- `int pollCount`
- `int pollCount`
- `int pollCount`  
  _private_
- `boolean shouldKeepLoaded`
- `Store<ChunkStore> store`
- `int TICKS_BEFORE_CHUNK_UNLOADING_REMINDER`  
  _final_
- `int ticksUntilUnloadingReminder`  
  _public_
- `float time`  
  _private_
- `return true`
- `float UNLOAD_INTERVAL`  
  _final_
- `World world`
- `World world`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `add(chunkTracker)`
- **method** `new ChunkUnloadEvent(worldChunkComponent)`
- **ctor** `clear()`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `void collectTrackers(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `for(ChunkTracker chunkTracker : playerChunkTrackers)`
- **ctor** `for(int index = 0; index < archetypeChunk.size()`
- **method** `ChunkTracker.ChunkVisibility getChunkVisibility(@Nonnull List<ChunkTracker> playerChunkTrackers, long chunkIndex)`  
  _static_
- **ctor** `getKeepLoadedRegion()`
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(ChunkStore.UNLOAD_RESOURCE)`
- **ctor** `getResource(ChunkStore.UNLOAD_RESOURCE)`
- **ctor** `getResource(ChunkStore.UNLOAD_RESOURCE)`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(this.ticksUntilUnloadingReminder <= 0)`
- **ctor** `if(percentOfRAMUsed > 0.85D)`
- **ctor** `if(chunkVisibility == ChunkTracker.ChunkVisibility.HOT)`
- **ctor** `if(this.time <= 0.0F)`
- **method** `boolean isChunkInBox(@Nonnull Box2D box, int x, int z)`  
  _static_
- **ctor** `log("This world has disabled chunk unloading")`
- **ctor** `maxBlock(x)`
- **ctor** `maxBlock(z)`
- **ctor** `maxMemory()`
- **ctor** `minBlock(x)`
- **ctor** `minBlock(z)`
- **method** `new ObjectArrayList()`
- **ctor** `resetActiveTimer()`
- **ctor** `resetKeepAlive()`
- **ctor** `resetKeepAlive()`
- **ctor** `resetKeepAlive()`
- **ctor** `return(maxX >= box.min.x && minX <= box.max.x && maxZ >= box.min.y && minZ <= box.max.y)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `boolean tick(float dt)`  
  _public_
- **method** `void tryUnload(int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _static_

### class `Data`

```java
static class Data implements Resource<ChunkStore> /* */
```

#### Fields

- `List<ChunkTracker> chunkTrackers`  
  _final_
- `return false`
- `int pollCount`  
  _private_
- `float time`  
  _private_
- `return true`
- `float UNLOAD_INTERVAL`  
  _final_

#### Methods / Constructors

- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `public Data()`
- **method** `public Data(float time)`
- **method** `new Data(this.time)`
- **ctor** `if(this.time <= 0.0F)`
- **method** `new ObjectArrayList()`
- **method** `boolean tick(float dt)`  
  _public_

