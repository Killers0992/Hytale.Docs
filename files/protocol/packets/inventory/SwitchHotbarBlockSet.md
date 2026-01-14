# protocol/packets/inventory/SwitchHotbarBlockSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/SwitchHotbarBlockSet.java`

## Types

### class `SwitchHotbarBlockSet`

```java
public class SwitchHotbarBlockSet implements Packet
```

#### Fields

- `SwitchHotbarBlockSet copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `String itemId`  
  _public_
- `int itemIdLen`
- `int itemIdLen`
- `int itemIdVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `SwitchHotbarBlockSet obj`
- `return obj`
- `SwitchHotbarBlockSet other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SwitchHotbarBlockSet clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SwitchHotbarBlockSet deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.itemId, other.itemId)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for ItemId")`
- **ctor** `error("ItemId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading ItemId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.itemId })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(itemIdLen < 0)`
- **ctor** `if(itemIdLen > 4096000)`
- **ctor** `if(obj instanceof SwitchHotbarBlockSet)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("ItemId", itemIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.itemId)`
- **ctor** `stringTooLong("ItemId", itemIdLen, 4096000)`
- **method** `public SwitchHotbarBlockSet()`
- **method** `public SwitchHotbarBlockSet(@Nullable String itemId)`
- **method** `public SwitchHotbarBlockSet(@Nonnull SwitchHotbarBlockSet other)`
- **method** `new SwitchHotbarBlockSet()`
- **method** `new SwitchHotbarBlockSet()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.itemId, 4096000)`

