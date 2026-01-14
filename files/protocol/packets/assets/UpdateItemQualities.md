# protocol/packets/assets/UpdateItemQualities.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateItemQualities.java`

## Types

### class `UpdateItemQualities`

```java
public class UpdateItemQualities implements Packet
```

#### Fields

- `UpdateItemQualities copy`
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
- `ItemQuality> itemQualities`
- `int itemQualitiesCount`
- `< itemQualitiesCount`
- `int itemQualitiesCount`
- `< itemQualitiesCount`
- `int itemQualitiesSize`
- `int key`
- `ItemQuality> m`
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
- `UpdateItemQualities obj`
- `return obj`
- `UpdateItemQualities other`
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
- `ItemQuality val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateItemQualities clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateItemQualities deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ItemQualities", itemQualitiesCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for ItemQualities")`
- **ctor** `error("ItemQualities exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < itemQualitiesCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < itemQualitiesCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemQualities != null)`
- **ctor** `if(this.itemQualities != null)`
- **ctor** `if(itemQualitiesCount < 0)`
- **ctor** `if(itemQualitiesCount > 4096000)`
- **ctor** `if(this.itemQualities != null)`
- **ctor** `if(obj instanceof UpdateItemQualities)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemQualities", itemQualitiesCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemQualitiesCount)`
- **method** `public UpdateItemQualities(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, ItemQuality> itemQualities)`
- **method** `public UpdateItemQualities(@Nonnull UpdateItemQualities other)`
- **method** `new UpdateItemQualities()`
- **method** `new UpdateItemQualities()`
- **method** `public UpdateItemQualities()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

