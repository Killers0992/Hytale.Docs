# protocol/packets/world/UpdateBlockDamage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateBlockDamage.java`

## Types

### class `UpdateBlockDamage`

```java
public class UpdateBlockDamage implements Packet
```

#### Fields

- `BlockPosition blockPosition`  
  _public_
- `UpdateBlockDamage copy`
- `return copy`
- `float damage`  
  _public_
- `float delta`  
  _public_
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
- `UpdateBlockDamage obj`
- `return obj`
- `UpdateBlockDamage other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateBlockDamage clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateBlockDamage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 21 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 13)`
- **ctor** `getFloatLE(offset + 17)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blockPosition != null)`
- **ctor** `if(obj instanceof UpdateBlockDamage)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public UpdateBlockDamage()`
- **method** `public UpdateBlockDamage(@Nullable BlockPosition blockPosition, float damage, float delta)`
- **method** `public UpdateBlockDamage(@Nonnull UpdateBlockDamage other)`
- **method** `new UpdateBlockDamage()`
- **method** `new UpdateBlockDamage()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.damage)`
- **ctor** `writeFloatLE(this.delta)`
- **ctor** `writeZero(12)`

