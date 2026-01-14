# builtin/adventure/farming/FarmingSystems$OnCoopAdded.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/FarmingSystems$OnCoopAdded.java`

## Types

### class `OnCoopAdded`

```java
public class OnCoopAdded extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockChunk blockChunk`
- `BlockChunk blockChunk`
- `BlockSection blockSection`
- `BlockSection blockSection`
- `ChunkSection chunkSection`
- `ChunkColumn column`
- `CoopBlock coop`
- `CoopBlock coopBlock`
- `Store<EntityStore> entityStore`
- `BlockModule.BlockStateInfo info`
- `BlockModule.BlockStateInfo info`
- `Query<ChunkStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<ChunkStore> sectionRef`
- `World world`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `int worldX`
- `int worldY`
- `int worldZ`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSectionAtBlockY(y)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `handleBlockBroken(world, worldTimeResource, entityStore, worldX, worldY, worldZ)`
- **ctor** `if(reason == RemoveReason.UNLOAD)`
- **ctor** `if(coop == null)`
- **method** `void onEntityAdded(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl AddReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@NonNullDecl Ref<ChunkStore> ref, @NonNullDecl RemoveReason reason, @NonNullDecl Store<ChunkStore> store, @NonNullDecl CommandBuffer<ChunkStore> commandBuffer)`  
  _public_

