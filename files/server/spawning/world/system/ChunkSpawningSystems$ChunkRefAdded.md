# server/spawning/world/system/ChunkSpawningSystems$ChunkRefAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/system/ChunkSpawningSystems$ChunkRefAdded.java`

## Types

### class `ChunkRefAdded`

```java
public class ChunkRefAdded extends RefSystem<ChunkStore> /* */
```

#### Fields

- `ChunkSpawnData> chunkSpawnDataComponentType`
- `ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType`
- `WorldChunk worldChunk`
- `WorldChunk> worldChunkComponentType`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData> worldSpawnDataResourceType`

#### Methods / Constructors

- **method** `public ChunkRefAdded(ResourceType<EntityStore, WorldSpawnData> worldSpawnDataResourceType, ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponent(ref, this.worldChunkComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `updateChunkCount(1, worldSpawnData)`

