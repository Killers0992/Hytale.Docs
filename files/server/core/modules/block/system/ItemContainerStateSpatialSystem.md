# server/core/modules/block/system/ItemContainerStateSpatialSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/block/system/ItemContainerStateSpatialSystem.java`

## Types

### class `ItemContainerStateSpatialSystem`

```java
public class ItemContainerStateSpatialSystem extends SpatialSystem<ChunkStore> /* */
```

#### Fields

- `BlockChunk blockChunk`
- `BlockModule.BlockStateInfo blockInfo`
- `Ref<ChunkStore> chunkRef`
- `return null`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `int worldX`
- `int worldY`
- `int worldZ`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **method** `Vector3d getPosition(@Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, int index)`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `public ItemContainerStateSpatialSystem(ResourceType<ChunkStore, SpatialResource<Ref<ChunkStore>, ChunkStore>> resourceType)`
- **ctor** `super(resourceType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `new Vector3d(worldX, worldY, worldZ)`

