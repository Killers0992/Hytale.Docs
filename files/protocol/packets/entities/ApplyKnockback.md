# protocol/packets/entities/ApplyKnockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/ApplyKnockback.java`

## Types

### class `ApplyKnockback`

```java
public class ApplyKnockback implements Packet
```

#### Fields

- `ChangeVelocityType changeType`  
  _public_
- `ApplyKnockback copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `Position hitPosition`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `ApplyKnockback obj`
- `return obj`
- `ApplyKnockback other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_
- `float x`  
  _public_
- `float y`  
  _public_
- `float z`  
  _public_

#### Methods / Constructors

- **method** `public ApplyKnockback(@Nullable Position hitPosition, float x, float y, float z, @Nonnull ChangeVelocityType changeType)`
- **method** `public ApplyKnockback(@Nonnull ApplyKnockback other)`
- **method** `new ApplyKnockback()`
- **method** `new ApplyKnockback()`
- **method** `public ApplyKnockback()`
- **method** `ApplyKnockback clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ApplyKnockback deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 38 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 25)`
- **ctor** `getFloatLE(offset + 29)`
- **ctor** `getFloatLE(offset + 33)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hitPosition != null)`
- **ctor** `if(obj instanceof ApplyKnockback)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.x)`
- **ctor** `writeFloatLE(this.y)`
- **ctor** `writeFloatLE(this.z)`
- **ctor** `writeZero(24)`

