# server/spawning/suppression/system/ChunkSuppressionSystems$ChunkAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/ChunkSuppressionSystems$ChunkAdded.java`

## Types

### class `ChunkAdded`

```java
public class ChunkAdded extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockChunk blockChunk`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `BlockChunk> COMPONENT_TYPE`
- `ChunkSuppressionEntry entry`
- `long index`
- `SpawnSuppressionController spawnSuppressionController`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `World world`

#### Methods / Constructors

- **method** `public ChunkAdded(ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType)`
- **ctor** `get(index)`
- **ctor** `getComponent(reference, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getIndex()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getWorld()`
- **ctor** `if(entry != null)`
- **ctor** `log("Annotated chunk index %s on load", index)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> reference, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

