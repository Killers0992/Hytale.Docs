# protocol/packets/assets/TrackOrUpdateObjective.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/assets/TrackOrUpdateObjective.java`

## Types

### class `TrackOrUpdateObjective`

```java
public class TrackOrUpdateObjective implements Packet /* */
```

#### Fields

- `TrackOrUpdateObjective copy`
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
- `byte nullBits`
- `byte nullBits`
- `TrackOrUpdateObjective obj`
- `return obj`
- `Objective objective`  
  _public_
- `ValidationResult objectiveResult`
- `TrackOrUpdateObjective other`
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

- **method** `TrackOrUpdateObjective clone()`  
  _public_
- **ctor** `computeBytesConsumed(buf, pos)`
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `computeBytesConsumed(buf, pos)`
- **ctor** `computeBytesConsumed(buffer, pos)`
- **method** `int computeSize()`  
  _public_
- **ctor** `computeSize()`
- **method** `TrackOrUpdateObjective deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, pos)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.objective, other.objective)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.objective })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof TrackOrUpdateObjective)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public TrackOrUpdateObjective()`
- **method** `public TrackOrUpdateObjective(@Nullable Objective objective)`
- **method** `public TrackOrUpdateObjective(@Nonnull TrackOrUpdateObjective other)`
- **method** `new TrackOrUpdateObjective()`
- **method** `new TrackOrUpdateObjective()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `validateStructure(buffer, pos)`
- **ctor** `writeByte(nullBits)`

