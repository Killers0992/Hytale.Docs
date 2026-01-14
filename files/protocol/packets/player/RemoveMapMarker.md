# protocol/packets/player/RemoveMapMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/player/RemoveMapMarker.java`

## Types

### class `RemoveMapMarker`

```java
public class RemoveMapMarker implements Packet
```

#### Fields

- `RemoveMapMarker copy`
- `return copy`
- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `String markerId`  
  _public_
- `int markerIdLen`
- `int markerIdLen`
- `int markerIdVarLen`
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `byte nullBits`
- `RemoveMapMarker obj`
- `return obj`
- `RemoveMapMarker other`
- `int PACKET_ID`  
  _final_
- `int pos`
- `int pos`
- `int pos`
- `int size`
- `return size`
- `int sl`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `RemoveMapMarker clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `RemoveMapMarker deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `equals(this.markerId, other.markerId)`
- **ctor** `error("Buffer too small: expected at least 1 bytes")`
- **ctor** `error("Invalid string length for MarkerId")`
- **ctor** `error("MarkerId exceeds max length 4096000")`
- **ctor** `error("Buffer overflow reading MarkerId")`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **ctor** `hash(new Object[] { this.markerId })`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(markerIdLen < 0)`
- **ctor** `if(markerIdLen > 4096000)`
- **ctor** `if(obj instanceof RemoveMapMarker)`
- **ctor** `length(buf, pos)`
- **ctor** `length(buffer, pos)`
- **ctor** `negativeLength("MarkerId", markerIdLen)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buf, pos)`
- **ctor** `peek(buffer, pos)`
- **ctor** `readVarString(buf, pos, PacketIO.UTF8)`
- **method** `public RemoveMapMarker()`
- **method** `public RemoveMapMarker(@Nullable String markerId)`
- **method** `public RemoveMapMarker(@Nonnull RemoveMapMarker other)`
- **method** `new RemoveMapMarker()`
- **method** `new RemoveMapMarker()`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `stringSize(this.markerId)`
- **ctor** `stringTooLong("MarkerId", markerIdLen, 4096000)`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeVarString(buf, this.markerId, 4096000)`

