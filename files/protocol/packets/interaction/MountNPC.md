# protocol/packets/interaction/MountNPC.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interaction/MountNPC.java`

## Types

### class `MountNPC`

```java
public class MountNPC implements Packet /* */
```

#### Fields

- `float anchorX`  
  _public_
- `float anchorY`  
  _public_
- `float anchorZ`  
  _public_
- `MountNPC copy`
- `return copy`
- `int entityId`  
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
- `MountNPC obj`
- `return obj`
- `MountNPC other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `MountNPC clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `MountNPC deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **ctor** `getFloatLE(offset + 4)`
- **ctor** `getFloatLE(offset + 8)`
- **method** `int getId()`  
  _public_
- **ctor** `getIntLE(offset + 12)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof MountNPC)`
- **method** `public MountNPC()`
- **method** `public MountNPC(float anchorX, float anchorY, float anchorZ, int entityId)`
- **method** `public MountNPC(@Nonnull MountNPC other)`
- **method** `new MountNPC()`
- **method** `new MountNPC()`
- **ctor** `return(this.anchorX == other.anchorX && this.anchorY == other.anchorY && this.anchorZ == other.anchorZ && this.entityId == other.entityId)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.anchorX)`
- **ctor** `writeFloatLE(this.anchorY)`
- **ctor** `writeFloatLE(this.anchorZ)`
- **ctor** `writeIntLE(this.entityId)`

