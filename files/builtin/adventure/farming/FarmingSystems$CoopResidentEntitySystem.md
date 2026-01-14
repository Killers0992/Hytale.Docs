# builtin/adventure/farming/FarmingSystems$CoopResidentEntitySystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingSystems$CoopResidentEntitySystem.java`

## Types

### class `CoopResidentEntitySystem`

```java
public class CoopResidentEntitySystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `BlockComponentChunk blockComponentChunk`
- `int blockIndexColumn`
- `WorldChunk chunk`
- `ChunkColumn chunkColumnComponent`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `CoopResidentComponent> componentType`
- `CoopBlock coop`
- `Ref<ChunkStore> coopEntityReference`
- `Vector3i coopPosition`
- `CoopResidentComponent coopResidentComponent`
- `Ref<ChunkStore> sectionRef`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `getChunkIfLoaded(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getComponent(ref, componentType)`
- **ctor** `getComponentType()`
- **ctor** `getCoopLocation()`
- **ctor** `getEntityReference(blockIndexColumn)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `handleResidentDespawn(uuid)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(uuidComponent == null)`
- **ctor** `if(coopResidentComponent == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(chunkColumnComponent == null)`
- **ctor** `if(blockChunkComponent == null)`
- **ctor** `if(blockComponentChunk == null)`
- **ctor** `if(coopEntityReference == null)`
- **ctor** `if(coop == null)`
- **ctor** `indexBlockInColumn(coopPosition.x, coopPosition.y, coopPosition.z)`
- **ctor** `indexChunkFromBlock(coopPosition.x, coopPosition.z)`
- **method** `void onEntityAdded(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<EntityStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<EntityStore> store, @NonNullDecl CommandBuffer<EntityStore> commandBuffer)`  
  _public_

