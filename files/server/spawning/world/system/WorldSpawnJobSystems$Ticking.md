# server/spawning/world/system/WorldSpawnJobSystems$Ticking.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/system/WorldSpawnJobSystems$Ticking.java`

## Types

### class `Ticking`

```java
public class Ticking extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `ChunkSpawnData chunkSpawnData`
- `ChunkSpawnData> chunkSpawnDataComponentType`
- `ChunkSpawnedNPCData chunkSpawnedNPCData`
- `ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType`
- `Store<EntityStore> entityStore`
- `int environmentIndex`
- `return false`
- `WorldSpawnJobSystems.Result result`
- `double spawnedNPCs`
- `SpawnJobData spawnJobData`
- `SpawnJobData> spawnJobDataComponentType`
- `SpawnSuppressionController spawnSuppressionController`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `World world`
- `WorldChunk worldChunk`
- `WorldChunk> worldChunkComponentType`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData> worldSpawnDataResourceType`

#### Methods / Constructors

- **ctor** `endProbing(WorldSpawnJobSystems.Result.FAILED, spawnJobData, worldChunk, worldSpawnData)`
- **ctor** `endProbing(WorldSpawnJobSystems.Result.FAILED, spawnJobData, worldChunk, worldSpawnData)`
- **ctor** `getComponent(index, this.spawnJobDataComponentType)`
- **ctor** `getComponent(index, this.worldChunkComponentType)`
- **ctor** `getComponent(index, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(index, this.chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getEnvironmentIndex()`
- **ctor** `getEnvironmentSpawnCount(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(result == WorldSpawnJobSystems.Result.SUCCESS)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `run(spawnJobData, worldChunk, chunkEnvironmentSpawnData, worldSpawnData, spawnSuppressionController)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ResourceType<EntityStore, WorldSpawnData> worldSpawnDataResourceType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType, ComponentType<ChunkStore, SpawnJobData> spawnJobDataComponentType, ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType)`

