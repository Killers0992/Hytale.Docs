# protocol/packets/interface_/SetPage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/protocol/packets/interface_/SetPage.java`

## Types

### class `SetPage`

```java
public class SetPage implements Packet /* */
```

#### Fields

- `boolean canCloseThroughInteraction`  
  _public_
- `SetPage copy`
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
- `SetPage obj`
- `return obj`
- `SetPage other`
- `int PACKET_ID`  
  _final_
- `Page page`  
  _public_
- `return true`
- `int VARIABLE_BLOCK_START`  
  _final_
- `int VARIABLE_FIELD_COUNT`  
  _final_

#### Methods / Constructors

- **method** `SetPage clone()`  
  _public_
- **method** `int computeBytesConsumed(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `int computeSize()`  
  _public_
- **method** `SetPage deserialize(@Nonnull ByteBuf buf, int offset)`  
  _static_
- **method** `boolean equals(Object obj)`  
  _public_
- **ctor** `error("Buffer too small: expected at least 2 bytes")`
- **method** `int getId()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(obj instanceof SetPage)`
- **method** `void serialize(@Nonnull ByteBuf buf)`  
  _public_
- **method** `public SetPage(@Nonnull Page page, boolean canCloseThroughInteraction)`
- **method** `public SetPage(@Nonnull SetPage other)`
- **method** `new SetPage()`
- **method** `new SetPage()`
- **method** `public SetPage()`
- **method** `ValidationResult validateStructure(@Nonnull ByteBuf buffer, int offset)`  
  _static_
- **ctor** `writeByte(this.canCloseThroughInteraction ? 1 : 0)`

