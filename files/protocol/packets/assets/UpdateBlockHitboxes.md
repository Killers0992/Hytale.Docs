# protocol/packets/assets/UpdateBlockHitboxes.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateBlockHitboxes.java`

## Types

### class `UpdateBlockHitboxes`

```java
public class UpdateBlockHitboxes implements Packet
```

#### Fields

- `int al`
- `< al`
- `Hitbox[]> blockBaseHitboxes`
- `int blockBaseHitboxesCount`
- `< blockBaseHitboxesCount`
- `int blockBaseHitboxesCount`
- `< blockBaseHitboxesCount`
- `int blockBaseHitboxesSize`
- `UpdateBlockHitboxes copy`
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
- `int j`
- `int key`
- `Hitbox[]> m`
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
- `UpdateBlockHitboxes obj`
- `return obj`
- `UpdateBlockHitboxes other`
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
- `Hitbox[] val`
- `int valIdx`
- `int valLen`
- `< valLen`
- `int valueArrCount`
- `< valueArrCount`
- `int valueArrIdx`
- `int valVarLen`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **ctor** `arrayTooLong("val", valLen, 64)`
- **method** `UpdateBlockHitboxes clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeSize()`  
  _public_
- **method** `UpdateBlockHitboxes deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("BlockBaseHitboxes", blockBaseHitboxesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for BlockBaseHitboxes")`
- **ctor** `error("BlockBaseHitboxes exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `error("Invalid array count for value")`
- **ctor** `for(int i = 0; i < blockBaseHitboxesCount; i++)`
- **ctor** `for(int valIdx = 0; valIdx < valLen; valIdx++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < blockBaseHitboxesCount; i++)`
- **ctor** `for(int valueArrIdx = 0; valueArrIdx < valueArrCount; valueArrIdx++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blockBaseHitboxes != null)`
- **ctor** `if(this.blockBaseHitboxes != null)`
- **ctor** `if(blockBaseHitboxesCount < 0)`
- **ctor** `if(blockBaseHitboxesCount > 4096000)`
- **ctor** `if(valueArrCount < 0)`
- **ctor** `if(this.blockBaseHitboxes != null)`
- **ctor** `if(obj instanceof UpdateBlockHitboxes)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("BlockBaseHitboxes", blockBaseHitboxesCount)`
- **ctor** `negativeLength("val", valLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(blockBaseHitboxesCount)`
- **method** `public UpdateBlockHitboxes(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, Hitbox[]> blockBaseHitboxes)`
- **method** `public UpdateBlockHitboxes(@Nonnull UpdateBlockHitboxes other)`
- **method** `new UpdateBlockHitboxes()`
- **method** `new UpdateBlockHitboxes()`
- **method** `public UpdateBlockHitboxes()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

