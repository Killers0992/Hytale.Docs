# protocol/packets/world/UpdateTime.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateTime.java`

## Types

### class `UpdateTime`

```java
public class UpdateTime implements Packet /* */
```

#### Fields

- `UpdateTime copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `InstantData gameTime`  
  _public_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `UpdateTime obj`
- `return obj`
- `UpdateTime other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateTime clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateTime deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.gameTime, other.gameTime)`
- **ctor** `error("Buffer too small: expected at least 13 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.gameTime })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.gameTime != null)`
- **ctor** `if(obj instanceof UpdateTime)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public UpdateTime()`
- **method** `public UpdateTime(@Nullable InstantData gameTime)`
- **method** `public UpdateTime(@Nonnull UpdateTime other)`
- **method** `new UpdateTime()`
- **method** `new UpdateTime()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeZero(12)`

