# server/core/prefab/selection/mask/MultiBlockMask.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/mask/MultiBlockMask.java`

## Types

### class `MultiBlockMask`

```java
public class MultiBlockMask extends BlockMask /* */
```

#### Fields

- `String base`
- `String BLOCK_MASK_SEPARATOR`  
  _final_
- `StringBuilder builder`
- `boolean excluded`
- `int i`
- `BlockMask mask`
- `BlockMask[] masks`  
  _final_

#### Methods / Constructors

- **ctor** `append("NOT(")`
- **ctor** `append(" AND ")`
- **ctor** `for(BlockMask mask : this.masks)`
- **ctor** `for(int i = 0; i < this.masks.length; i++)`
- **method** `String informativeToString()`  
  _public_
- **method** `boolean isExcluded(@Nonnull ChunkAccessor accessor, int x, int y, int z, Vector3i min, Vector3i max, int blockId)`  
  _public_
- **method** `return isExcluded(accessor, x, y, z, min, max, blockId, -1)`
- **method** `boolean isExcluded(@Nonnull ChunkAccessor accessor, int x, int y, int z, Vector3i min, Vector3i max, int blockId, int fluidId)`  
  _public_
- **method** `public MultiBlockMask(BlockMask[] masks)`
- **method** `new StringBuilder()`
- **ctor** `super(BlockFilter.EMPTY_ARRAY)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

