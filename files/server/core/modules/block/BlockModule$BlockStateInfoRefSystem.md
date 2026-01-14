# server/core/modules/block/BlockModule$BlockStateInfoRefSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/block/BlockModule$BlockStateInfoRefSystem.java`

## Types

### class `BlockStateInfoRefSystem`

```java
public class BlockStateInfoRefSystem extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockComponentChunk blockComponentChunk`
- `BlockComponentChunk blockComponentChunk`
- `BlockModule.BlockStateInfo blockState`
- `BlockModule.BlockStateInfo blockState`
- `Ref<ChunkStore> chunk`
- `Ref<ChunkStore> chunk`
- `BlockModule.BlockStateInfo> componentType`

#### Methods / Constructors

- **method** `public BlockStateInfoRefSystem(ComponentType<ChunkStore, BlockModule.BlockStateInfo> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `if(chunk != null)`
- **ctor** `if(chunk != null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `String toString()`  
  _public_

