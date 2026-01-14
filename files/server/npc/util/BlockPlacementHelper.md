# server/npc/util/BlockPlacementHelper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/BlockPlacementHelper.java`

## Types

### class `BlockPlacementHelper`

```java
public class BlockPlacementHelper
```

#### Fields

- `WorldChunk chunk`
- `return false`
- `return false`
- `int filler`
- `int rotation`
- `int target`
- `BlockType targetBlockType`
- `Box targetHitbox`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `boolean canPlaceBlock(@Nonnull World world, @Nonnull BlockType placedBlockType, int rotationIndex, boolean allowEmptyMaterials, int x, int y, int z)`  
  _static_
- **method** `boolean canPlaceUnitBlock(@Nonnull World world, BlockType placedBlockType, boolean allowEmptyMaterials, int x, int y, int z)`  
  _static_
- **ctor** `getAsset(target)`
- **ctor** `getAsset(target)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlock(x, y - 1, z)`
- **ctor** `getBoundingBox()`
- **ctor** `getFiller(x, y - 1, z)`
- **ctor** `getRotationIndex(x, y - 1, z)`
- **method** `boolean testBlock(BlockType placedBlockType, @Nonnull BlockType blockType, boolean allowEmptyMaterials)`  
  _static_
- **method** `return testSupportingBlock(targetBlockType, rotation, filler)`
- **method** `boolean testSupportingBlock(@Nonnull BlockType blockType, int rotation, int filler)`  
  _static_

