# protocol/WorldInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/WorldInteraction.java`

## Types

### class `WorldInteraction`

```java
public class WorldInteraction
```

#### Fields

- `BlockPosition blockPosition`  
  _public_
- `BlockRotation blockRotation`  
  _public_
- `WorldInteraction copy`
- `return copy`
- `int entityId`  
  _public_
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `WorldInteraction obj`
- `return obj`
- `WorldInteraction other`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `WorldInteraction clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `WorldInteraction deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 5)`
- **ctor** `deserialize(buf, offset + 17)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 20 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getIntLE(offset + 1)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.blockPosition != null)`
- **ctor** `if(this.blockRotation != null)`
- **ctor** `if(obj instanceof WorldInteraction)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **ctor** `serialize(buf)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **method** `public WorldInteraction()`
- **method** `public WorldInteraction(int entityId, @Nullable BlockPosition blockPosition, @Nullable BlockRotation blockRotation)`
- **method** `public WorldInteraction(@Nonnull WorldInteraction other)`
- **method** `new WorldInteraction()`
- **method** `new WorldInteraction()`
- **ctor** `writeByte(nullBits)`
- **ctor** `writeIntLE(this.entityId)`
- **ctor** `writeZero(12)`
- **ctor** `writeZero(3)`

