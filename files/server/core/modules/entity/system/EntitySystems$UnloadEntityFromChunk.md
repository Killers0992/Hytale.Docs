# server/core/modules/entity/system/EntitySystems$UnloadEntityFromChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems$UnloadEntityFromChunk.java`

## Types

### class `UnloadEntityFromChunk`

```java
public class UnloadEntityFromChunk extends RefSystem<EntityStore> /* */
```

#### Fields

- `Store<ChunkStore> chunkComponentStore`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `EntityChunk entityChunkComponent`
- `TransformComponent transformComponent`
- `World world`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **ctor** `getChunkStore()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntityReference(ref)`
- **ctor** `unloadEntityReference(ref)`

