# protocol/packets/assets/UntrackObjective.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/UntrackObjective.java`

## Types

### class `UntrackObjective`

```java
public class UntrackObjective implements Packet /* */
```

#### Fields

- `UntrackObjective copy`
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
- `UntrackObjective obj`
- `return obj`
- `UUID objectiveUuid`  
  _public_
- `UntrackObjective other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UntrackObjective clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UntrackObjective deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.objectiveUuid, other.objectiveUuid)`
- **ctor** `error("Buffer too small: expected at least 16 bytes")`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.objectiveUuid })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof UntrackObjective)`
- **ctor** `readUUID(buf, offset + 0)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public UntrackObjective(@Nonnull UUID objectiveUuid)`
- **method** `public UntrackObjective(@Nonnull UntrackObjective other)`
- **method** `new UntrackObjective()`
- **method** `new UntrackObjective()`
- **method** `public UntrackObjective()`
- **method** `new UUID(0L, 0L)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeUUID(buf, this.objectiveUuid)`

