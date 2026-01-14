# server/core/modules/blockhealth/BlockHealthModule$BlockHealthSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/blockhealth/BlockHealthModule$BlockHealthSystem.java`

## Types

### class `BlockHealthSystem`

```java
class BlockHealthSystem extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `Collection<PlayerRef> allPlayers`
- `Archetype<ChunkStore> archetype`  
  _final_
- `FragileBlock> blockFragilityMap`
- `BlockHealth blockHealth`
- `BlockHealthChunk blockHealthChunkComponent`
- `BlockHealthChunk> blockHealthComponentChunkType`
- `BlockHealth> blockHealthMap`
- `WorldChunk chunk`
- `ChunkTracker chunkTrackerComponent`
- `Instant currentGameTime`
- `float deltaSeconds`
- `Store<EntityStore> entityStore`
- `FragileBlock> entry`
- `BlockHealth> entry`
- `float f`
- `FragileBlock fragileBlock`
- `float health`
- `float healthDelta`
- `int i`
- `BlockHealth>> iterator`
- `FragileBlock>> iterator1`
- `Instant lastRepairGameTime`
- `float newDuration`
- `UpdateBlockDamage packet`
- `Ref<EntityStore> playerReference`
- `Vector3i position`
- `Instant startRegenerating`
- `TimeResource> timeResourceType`
- `TimeResource uptime`
- `ObjectArrayList<PlayerRef> visibleTo`
- `World world`

#### Methods / Constructors

- **ctor** `add(playerRef)`
- **method** `public BlockHealthSystem(@Nonnull ComponentType<ChunkStore, BlockHealthChunk> blockHealthComponentChunkType)`
- **ctor** `for(PlayerRef playerRef : allPlayers)`
- **ctor** `getBlockFragilityMap()`
- **ctor** `getBlockHealthMap()`
- **ctor** `getComponent(index, this.blockHealthComponentChunkType)`
- **ctor** `getHealth()`
- **ctor** `getHealth()`
- **ctor** `getKey()`
- **ctor** `getLastRepairGameTime()`
- **ctor** `getNow()`
- **ctor** `getPlayerRefs()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReference()`
- **ctor** `getResource(this.timeResourceType)`
- **ctor** `getResourceType()`
- **ctor** `getStore()`
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(newDuration <= 0.0F)`
- **ctor** `if(health < 1.0F)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `plusSeconds(5L)`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `setDurationSeconds(newDuration)`
- **ctor** `setHealth(health)`
- **ctor** `setLastRepairGameTime(currentGameTime)`
- **ctor** `size()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

