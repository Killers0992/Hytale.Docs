# protocol/packets/inventory/DropCreativeItem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/inventory/DropCreativeItem.java`

## Types

### class `DropCreativeItem`

```java
public class DropCreativeItem implements Packet /* */
```

#### Fields

- `DropCreativeItem copy`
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
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `DropCreativeItem obj`
- `return obj`
- `DropCreativeItem other`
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

- **method** `DropCreativeItem clone()`  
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
- **method** `DropCreativeItem deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `public DropCreativeItem(@Nonnull ItemQuantity item)`
- **method** `public DropCreativeItem(@Nonnull DropCreativeItem other)`
- **method** `new DropCreativeItem()`
- **method** `new DropCreativeItem()`
- **method** `public DropCreativeItem()`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.item, other.item)`
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.item })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof DropCreativeItem)`
- **method** `new ItemQuantity()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`

