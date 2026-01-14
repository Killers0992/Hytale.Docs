# protocol/packets/interface_/UpdatePortal.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/UpdatePortal.java`

## Types

### class `UpdatePortal`

```java
public class UpdatePortal implements Packet
```

#### Fields

- `UpdatePortal copy`
- `return copy`
- `PortalDef definition`  
  _public_
- `ValidationResult definitionResult`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `UpdatePortal obj`
- `return obj`
- `UpdatePortal other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `PortalState state`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdatePortal clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `UpdatePortal deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 6 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.state, this.definition })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.state != null)`
- **ctor** `if(obj instanceof UpdatePortal)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `public UpdatePortal()`
- **method** `public UpdatePortal(@Nullable PortalState state, @Nullable PortalDef definition)`
- **method** `public UpdatePortal(@Nonnull UpdatePortal other)`
- **method** `new UpdatePortal()`
- **method** `new UpdatePortal()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(5)`

