# protocol/packets/assets/UpdateBlockTypes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateBlockTypes.java`

## Types

### class `UpdateBlockTypes`

```java
public class UpdateBlockTypes implements Packet
```

#### Fields

- `BlockType> blockTypes`
- `int blockTypesCount`
- `< blockTypesCount`
- `int blockTypesCount`
- `< blockTypesCount`
- `int blockTypesSize`
- `UpdateBlockTypes copy`
- `return copy`
- `int dictLen`
- `< dictLen`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int i`
- `int i`
- `int i`
- `boolean IS_COMPRESSED`  
  _final_
- `int key`
- `BlockType> m`
- `int MAX_SIZE`  
  _final_
- `int maxId`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateBlockTypes obj`
- `return obj`
- `UpdateBlockTypes other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `UpdateType type`  
  _public_
- `boolean updateBlockTextures`  
  _public_
- `boolean updateMapGeometry`  
  _public_
- `boolean updateModels`  
  _public_
- `boolean updateModelTextures`  
  _public_
- `BlockType val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateBlockTypes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateBlockTypes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("BlockTypes", blockTypesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 10 bytes")`
- **ctor** `error("Invalid dictionary count for BlockTypes")`
- **ctor** `error("BlockTypes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < blockTypesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < blockTypesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blockTypes != null)`
- **ctor** `if(this.blockTypes != null)`
- **ctor** `if(blockTypesCount < 0)`
- **ctor** `if(blockTypesCount > 4096000)`
- **ctor** `if(this.blockTypes != null)`
- **ctor** `if(obj instanceof UpdateBlockTypes)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BlockTypes", blockTypesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(blockTypesCount)`
- **method** `public UpdateBlockTypes(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, BlockType> blockTypes, boolean updateBlockTextures, boolean updateModelTextures, boolean updateModels, boolean updateMapGeometry)`
- **method** `public UpdateBlockTypes(@Nonnull UpdateBlockTypes other)`
- **method** `new UpdateBlockTypes()`
- **method** `new UpdateBlockTypes()`
- **method** `public UpdateBlockTypes()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.updateBlockTextures ? 1 : 0)`
- **ctor** `writeByte(this.updateModelTextures ? 1 : 0)`
- **ctor** `writeByte(this.updateModels ? 1 : 0)`
- **ctor** `writeByte(this.updateMapGeometry ? 1 : 0)`
- **ctor** `writeIntLE(this.maxId)`

