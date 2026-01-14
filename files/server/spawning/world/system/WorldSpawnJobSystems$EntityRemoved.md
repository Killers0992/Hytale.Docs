# server/spawning/world/system/WorldSpawnJobSystems$EntityRemoved.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/system/WorldSpawnJobSystems$EntityRemoved.java`

## Types

### class `EntityRemoved`

```java
public class EntityRemoved extends HolderSystem<ChunkStore> /* */
```

#### Fields

- `SpawnJobData spawnJobData`
- `SpawnJobData> spawnJobDataComponentType`
- `WorldChunk worldChunk`
- `WorldChunk> worldChunkComponentType`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData> worldSpawnDataResourceType`

#### Methods / Constructors

- **ctor** `endProbing(WorldSpawnJobSystems.Result.FAILED, spawnJobData, worldChunk, worldSpawnData)`
- **method** `public EntityRemoved(ResourceType<EntityStore, WorldSpawnData> worldSpawnDataResourceType, ComponentType<ChunkStore, SpawnJobData> spawnJobDataComponentType)`
- **ctor** `getComponent(this.spawnJobDataComponentType)`
- **ctor** `getComponent(this.worldChunkComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **method** `void onEntityAdd(@Nonnull Holder<ChunkStore> holder, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<ChunkStore> entityHolder, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `removeComponent(this.spawnJobDataComponentType)`

