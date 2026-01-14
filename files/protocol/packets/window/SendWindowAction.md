# protocol/packets/window/SendWindowAction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/window/SendWindowAction.java`

## Types

### class `SendWindowAction`

```java
public class SendWindowAction implements Packet /* */
```

#### Fields

- `WindowAction action`  
  _public_
- `ValidationResult actionResult`
- `SendWindowAction copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int id`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `SendWindowAction obj`
- `return obj`
- `SendWindowAction other`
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

- **method** `SendWindowAction clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSizeWithTypeId()`
- **method** `SendWindowAction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 0)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SendWindowAction)`
- **method** `public SendWindowAction()`
- **method** `public SendWindowAction(int id, @Nonnull WindowAction action)`
- **method** `public SendWindowAction(@Nonnull SendWindowAction other)`
- **method** `new SendWindowAction()`
- **method** `new SendWindowAction()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serializeWithTypeId(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeIntLE(this.id)`

