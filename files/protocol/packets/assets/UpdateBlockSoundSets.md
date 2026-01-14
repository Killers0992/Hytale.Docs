# protocol/packets/assets/UpdateBlockSoundSets.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateBlockSoundSets.java`

## Types

### class `UpdateBlockSoundSets`

```java
public class UpdateBlockSoundSets implements Packet
```

#### Fields

- `BlockSoundSet> blockSoundSets`
- `int blockSoundSetsCount`
- `< blockSoundSetsCount`
- `int blockSoundSetsCount`
- `< blockSoundSetsCount`
- `int blockSoundSetsSize`
- `UpdateBlockSoundSets copy`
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
- `BlockSoundSet> m`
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
- `UpdateBlockSoundSets obj`
- `return obj`
- `UpdateBlockSoundSets other`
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
- `BlockSoundSet val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateBlockSoundSets clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateBlockSoundSets deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("BlockSoundSets", blockSoundSetsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for BlockSoundSets")`
- **ctor** `error("BlockSoundSets exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < blockSoundSetsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < blockSoundSetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blockSoundSets != null)`
- **ctor** `if(this.blockSoundSets != null)`
- **ctor** `if(blockSoundSetsCount < 0)`
- **ctor** `if(blockSoundSetsCount > 4096000)`
- **ctor** `if(this.blockSoundSets != null)`
- **ctor** `if(obj instanceof UpdateBlockSoundSets)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BlockSoundSets", blockSoundSetsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(blockSoundSetsCount)`
- **method** `public UpdateBlockSoundSets(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, BlockSoundSet> blockSoundSets)`
- **method** `public UpdateBlockSoundSets(@Nonnull UpdateBlockSoundSets other)`
- **method** `new UpdateBlockSoundSets()`
- **method** `new UpdateBlockSoundSets()`
- **method** `public UpdateBlockSoundSets()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

