# protocol/BlockPlacementSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/BlockPlacementSettings.java`

## Types

### class `BlockPlacementSettings`

```java
public class BlockPlacementSettings
```

#### Fields

- `boolean allowRotationKey`  
  _public_
- `int ceilingPlacementOverrideBlockId`  
  _public_
- `BlockPlacementSettings copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int floorPlacementOverrideBlockId`  
  _public_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `BlockPlacementSettings obj`
- `return obj`
- `BlockPlacementSettings other`
- `boolean placeInEmptyBlocks`  
  _public_
- `BlockPreviewVisibility previewVisibility`  
  _public_
- `BlockPlacementRotationMode rotationMode`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `int wallPlacementOverrideBlockId`  
  _public_

#### Methods / Constructors

- **method** `public BlockPlacementSettings(boolean allowRotationKey, boolean placeInEmptyBlocks, @Nonnull BlockPreviewVisibility previewVisibility, @Nonnull BlockPlacementRotationMode rotationMode, int wallPlacementOverrideBlockId, int floorPlacementOverrideBlockId, int ceilingPlacementOverrideBlockId)`
- **method** `public BlockPlacementSettings(@Nonnull BlockPlacementSettings other)`
- **method** `new BlockPlacementSettings()`
- **method** `new BlockPlacementSettings()`
- **method** `public BlockPlacementSettings()`
- **method** `BlockPlacementSettings clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `BlockPlacementSettings deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `getIntLE(offset + 4)`
- **ctor** `getIntLE(offset + 8)`
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof BlockPlacementSettings)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.allowRotationKey ? 1 : 0)`
- **ctor** `writeByte(this.placeInEmptyBlocks ? 1 : 0)`
- **ctor** `writeIntLE(this.wallPlacementOverrideBlockId)`
- **ctor** `writeIntLE(this.floorPlacementOverrideBlockId)`
- **ctor** `writeIntLE(this.ceilingPlacementOverrideBlockId)`

