# protocol/packets/world/UpdateEditorTimeOverride.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/UpdateEditorTimeOverride.java`

## Types

### class `UpdateEditorTimeOverride`

```java
public class UpdateEditorTimeOverride implements Packet
```

#### Fields

- `UpdateEditorTimeOverride copy`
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
- `UpdateEditorTimeOverride obj`
- `return obj`
- `UpdateEditorTimeOverride other`
- `int PACKET_ID`  
  _final_
- `boolean paused`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `UpdateEditorTimeOverride clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `UpdateEditorTimeOverride deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **ctor** `deserialize(buf, offset + 1)`
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 14 bytes")`
- **ctor** `getByte(offset)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.gameTime != null)`
- **ctor** `if(obj instanceof UpdateEditorTimeOverride)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **ctor** `serialize(buf)`
- **method** `public UpdateEditorTimeOverride()`
- **method** `public UpdateEditorTimeOverride(@Nullable InstantData gameTime, boolean paused)`
- **method** `public UpdateEditorTimeOverride(@Nonnull UpdateEditorTimeOverride other)`
- **method** `new UpdateEditorTimeOverride()`
- **method** `new UpdateEditorTimeOverride()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(nullBits)`
- **ctor** `writeByte(this.paused ? 1 : 0)`
- **ctor** `writeZero(12)`

