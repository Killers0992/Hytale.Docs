# protocol/packets/assets/UpdateItemSoundSets.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateItemSoundSets.java`

## Types

### class `UpdateItemSoundSets`

```java
public class UpdateItemSoundSets implements Packet
```

#### Fields

- `UpdateItemSoundSets copy`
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
- `ItemSoundSet> itemSoundSets`
- `int itemSoundSetsCount`
- `< itemSoundSetsCount`
- `int itemSoundSetsCount`
- `< itemSoundSetsCount`
- `int itemSoundSetsSize`
- `int key`
- `ItemSoundSet> m`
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
- `UpdateItemSoundSets obj`
- `return obj`
- `UpdateItemSoundSets other`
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
- `ItemSoundSet val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateItemSoundSets clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateItemSoundSets deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ItemSoundSets", itemSoundSetsCount, 4096000)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `error("Invalid dictionary count for ItemSoundSets")`
- **ctor** `error("ItemSoundSets exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < itemSoundSetsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < itemSoundSetsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 2)`
- **ctor** `getIntLE(pos)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemSoundSets != null)`
- **ctor** `if(this.itemSoundSets != null)`
- **ctor** `if(itemSoundSetsCount < 0)`
- **ctor** `if(itemSoundSetsCount > 4096000)`
- **ctor** `if(this.itemSoundSets != null)`
- **ctor** `if(obj instanceof UpdateItemSoundSets)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemSoundSets", itemSoundSetsCount)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemSoundSetsCount)`
- **method** `public UpdateItemSoundSets(@Nonnull UpdateType type, int maxId, @Nullable Map<Integer, ItemSoundSet> itemSoundSets)`
- **method** `public UpdateItemSoundSets(@Nonnull UpdateItemSoundSets other)`
- **method** `new UpdateItemSoundSets()`
- **method** `new UpdateItemSoundSets()`
- **method** `public UpdateItemSoundSets()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.maxId)`

