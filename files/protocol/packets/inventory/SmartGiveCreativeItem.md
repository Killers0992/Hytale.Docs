# protocol/packets/inventory/SmartGiveCreativeItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/SmartGiveCreativeItem.java`

## Types

### class `SmartGiveCreativeItem`

```java
public class SmartGiveCreativeItem implements Packet /* */
```

#### Fields

- `SmartGiveCreativeItem copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `ItemQuantity item`  
  _public_
- `ValidationResult itemResult`
- `int MAX_SIZE`  
  _final_
- `SmartMoveType moveType`  
  _public_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SmartGiveCreativeItem obj`
- `return obj`
- `SmartGiveCreativeItem other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SmartGiveCreativeItem clone()`  
  _public_
- **ctor** `clone()`
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `SmartGiveCreativeItem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.item, this.moveType })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SmartGiveCreativeItem)`
- **method** `new ItemQuantity()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public SmartGiveCreativeItem(@Nonnull ItemQuantity item, @Nonnull SmartMoveType moveType)`
- **method** `public SmartGiveCreativeItem(@Nonnull SmartGiveCreativeItem other)`
- **method** `new SmartGiveCreativeItem()`
- **method** `new SmartGiveCreativeItem()`
- **method** `public SmartGiveCreativeItem()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`

