# protocol/packets/world/ClearEditorTimeOverride.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/world/ClearEditorTimeOverride.java`

## Types

### class `ClearEditorTimeOverride`

```java
public class ClearEditorTimeOverride implements Packet /* */
```

#### Fields

- `return false`
- `int FIXED_BLOCK_SIZE`  
  _final_
- `boolean IS_COMPRESSED`  
  _final_
- `int MAX_SIZE`  
  _final_
- `int NULLABLE_BIT_FIELD_SIZE`  
  _final_
- `ClearEditorTimeOverride obj`
- `return obj`
- `ClearEditorTimeOverride other`
- `int PACKET_ID`  
  _final_
- `return true`
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `new ClearEditorTimeOverride()`
- **method** `new ClearEditorTimeOverride()`
- **method** `ClearEditorTimeOverride clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `ClearEditorTimeOverride deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 0 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof ClearEditorTimeOverride)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_

