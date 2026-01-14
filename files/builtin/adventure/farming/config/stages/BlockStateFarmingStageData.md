# builtin/adventure/farming/config/stages/BlockStateFarmingStageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/config/stages/BlockStateFarmingStageData.java`

## Types

### class `BlockStateFarmingStageData`

```java
public class BlockStateFarmingStageData extends FarmingStageData /* */
```

#### Fields

- `BlockType blockType`
- `BuilderCodec<BlockStateFarmingStageData> CODEC`  
  _static_
- `int newType`
- `int origBlockId`
- `BlockType origBlockType`
- `int rotation`
- `ChunkSection section`
- `String state`  
  _protected_
- `WorldChunk worldChunk`

#### Methods / Constructors

- **method** `void apply(ComponentAccessor<ChunkStore> commandBuffer, Ref<ChunkStore> sectionRef, Ref<ChunkStore> blockRef, int x, int y, int z, @Nullable FarmingStageData previousStage)`  
  _public_
- **ctor** `apply(commandBuffer, sectionRef, blockRef, x, y, z, previousStage)`
- **ctor** `build()`
- **ctor** `getAsset(origBlockId)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockForState(this.state)`
- **ctor** `getRotationIndex(x, y, z)`
- **method** `String getState()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

