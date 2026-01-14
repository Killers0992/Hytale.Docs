# builtin/adventure/farming/config/stages/BlockTypeFarmingStageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/stages/BlockTypeFarmingStageData.java`

## Types

### class `BlockTypeFarmingStageData`

```java
public class BlockTypeFarmingStageData extends FarmingStageData /* */
```

#### Fields

- `String block`  
  _protected_
- `int blockId`
- `BlockType blockType`
- `BuilderCodec<BlockTypeFarmingStageData> CODEC`  
  _static_
- `ChunkSection section`
- `WorldChunk worldChunk`

#### Methods / Constructors

- **method** `void apply(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, @Nullable FarmingStageData previousStage)`  
  _public_
- **ctor** `apply(commandBuffer, sectionRef, blockRef, x, y, z, previousStage)`
- **ctor** `build()`
- **ctor** `getAsset(blockId)`
- **method** `String getBlock()`  
  _public_
- **ctor** `getIndex(this.block)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

