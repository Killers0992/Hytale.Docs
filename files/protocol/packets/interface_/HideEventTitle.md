# protocol/packets/interface_/HideEventTitle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/HideEventTitle.java`

## Types

### class `HideEventTitle`

```java
public class HideEventTitle implements Packet /* */
```

#### Fields

- `HideEventTitle copy`
- `return copy`
- `float fadeOutDuration`  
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
- `HideEventTitle obj`
- `return obj`
- `HideEventTitle other`
- `int PACKET_ID`  
  _final_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `HideEventTitle clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `HideEventTitle deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 4 bytes")`
- **ctor** `getFloatLE(offset + 0)`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `public HideEventTitle()`
- **method** `public HideEventTitle(float fadeOutDuration)`
- **method** `public HideEventTitle(@Nonnull HideEventTitle other)`
- **method** `new HideEventTitle()`
- **method** `new HideEventTitle()`
- **ctor** `if(obj instanceof HideEventTitle)`
- **ctor** `return(this.fadeOutDuration == other.fadeOutDuration)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeFloatLE(this.fadeOutDuration)`

