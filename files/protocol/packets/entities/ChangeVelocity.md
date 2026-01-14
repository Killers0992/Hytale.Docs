# protocol/packets/entities/ChangeVelocity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/entities/ChangeVelocity.java`

## Types

### class `ChangeVelocity`

```java
public class ChangeVelocity implements Packet
```

#### Fields

- `ChangeVelocityType changeType`  
  _public_
- `VelocityConfig config`  
  _public_
- `ChangeVelocity copy`
- `return copy`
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
- `ChangeVelocity obj`
- `return obj`
- `ChangeVelocity other`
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

- **method** `public ChangeVelocity(float x, float y, float z, @Nonnull ChangeVelocityType changeType, @Nullable VelocityConfig config)`
- **method** `public ChangeVelocity(@Nonnull ChangeVelocity other)`
- **method** `new ChangeVelocity()`
- **method** `new ChangeVelocity()`
- **method** `public ChangeVelocity()`
- **method** `ChangeVelocity clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ChangeVelocity deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 14)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 35 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getFloatLE(offset + 1)`
- **ctor** `getFloatLE(offset + 5)`
- **ctor** `getFloatLE(offset + 9)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.config != null)`
- **ctor** `if(obj instanceof ChangeVelocity)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeFloatLE(this.x)`
- **ctor** `writeFloatLE(this.y)`
- **ctor** `writeFloatLE(this.z)`
- **ctor** `writeZero(21)`

