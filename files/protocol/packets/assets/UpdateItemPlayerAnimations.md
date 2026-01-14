# protocol/packets/assets/UpdateItemPlayerAnimations.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UpdateItemPlayerAnimations.java`

## Types

### class `UpdateItemPlayerAnimations`

```java
public class UpdateItemPlayerAnimations implements Packet
```

#### Fields

- `UpdateItemPlayerAnimations copy`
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
- `ItemPlayerAnimations> itemPlayerAnimations`
- `int itemPlayerAnimationsCount`
- `< itemPlayerAnimationsCount`
- `int itemPlayerAnimationsCount`
- `< itemPlayerAnimationsCount`
- `int itemPlayerAnimationsSize`
- `String key`
- `int keyLen`
- `int keyLen`
- `int keyVarLen`
- `ItemPlayerAnimations> m`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdateItemPlayerAnimations obj`
- `return obj`
- `UpdateItemPlayerAnimations other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `UpdateType type`  
  _public_
- `ItemPlayerAnimations val`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateItemPlayerAnimations clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdateItemPlayerAnimations deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **ctor** `dictionaryTooLarge("ItemPlayerAnimations", itemPlayerAnimationsCount, 4096000)`
- **ctor** `duplicateKey("itemPlayerAnimations", key)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **ctor** `error("Invalid dictionary count for ItemPlayerAnimations")`
- **ctor** `error("ItemPlayerAnimations exceeds max length 4096000")`
- **ctor** `error("Invalid string length for key")`
- **ctor** `error("key exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading key")`
- **ctor** `for(int i = 0; i < itemPlayerAnimationsCount; i++)`
- **ctor** `for(int i = 0; i < dictLen;)`
- **ctor** `for(int i = 0; i < itemPlayerAnimationsCount; i++)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.type, this.itemPlayerAnimations })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.itemPlayerAnimations != null)`
- **ctor** `if(this.itemPlayerAnimations != null)`
- **ctor** `if(itemPlayerAnimationsCount < 0)`
- **ctor** `if(itemPlayerAnimationsCount > 4096000)`
- **ctor** `if(keyLen < 0)`
- **ctor** `if(keyLen > 4096000)`
- **ctor** `if(this.itemPlayerAnimations != null)`
- **ctor** `if(obj instanceof UpdateItemPlayerAnimations)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemPlayerAnimations", itemPlayerAnimationsCount)`
- **ctor** `negativeLength("key", keyLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `size(itemPlayerAnimationsCount)`
- **ctor** `stringTooLong("key", keyLen, 4096000)`
- **method** `public UpdateItemPlayerAnimations(@Nonnull UpdateType type, @Nullable Map<String, ItemPlayerAnimations> itemPlayerAnimations)`
- **method** `public UpdateItemPlayerAnimations(@Nonnull UpdateItemPlayerAnimations other)`
- **method** `new UpdateItemPlayerAnimations()`
- **method** `new UpdateItemPlayerAnimations()`
- **method** `public UpdateItemPlayerAnimations()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`

